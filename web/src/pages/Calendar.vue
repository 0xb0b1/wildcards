<template>
    <app-layout>
        <div class="calendar-header fade-in">
            <div class="header-content">
                <div class="header-icon">&#128197;</div>
                <div class="header-info">
                    <h1 class="header-title">Training Calendar</h1>
                    <p class="header-subtitle">View and manage your training schedule</p>
                </div>
            </div>
        </div>

        <div class="calendar-stats fade-in">
            <div class="stat-card">
                <div class="stat-icon scheduled">&#128170;</div>
                <div class="stat-content">
                    <div class="stat-value">{{ scheduledCount }}</div>
                    <div class="stat-label">Scheduled Sessions</div>
                </div>
            </div>
            <div class="stat-card">
                <div class="stat-icon available">&#9989;</div>
                <div class="stat-content">
                    <div class="stat-value">{{ availableCount }}</div>
                    <div class="stat-label">Available Slots</div>
                </div>
            </div>
            <div class="stat-card">
                <div class="stat-icon upcoming">&#128337;</div>
                <div class="stat-content">
                    <div class="stat-value">{{ upcomingCount }}</div>
                    <div class="stat-label">This Week</div>
                </div>
            </div>
        </div>

        <div class="calendar-container fade-in">
            <div class="calendar-sidebar">
                <div class="sidebar-section">
                    <h3 class="sidebar-title">Legend</h3>
                    <div class="legend-items">
                        <div class="legend-item">
                            <span class="legend-dot scheduled"></span>
                            <span class="legend-text">Scheduled Training</span>
                        </div>
                        <div class="legend-item">
                            <span class="legend-dot available"></span>
                            <span class="legend-text">Available Slot</span>
                        </div>
                    </div>
                </div>

                <div class="sidebar-section">
                    <h3 class="sidebar-title">Quick Actions</h3>
                    <div class="quick-actions">
                        <router-link :to="{ name: 'scheduleTraining' }" class="action-btn">
                            <span class="action-icon">&#10133;</span>
                            Schedule New
                        </router-link>
                        <router-link :to="{ name: 'trainingsList' }" class="action-btn">
                            <span class="action-icon">&#128196;</span>
                            View All
                        </router-link>
                    </div>
                </div>

                <div class="sidebar-section tips-section">
                    <h3 class="sidebar-title">&#128161; Tips</h3>
                    <ul class="tips-list">
                        <li>Click any event to view details</li>
                        <li>Use week/day view for better planning</li>
                        <li>Available slots shown in background</li>
                    </ul>
                </div>
            </div>

            <div class="calendar-main">
                <div class="calendar-wrapper">
                    <FullCalendar
                        defaultView="timeGridWeek"
                        :plugins="calendarPlugins"
                        :header="calendarHeader"
                        :events="calendarEvents"
                        navLinks="true"
                        :slotDuration="'01:00:00'"
                        :minTime="'06:00:00'"
                        :maxTime="'22:00:00'"
                        :height="'auto'"
                        :nowIndicator="true"
                        :businessHours="businessHours"
                        :eventTimeFormat="eventTimeFormat"
                    />
                </div>
            </div>
        </div>

    </app-layout>
</template>

