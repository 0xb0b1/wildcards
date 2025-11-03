<template>
    <app-layout>
        <div class="schedule-header fade-in">
            <div class="header-content">
                <div class="header-icon">&#128170;</div>
                <div>
                    <h1 class="header-title">
                        <span v-if="!trainingToReschedule">Schedule Training</span>
                        <span v-if="trainingToReschedule && !isPropose">Reschedule Training</span>
                        <span v-if="trainingToReschedule && isPropose">Propose Reschedule</span>
                    </h1>
                    <p class="header-subtitle">Book your next workout session</p>
                </div>
            </div>

            <div class="info-cards">
                <div class="alert-card warning-card" v-if="isPropose">
                    <span class="alert-icon">&#9888;&#65039;</span>
                    <div>
                        <strong>Notice:</strong> It's less than 24h until the training. Your reschedule proposal may be refused.
                    </div>
                </div>

                <div class="balance-card" v-if="!isPropose">
                    <span class="balance-icon">&#127939;</span>
                    <div>
                        <div class="balance-label">Trainings Available</div>
                        <div class="balance-value">{{ trainingBalance }}</div>
                    </div>
                </div>
            </div>
        </div>
        <div class="form-container fade-in">
            <div class="form-wrapper">
                <form class="modern-form" @submit.prevent="scheduleNewTraining" novalidate>
                    <div class="form-grid">
                        <div class="form-group">
                            <label for="day" class="form-label">
                                <span class="label-icon">&#128197;</span>
                                Select Day
                            </label>
                            <select class="modern-select" size="7" id="day" v-model="trainingData.date"
                                    v-on:change="trainingDayChange">
                                <option v-for="day in calendar" :key="formatDate(day.date)"
                                        :value="formatDate(day.date)">
                                    {{ formatDate(day.date) }}
                                </option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="hour" class="form-label">
                                <span class="label-icon">&#128336;</span>
                                Select Time
                            </label>
                            <select class="modern-select" size="7" id="hour" v-model="trainingData.hour">
                                <template v-for="hour in availableHours">
                                    <option :key="formatHour(hour.hour)" :value="formatHour(hour.hour)"
                                            v-if="!hour.hasTrainingScheduled"> {{ formatHour(hour.hour) }}
                                    </option>
                                </template>
                            </select>
                        </div>
                    </div>

                    <div class="form-group">
                        <label for="notes" class="form-label">
                            <span class="label-icon">&#128221;</span>
                            Notes <small class="label-hint">(visible to trainer)</small>
                        </label>
                        <textarea class="modern-textarea" id="notes" rows="4" v-model="trainingData.notes"
                                  maxlength="1000" placeholder="Add any special notes or requirements..."></textarea>
                    </div>

                    <button class="btn-submit" type="submit" :disabled="showLoader">
                        <span v-if="!showLoader">Schedule Training</span>
                        <span v-if="showLoader" class="spinner-grow spinner-grow-sm"
                              style="width: 1.3rem; height: 1.3rem;"
                              role="status" aria-hidden="true"></span>
                    </button>
                </form>
            </div>
        </div>
    </app-layout>
</template>

