<template>
    <app-layout>
        <div class="schedule-header fade-in">
            <div class="header-content">
                <div class="header-icon">&#9200;</div>
                <div>
                    <h1 class="header-title">Set Your Schedule</h1>
                    <p class="header-subtitle">Manage your training availability</p>
                </div>
            </div>
        </div>

        <div class="period-selector fade-in">
            <h3 class="selector-title">Select Time Period</h3>
            <div class="period-buttons">
                <label class="period-btn" v-for="period in periods" :key="period.from+period.to"
                       :class="{ 'active': selectedPeriod === selectedPeriodValue(period) }">
                    <input type="radio" name="options" v-bind:data-from="period.from" v-bind:data-to="period.to"
                           @change="changedPeriod" v-model="selectedPeriod" v-bind:value="selectedPeriodValue(period)">
                    <span class="period-icon">&#128197;</span>
                    <span class="period-text">{{ period.from }} - {{ period.to }}</span>
                </label>
            </div>
        </div>

        <div class="schedule-grid fade-in">
            <div class="day-column" v-for="day in schedule" :key="day.date.toString()">
                <div class="day-header">
                    <h4 class="day-title">{{ formatDate(day.date) }}</h4>
                    <button type="button" class="select-all-btn" v-bind:data-date="day.date"
                            @click="selectAllInDay">
                        <span class="btn-icon">&#10004;</span>
                        Select All
                    </button>
                </div>

                <div class="hours-list">
                    <div v-for="hour in day.hours" :key="formatDateTime(hour.hour)" class="hour-item">
                        <label class="hour-checkbox"
                               v-bind:class="{
                                   'available': hour.available,
                                   'scheduled': hour.hasTrainingScheduled,
                                   'disabled': hour.hasTrainingScheduled
                               }"
                               v-bind:title="hour.hasTrainingScheduled ? 'Training scheduled on this date' : ''">
                            <input type="checkbox" autocomplete="off" v-model="hour.available"
                                   @change.prevent="toggleHour($event, hour)"
                                   v-bind:data-hour="formatHour(hour.hour)" v-bind:data-date="formatDate(day.date)"
                                   v-bind:disabled="hour.hasTrainingScheduled">
                            <span class="hour-label">
                                <span class="hour-icon">&#128336;</span>
                                {{ formatHour(hour.hour) }}
                            </span>
                            <span class="checkmark" v-if="!hour.hasTrainingScheduled">&#10003;</span>
                            <span class="scheduled-icon" v-if="hour.hasTrainingScheduled">&#128274;</span>
                        </label>
                    </div>
                </div>
            </div>
        </div>

    </app-layout>
</template>

<script>
    import AppLayout from '../layouts/App.vue'
    import {getPeriods, getSchedule, setHourAvailability} from "../repositories/trainings";
    import {formatDate, formatDateTime, formatHour} from "../date";

    export default {
        name: "SetSchedule",
        params: [],
        components: {
            AppLayout,
        },
        data: function () {
            return {
                'schedule': [],
                'periods': [],
                'selectedDateFrom': '',
                'selectedDateTo': '',
                'selectedPeriod': '',
            }
        },
        created() {
            let self = this

            this.periods = getPeriods()
            this.selectedDateFrom = this.periods[0].from
            this.selectedDateTo = this.periods[0].to
            this.selectedPeriod = this.selectedPeriodValue(this.periods[0])

            getSchedule(this.selectedDateFrom, this.selectedDateTo, function (data) {
                self.schedule = data
            })
        },
        methods: {
            selectAllInDay(event) {
                let date = event.target.getAttribute('data-date')
                let schedule = this.schedule;
                let self = this

                for (let scheduleIdx in schedule) {
                    let day = schedule[scheduleIdx]

                    if (date != day.date) {
                        continue
                    }

                    let updates = []

                    for (let idx in day.hours) {
                        let d = day.hours[idx].hour;
                        updates.push([formatDate(d), formatHour(d)])
                    }

                    setHourAvailability(updates, true, function () {
                        getSchedule(self.selectedDateFrom, self.selectedDateTo, function (data) {
                            self.schedule = data
                        })
                    })
                }

                this.schedule = schedule;
            },
            changedPeriod(event) {
                this.selectedDateFrom = event.target.getAttribute('data-from')
                this.selectedDateTo = event.target.getAttribute('data-to')

                let self = this
                getSchedule(this.selectedDateFrom, this.selectedDateTo, function (data) {
                    self.schedule = data
                })
            },
            toggleHour(event, hour) {
                let self = this

                let updates = [[event.target.getAttribute('data-date'), event.target.getAttribute('data-hour')]];
                setHourAvailability(
                    updates,
                    event.target.checked,
                    () => {
                    },
                    () => {
                        hour.available = false
                        self.$toast.error("Failed to update schedule")
                    },
                )
            },
            selectedPeriodValue(period) {
                return period.from + '/' + period.to
            },
            formatDate,
            formatDateTime,
            formatHour,
        },
    }