<script>
    import AppLayout from '../layouts/App.vue'
    import FullCalendar from '@fullcalendar/vue'
    import interactionPlugin from '@fullcalendar/interaction'
    import dayGridPlugin from '@fullcalendar/daygrid'
    import timeGridPlugin from '@fullcalendar/timegrid'
    import listPlugin from '@fullcalendar/list'
    import {getCalendar, getSchedule} from "../repositories/trainings";
    import {getUserRole, Trainer} from "../repositories/user";

    function getScheduleCalendarEvents(callback) {
        let start = new Date();
        start.setMonth(start.getMonth() - 3);
        let end = new Date();
        end.setMonth(end.getMonth() + 3);

        getSchedule(start, end, function (schedule) {
            let scheduleEvents = []

            for (let idx in schedule) {
                let date = schedule[idx]

                for (let idx in date.hours) {
                    let hour = date.hours[idx]

                    if (hour.available) {
                        let start = hour.hour;
                        let end = new Date(hour.hour.getTime());
                        end.setHours(end.getHours() + 1)

                        scheduleEvents.push({
                            rendering: 'background',
                            start: start.toISOString(),
                            end: end.toISOString(),
                        })
                    }
                }
            }

            return callback(scheduleEvents)
        });
    }

    export default {
        components: {
            AppLayout,
            FullCalendar,
        },
        mounted() {
            let self = this

            getCalendar(function (data) {
                let events = data.map(function (obj) {
                    let end = new Date(obj.time.getTime());
                    end.setHours(end.getHours()+1)

                    let isTrainer = getUserRole() === Trainer

                    return {
                        title: isTrainer ? obj.user : 'Training',
                        start: obj.time,
                        end: end.toISOString(),
                    }
                })

                getScheduleCalendarEvents(function (scheduleEvents) {
                    self.calendarEvents = events.concat(scheduleEvents);
                    self.updateStats();
                });
            })
        },
        data() {
            return {
                calendarPlugins: [interactionPlugin, dayGridPlugin, timeGridPlugin, listPlugin],
                calendarHeader: {
                    left: 'prev,next today',
                    center: 'title',
                    right: 'dayGridMonth,timeGridWeek,timeGridDay,listWeek'
                },
                calendarEvents: [],
                scheduledCount: 0,
                availableCount: 0,
                upcomingCount: 0,
                businessHours: {
                    daysOfWeek: [1, 2, 3, 4, 5],
                    startTime: '08:00',
                    endTime: '18:00',
                },
                eventTimeFormat: {
                    hour: '2-digit',
                    minute: '2-digit',
                    meridiem: false
                }
            }
        },
        methods: {
            updateStats() {
                const now = new Date();
                const weekFromNow = new Date(now.getTime() + 7 * 24 * 60 * 60 * 1000);

                this.scheduledCount = this.calendarEvents.filter(e => !e.rendering).length;
                this.availableCount = this.calendarEvents.filter(e => e.rendering === 'background').length;
                this.upcomingCount = this.calendarEvents.filter(e => {
                    const eventDate = new Date(e.start);
                    return !e.rendering && eventDate >= now && eventDate <= weekFromNow;
                }).length;
            }
        }
    }
</script>