<script>
    import AppLayout from '../layouts/App.vue'
    import {getTrainingBalance} from "../repositories/user";
    import {getAvailableDates, rescheduleTraining, scheduleTraining} from "../repositories/trainings";
    import {formatDate, formatHour} from "../date";

    export default {
        name: "ScheduleTraining",
        params: [],
        components: {
            AppLayout,
        },
        created() {
            let self = this

            getAvailableDates(function (data) {
                self.calendar = data
            })
            this.trainingToReschedule = this.$route.params['trainingID'];
            this.isReschedule = this.$attrs.isReschedule;
            this.isPropose = this.$attrs.isPropose;
            getTrainingBalance(balance => self.trainingBalance = balance);
        },
        data: function () {
            return {
                'trainingData': {
                    'date': '',
                    'hour': '',
                    'notes': '',
                },
                'isReschedule': null,
                'isPropose': null,
                'trainingToReschedule': null,
                'calendar': [],
                'availableHours': [],
                'trainingBalance': null,
                'showLoader': false,
            }
        },
        methods: {
            trainingDayChange() {
                const currentDate = this.calendar.find(obj => formatDate(obj.date) === this.trainingData.date);

                if (!currentDate) {
                    return
                }

                this.availableHours = currentDate.hours.filter(obj => obj.available === true);
            },
            scheduleNewTraining() {
                let self = this;

                self.showLoader = true

                if (self.trainingToReschedule != null) {
                    rescheduleTraining(
                        this.trainingToReschedule,
                        this.trainingData.notes,
                        this.trainingData.date,
                        this.trainingData.hour,
                        this.isPropose,
                        function () {
                            if (self.isPropose) {
                                self.$toast.success('Training reschedule proposal sent!');
                            } else {
                                self.$toast.success('Training rescheduled!');
                            }
                            self.showLoader = false
                            self.$router.push({name: 'trainingsList'});
                        },
                        function (err) {
                            self.showLoader = false
                            self.$toast.error("Failed to reschedule training");
                            console.error(err)
                        },
                    )
                } else {
                    scheduleTraining(
                        this.trainingData.notes,
                        this.trainingData.date,
                        this.trainingData.hour,
                        function () {
                            self.showLoader = false
                            self.$toast.success('Training added!');
                            self.$router.push({name: 'trainingsList'});
                        },
                        function (err) {
                            self.showLoader = false
                            self.$toast.error("Failed to add training");
                            console.error(err)
                        }
                    )
                }
            },
            formatDate,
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
        border-radius: 16px;
        box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
        color: white;
        margin-bottom: 1.5rem;
    }

    .header-icon {
        font-size: 3.5rem;
        animation: pulse 2s ease-in-out infinite;
    }

    @keyframes pulse {
        0%, 100% { transform: scale(1); }
        50% { transform: scale(1.15); }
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

    .info-cards {
        display: grid;
        gap: 1rem;
    }

    .alert-card {
        display: flex;
        align-items: center;
        gap: 1rem;
        padding: 1.25rem;
        border-radius: 12px;
        background: white;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }

    .warning-card {
        border-left: 4px solid #f59e0b;
    }

    .alert-icon {
        font-size: 2rem;
    }

    .balance-card {
        display: flex;
        align-items: center;
        gap: 1.5rem;
        padding: 1.5rem;
        border-radius: 12px;
        background: linear-gradient(135deg, #10b981 0%, #059669 100%);
        color: white;
        box-shadow: 0 4px 12px rgba(16, 185, 129, 0.3);
    }

    .balance-icon {
        font-size: 3rem;
    }

    .balance-label {
        font-size: 0.9rem;
        opacity: 0.95;
        font-weight: 500;
    }

    .balance-value {
        font-size: 2.5rem;
        font-weight: 700;
    }

    .form-container {
        max-width: 900px;
        margin: 0 auto;
    }

    .form-wrapper {
        background: white;
        padding: 2.5rem;
        border-radius: 16px;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
    }

    .modern-form {
        display: flex;
        flex-direction: column;
        gap: 1.5rem;
    }

    .form-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 1.5rem;
    }

    .form-group {
        display: flex;
        flex-direction: column;
    }

    .form-label {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        font-weight: 600;
        color: #374151;
        margin-bottom: 0.75rem;
        font-size: 1rem;
    }

    .label-icon {
        font-size: 1.2rem;
    }

    .label-hint {
        color: #9ca3af;
        font-weight: 400;
        font-size: 0.85rem;
    }

    .modern-select {
        width: 100%;
        padding: 0.75rem;
        border: 2px solid #e5e7eb;
        border-radius: 10px;
        font-size: 1rem;
        transition: all 0.3s;
        background: white;
        cursor: pointer;
    }

    .modern-select:focus {
        border-color: #6366f1;
        box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
        outline: none;
    }

    .modern-select option {
        padding: 0.75rem;
    }

    .modern-select option:hover {
        background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%);
    }

    .modern-textarea {
        width: 100%;
        padding: 0.875rem 1rem;
        border: 2px solid #e5e7eb;
        border-radius: 10px;
        font-size: 1rem;
        transition: all 0.3s;
        resize: vertical;
        font-family: inherit;
    }

    .modern-textarea:focus {
        border-color: #6366f1;
        box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
        outline: none;
    }

    .btn-submit {
        width: 100%;
        padding: 1rem 2rem;
        font-size: 1.1rem;
        font-weight: 600;
        border-radius: 10px;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        border: none;
        color: white;
        transition: all 0.3s;
        cursor: pointer;
        margin-top: 1rem;
    }

    .btn-submit:hover:not(:disabled) {
        transform: translateY(-2px);
        box-shadow: 0 10px 20px rgba(102, 126, 234, 0.4);
    }

    .btn-submit:disabled {
        opacity: 0.7;
        cursor: not-allowed;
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

        .form-wrapper {
            padding: 1.5rem;
        }

        .form-grid {
            grid-template-columns: 1fr;
        }
    }
</style>