</script>

<style scoped>
    .schedule-header {
        margin-bottom: 2rem;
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
    }

    .header-icon {
        font-size: 4rem;
        animation: tick 2s ease-in-out infinite;
    }

    @keyframes tick {
        0%, 100% { transform: rotate(0deg); }
        25% { transform: rotate(-10deg); }
        75% { transform: rotate(10deg); }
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

    .period-selector {
        background: white;
        padding: 2rem;
        border-radius: 16px;
        box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
        margin-bottom: 2rem;
    }

    .selector-title {
        font-size: 1.5rem;
        font-weight: 700;
        color: #1f2937;
        margin: 0 0 1.5rem 0;
    }

    .period-buttons {
        display: flex;
        gap: 1rem;
        flex-wrap: wrap;
    }

    .period-btn {
        position: relative;
        display: flex;
        align-items: center;
        gap: 0.75rem;
        padding: 1rem 1.5rem;
        border: 2px solid #e5e7eb;
        border-radius: 12px;
        cursor: pointer;
        transition: all 0.3s;
        background: white;
    }

    .period-btn input[type="radio"] {
        position: absolute;
        opacity: 0;
    }

    .period-btn:hover {
        border-color: #667eea;
        transform: translateY(-2px);
        box-shadow: 0 4px 12px rgba(102, 126, 234, 0.2);
    }

    .period-btn.active {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        border-color: transparent;
        color: white;
        box-shadow: 0 6px 16px rgba(102, 126, 234, 0.4);
    }

    .period-icon {
        font-size: 1.5rem;
    }

    .period-text {
        font-weight: 600;
        font-size: 1rem;
    }

    .schedule-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 1.5rem;
    }

    .day-column {
        background: white;
        border-radius: 16px;
        overflow: hidden;
        box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
    }

    .day-header {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        padding: 1.5rem;
        text-align: center;
    }

    .day-title {
        margin: 0 0 1rem 0;
        font-size: 1.25rem;
        font-weight: 700;
    }

    .select-all-btn {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        justify-content: center;
        padding: 0.625rem 1.25rem;
        background: rgba(255, 255, 255, 0.2);
        border: 2px solid rgba(255, 255, 255, 0.5);
        color: white;
        border-radius: 8px;
        font-weight: 600;
        font-size: 0.9rem;
        cursor: pointer;
        transition: all 0.3s;
        width: 100%;
    }

    .select-all-btn:hover {
        background: rgba(255, 255, 255, 0.3);
        border-color: white;
    }

    .btn-icon {
        font-size: 1rem;
    }

    .hours-list {
        padding: 1rem;
        display: flex;
        flex-direction: column;
        gap: 0.75rem;
    }

    .hour-item {
        width: 100%;
    }

    .hour-checkbox {
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 0.875rem 1rem;
        border: 2px solid #e5e7eb;
        border-radius: 10px;
        cursor: pointer;
        transition: all 0.3s;
        background: white;
        position: relative;
    }

    .hour-checkbox input[type="checkbox"] {
        position: absolute;
        opacity: 0;
    }

    .hour-label {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        font-weight: 600;
        color: #4b5563;
    }

    .hour-icon {
        font-size: 1.1rem;
    }

    .checkmark, .scheduled-icon {
        font-size: 1.2rem;
        opacity: 0;
        transition: all 0.3s;
    }

    .hour-checkbox:hover {
        border-color: #667eea;
        transform: translateX(4px);
    }

    .hour-checkbox.available {
        background: linear-gradient(135deg, #10b98115 0%, #05966915 100%);
        border-color: #10b981;
    }

    .hour-checkbox.available .checkmark {
        opacity: 1;
        color: #10b981;
    }

    .hour-checkbox.available .hour-label {
        color: #059669;
    }

    .hour-checkbox.scheduled {
        background: linear-gradient(135deg, #6b728015 0%, #4b556315 100%);
        border-color: #9ca3af;
        cursor: not-allowed;
        opacity: 0.7;
    }

    .hour-checkbox.scheduled .scheduled-icon {
        opacity: 1;
        color: #6b7280;
    }

    .hour-checkbox.scheduled:hover {
        transform: none;
    }

    .hour-checkbox.disabled {
        pointer-events: none;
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

        .period-selector {
            padding: 1.5rem;
        }

        .period-buttons {
            flex-direction: column;
        }

        .period-btn {
            justify-content: center;
        }

        .schedule-grid {
            grid-template-columns: 1fr;
        }
    }
</style>