<style lang='scss'>
    @import '~@fullcalendar/core/main.css';
    @import '~@fullcalendar/daygrid/main.css';
    @import '~@fullcalendar/timegrid/main.css';
    @import '~@fullcalendar/list/main.css';

    .calendar-header {
        margin-bottom: 1.5rem;
    }

    .header-content {
        display: flex;
        align-items: center;
        gap: 1.5rem;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        padding: 2rem 2.5rem;
        border-radius: 20px;
        box-shadow: 0 10px 40px rgba(102, 126, 234, 0.4);
        color: white;
        position: relative;
        overflow: hidden;
    }

    .header-content::before {
        content: '';
        position: absolute;
        top: -50%;
        right: -10%;
        width: 300px;
        height: 300px;
        background: rgba(255, 255, 255, 0.1);
        border-radius: 50%;
    }

    .header-icon {
        font-size: 4rem;
        animation: rotate 3s ease-in-out infinite;
        z-index: 1;
    }

    @keyframes rotate {
        0%, 100% { transform: rotate(0deg) scale(1); }
        25% { transform: rotate(-5deg) scale(1.05); }
        75% { transform: rotate(5deg) scale(1.05); }
    }

    .header-info {
        z-index: 1;
    }

    .header-title {
        font-size: 2.5rem;
        font-weight: 700;
        margin: 0;
        text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    }

    .header-subtitle {
        font-size: 1.1rem;
        margin: 0.5rem 0 0 0;
        opacity: 0.95;
    }

    .calendar-stats {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 1.5rem;
        margin-bottom: 2rem;
    }

    .stat-card {
        background: white;
        padding: 1.75rem;
        border-radius: 16px;
        box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
        display: flex;
        align-items: center;
        gap: 1.25rem;
        transition: all 0.3s;
        border: 2px solid transparent;
    }

    .stat-card:hover {
        transform: translateY(-4px);
        box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
        border-color: #667eea;
    }

    .stat-icon {
        font-size: 3rem;
        width: 70px;
        height: 70px;
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 14px;
        animation: bounce 2s ease-in-out infinite;
    }

    @keyframes bounce {
        0%, 100% { transform: translateY(0); }
        50% { transform: translateY(-5px); }
    }

    .stat-icon.scheduled {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    }

    .stat-icon.available {
        background: linear-gradient(135deg, #10b981 0%, #059669 100%);
    }

    .stat-icon.upcoming {
        background: linear-gradient(135deg, #f59e0b 0%, #f97316 100%);
    }

    .stat-content {
        flex: 1;
    }

    .stat-value {
        font-size: 2.5rem;
        font-weight: 700;
        color: #1f2937;
        line-height: 1;
        margin-bottom: 0.25rem;
    }

    .stat-label {
        font-size: 0.95rem;
        color: #6b7280;
        font-weight: 500;
    }

    .calendar-container {
        display: grid;
        grid-template-columns: 280px 1fr;
        gap: 2rem;
    }

    .calendar-sidebar {
        display: flex;
        flex-direction: column;
        gap: 1.5rem;
    }

    .sidebar-section {
        background: white;
        padding: 1.5rem;
        border-radius: 16px;
        box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
    }

    .sidebar-title {
        font-size: 1.1rem;
        font-weight: 700;
        color: #1f2937;
        margin: 0 0 1rem 0;
    }

    .legend-items {
        display: flex;
        flex-direction: column;
        gap: 0.75rem;
    }

    .legend-item {
        display: flex;
        align-items: center;
        gap: 0.75rem;
    }

    .legend-dot {
        width: 16px;
        height: 16px;
        border-radius: 4px;
        flex-shrink: 0;
    }

    .legend-dot.scheduled {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    }

    .legend-dot.available {
        background: linear-gradient(135deg, #10b981 0%, #059669 100%);
        opacity: 0.3;
    }

    .legend-text {
        font-size: 0.9rem;
        color: #4b5563;
    }

    .quick-actions {
        display: flex;
        flex-direction: column;
        gap: 0.75rem;
    }

    .action-btn {
        display: flex;
        align-items: center;
        gap: 0.75rem;
        padding: 0.875rem 1.25rem;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        border-radius: 10px;
        text-decoration: none;
        font-weight: 600;
        font-size: 0.9rem;
        transition: all 0.3s;
    }

    .action-btn:hover {
        transform: translateX(4px);
        box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
        color: white;
    }

    .action-icon {
        font-size: 1.1rem;
    }

    .tips-section {
        background: linear-gradient(135deg, #f093fb15 0%, #f5576c15 100%);
        border: 2px solid #f093fb30;
    }

    .tips-list {
        margin: 0;
        padding-left: 1.25rem;
        list-style: none;
    }

    .tips-list li {
        font-size: 0.85rem;
        color: #6b7280;
        margin-bottom: 0.5rem;
        position: relative;
    }

    .tips-list li::before {
        content: '→';
        position: absolute;
        left: -1.25rem;
        color: #667eea;
        font-weight: bold;
    }

    .calendar-main {
        min-width: 0;
    }

    .calendar-wrapper {
        background: white;
        padding: 2rem;
        border-radius: 20px;
        box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
        border: 1px solid #e5e7eb;
    }

    /* FullCalendar customizations */
    .fc-unthemed td.fc-today {
        background: linear-gradient(135deg, #667eea08 0%, #764ba208 100%) !important;
        border: 2px solid #667eea !important;
    }

    .fc-toolbar {
        margin-bottom: 1.5rem !important;
        padding-bottom: 1.5rem;
        border-bottom: 2px solid #e5e7eb;
    }

    .fc-button-group {
        display: flex;
        gap: 0.5rem;
    }

    .fc-button-primary {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%) !important;
        border: none !important;
        padding: 0.75rem 1.25rem !important;
        border-radius: 10px !important;
        font-weight: 600 !important;
        transition: all 0.3s !important;
        text-transform: capitalize !important;
        margin: 0 !important;
        font-size: 0.9rem !important;
        white-space: nowrap;
    }

    .fc-button-primary:hover {
        transform: translateY(-2px) !important;
        box-shadow: 0 6px 16px rgba(102, 126, 234, 0.4) !important;
        opacity: 0.95;
    }

    .fc-button-primary:not(:disabled).fc-button-active,
    .fc-button-primary:not(:disabled):active {
        background: linear-gradient(135deg, #4f46e5 0%, #5b21b6 100%) !important;
        box-shadow: 0 4px 12px rgba(102, 126, 234, 0.5) !important;
        transform: scale(1.05) !important;
    }

    .fc-button-primary:focus {
        box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.3) !important;
        outline: none !important;
    }

    .fc-toolbar .fc-left,
    .fc-toolbar .fc-center,
    .fc-toolbar .fc-right {
        display: flex;
        align-items: center;
        gap: 0.75rem;
        flex-wrap: wrap;
    }

    .fc-event {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%) !important;
        border: none !important;
        border-radius: 8px !important;
        padding: 0.4rem 0.6rem !important;
        font-weight: 600 !important;
        box-shadow: 0 2px 6px rgba(102, 126, 234, 0.3) !important;
        transition: all 0.2s !important;
        cursor: pointer !important;
    }

    .fc-event:hover {
        transform: scale(1.03) !important;
        box-shadow: 0 4px 12px rgba(102, 126, 234, 0.5) !important;
    }

    .fc-event .fc-content {
        padding: 0.25rem;
    }

    .fc-event .fc-title {
        font-weight: 600;
    }

    .fc-event .fc-time {
        font-weight: 700;
        font-size: 0.85rem;
    }

    .fc-bg-event {
        background: linear-gradient(135deg, #10b98115 0%, #05966915 100%) !important;
        opacity: 1 !important;
        border: 1px dashed #10b981 !important;
    }

    .fc-head {
        background: linear-gradient(135deg, #f9fafb 0%, #f3f4f6 100%);
    }

    .fc th {
        font-weight: 700 !important;
        color: #1f2937 !important;
        text-transform: uppercase !important;
        font-size: 0.8rem !important;
        letter-spacing: 1px !important;
        padding: 1.25rem 0.75rem !important;
        border-color: #e5e7eb !important;
    }

    .fc-toolbar h2 {
        font-size: 1.75rem !important;
        font-weight: 700 !important;
        color: #1f2937 !important;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        margin: 0 !important;
    }

    .fc .fc-toolbar > * > * {
        margin-left: 0 !important;
        margin-right: 0 !important;
    }

    .fc .fc-toolbar {
        flex-wrap: wrap;
        justify-content: space-between;
        gap: 1rem;
    }

    .fc-day-header {
        padding: 1rem !important;
    }

    .fc-time-grid .fc-slats td {
        border-color: #f3f4f6 !important;
    }

    .fc-time-grid .fc-time {
        font-weight: 600;
        color: #6b7280;
    }

    .fc td, .fc th {
        border-color: #e5e7eb !important;
    }

    .fc-now-indicator {
        border-color: #ef4444 !important;
        border-width: 2px !important;
    }

    .fc-list-item:hover td {
        background: linear-gradient(135deg, #667eea08 0%, #764ba208 100%) !important;
    }

    .fc-day-grid-event {
        border-radius: 6px !important;
        padding: 4px 6px !important;
    }

    @media (max-width: 1024px) {
        .calendar-container {
            grid-template-columns: 1fr;
        }

        .calendar-sidebar {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        }
    }

    @media (max-width: 768px) {
        .header-content {
            flex-direction: column;
            text-align: center;
            padding: 1.5rem;
        }

        .header-title {
            font-size: 1.75rem;
        }

        .calendar-stats {
            grid-template-columns: 1fr;
        }

        .calendar-wrapper {
            padding: 1rem;
        }

        .sidebar-section {
            padding: 1rem;
        }

        .fc-toolbar {
            flex-direction: column;
            gap: 1rem;
        }

        .fc-toolbar .fc-left,
        .fc-toolbar .fc-center,
        .fc-toolbar .fc-right {
            margin-bottom: 0.5rem;
        }
    }

</style>