<template>
    <app-layout>
        <div class="page-header fade-in">
            <div class="header-content">
                <div class="header-icon">&#128170;</div>
                <div>
                    <h1 class="header-title">Your Trainings</h1>
                    <p class="header-subtitle">Manage and track your training sessions</p>
                </div>
            </div>
        </div>

        <div class="trainings-wrapper fade-in">
            <table class="modern-table">
            <thead>
            <tr>
                <th scope="col">#</th>
                <th scope="col">When</th>
                <th scope="col">Notes</th>
                <th scope="col" v-if="isTrainer">Attendee</th>
                <th scope="col">Actions</th>
            </tr>
            </thead>
            <tbody>
            <tr v-for="(training, idx) in calendar" :key="training.uuid"
                v-bind:class="{'table-info': training.requireRescheduleApproval}">
                <th scope="row">{{ idx+1 }}</th>
                <td>
                    <span v-bind:class="{'old-date': training.proposedTime}">{{ formatDateTime(training.time) }}</span>
                    <span v-if="training.proposedTime" v-bind:title="'proposed by ' + training.moveProposedBy"><br>{{ formatDateTime(training.proposedTime) }}</span>
                </td>
                <th>{{ training.notes }}</th>
                <th v-if="isTrainer">{{ training.user }}</th>
                <td>
                    <div class="action-buttons">
                        <button type="button"
                                v-bind:class="training.canBeCancelled ? 'btn btn-cancel-safe' : 'btn btn-cancel-danger'"
                                v-bind:title="training.canBeCancelled ? 'Your training balance will be returned' : 'Your training balance will be not returned because it\s less than 24h before training'"
                                @click="cancelTraining"
                                v-bind:data-training-uuid="training.uuid"
                        >
                            Cancel
                        </button>
                        <router-link tag="button" class="btn btn-propose"
                                     :to="{ name: 'proposeNewDate', params: { trainingID: training.uuid }}"
                                     v-if="training.moveRequiresAccept"
                        >
                            Propose new time
                        </router-link>
                        <router-link tag="button" class="btn btn-move" v-if="!training.moveRequiresAccept"
                                     :to="{ name: 'rescheduleTraining', params: { trainingID: training.uuid }}"
                        >
                            Move
                        </router-link>
                    </div>

                    <div v-if="training.proposedTime" class="reschedule-actions">
                        <button type="button" class="btn btn-approve" @click="acceptReschedule"
                                v-bind:data-training-uuid="training.uuid"
                                v-if="userRole !== training.moveProposedBy"
                        >
                            Approve reschedule
                        </button>
                        <button type="button" class="btn btn-reject" @click="rejectReschedule"
                                v-bind:data-training-uuid="training.uuid"
                        >
                            <span v-if="userRole !== training.moveProposedBy">Reject reschedule</span>
                            <span v-if="userRole === training.moveProposedBy">Cancel reschedule request</span>
                        </button>
                    </div>
                </td>
            </tr>
            </tbody>
        </table>
        </div>
    </app-layout>
</template>

<script>
    import AppLayout from '../layouts/App.vue'

    import {approveReschedule, cancelTraining, getCalendar, rejectReschedule} from '../repositories/trainings'
    import {getUserRole, Trainer} from "../repositories/user";
    import {formatDateTime} from "../date";

    export default {
        components: {
            AppLayout,
        },
        data: function () {
            return {
                'calendar': null,
                'isTrainer': null,
                'userRole': null,
            }
        },
        mounted() {
            let self = this
            getCalendar(function (calendar) {
                self.calendar = calendar
            })
            this.isTrainer = getUserRole() === Trainer;
            this.userRole = getUserRole()
        },
        methods: {
            cancelTraining(event) {
                let self = this

                let trainingUUID = event.target.getAttribute('data-training-uuid');
                let training = self.calendar.find(t => t.uuid === trainingUUID);

                let msg = 'Are you sure you want to cancel training?';


                let opts = {
                    title: msg,
                    html: true,
                    loader: true,
                }

                if (!training.canBeCancelled) {
                    opts.body = "<b>It's less than 24h before training, so you will not receive your credits back.</b>"
                } else {
                    opts.body = "Your training balance will be returned."
                }

                this.$dialog.confirm(opts)
                    .then(dialog => {
                        cancelTraining(trainingUUID, function () {
                            getCalendar(function (calendar) {
                                self.calendar = calendar
                            })
                            self.$toast.info('Training cancelled');
                            dialog.close()
                        }, function () {
                            self.$toast.error('Failed to cancel training');
                            dialog.close()
                        })
                    })
                    .catch(function () {
                        console.log('Clicked on cancel')
                    })
            },
            acceptReschedule(event) {
                let self = this;
                let trainingUUID = event.target.getAttribute('data-training-uuid');

                this.$dialog.confirm("Are you sure you want to accept?")
                    .then(dialog => {
                        approveReschedule(trainingUUID, function () {
                            getCalendar(function (calendar) {
                                self.calendar = calendar
                            })
                            self.$toast.info('Reschedule accepted');
                            dialog.close()
                        }, function () {
                            self.$toast.error('Failed to accept reschedule');
                            dialog.close()
                        })
                    })
                    .catch(function () {
                        console.log('Clicked on cancel')
                    })
            },
            rejectReschedule(event) {
                let self = this;
                let trainingUUID = event.target.getAttribute('data-training-uuid');

                this.$dialog.confirm("Are you sure you want to reject?")
                    .then(dialog => {
                        rejectReschedule(trainingUUID, function () {
                            getCalendar(function (calendar) {
                                self.calendar = calendar
                            })

                            self.$toast.info('Reschedule rejected');
                            dialog.close()
                        }, function () {
                            self.$toast.error('Failed to reject reschedule');
                            dialog.close()
                        })
                    })
                    .catch(function () {
                        console.log('Clicked on cancel')
                    })
            },
            formatDateTime,
        },
    }
</script>

<style scoped>
    .page-header {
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
    }

    .header-icon {
        font-size: 3.5rem;
        animation: flex 2s ease-in-out infinite;
    }

    @keyframes flex {
        0%, 100% { transform: scale(1); }
        50% { transform: scale(1.1); }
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

    .trainings-wrapper {
        background: white;
        padding: 2rem;
        border-radius: 16px;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        overflow-x: auto;
    }

    .modern-table {
        width: 100%;
        border-collapse: separate;
        border-spacing: 0;
    }

    .modern-table thead th {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        padding: 1rem;
        font-weight: 600;
        text-transform: uppercase;
        font-size: 0.85rem;
        letter-spacing: 0.5px;
        border: none;
    }

    .modern-table thead th:first-child {
        border-radius: 12px 0 0 0;
    }

    .modern-table thead th:last-child {
        border-radius: 0 12px 0 0;
    }

    .modern-table tbody tr {
        transition: all 0.3s;
        border-bottom: 1px solid #e5e7eb;
    }

    .modern-table tbody tr:hover {
        background: linear-gradient(135deg, #667eea08 0%, #764ba208 100%);
        transform: scale(1.01);
    }

    .modern-table tbody tr.table-info {
        background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%);
    }

    .modern-table tbody td, .modern-table tbody th {
        padding: 1rem;
        border: none;
    }

    .old-date {
        text-decoration: line-through;
        opacity: 0.5;
        color: #9ca3af;
    }

    .action-buttons {
        display: flex;
        gap: 0.5rem;
        flex-wrap: wrap;
    }

    .reschedule-actions {
        display: flex;
        gap: 0.5rem;
        margin-top: 0.75rem;
        flex-wrap: wrap;
    }

    .btn {
        padding: 0.5rem 1rem;
        border-radius: 8px;
        font-weight: 600;
        font-size: 0.85rem;
        border: none;
        cursor: pointer;
        transition: all 0.3s;
    }

    .btn-cancel-safe {
        background: linear-gradient(135deg, #f59e0b 0%, #f97316 100%);
        color: white;
    }

    .btn-cancel-safe:hover {
        transform: translateY(-2px);
        box-shadow: 0 4px 12px rgba(245, 158, 11, 0.4);
    }

    .btn-cancel-danger {
        background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
        color: white;
    }

    .btn-cancel-danger:hover {
        transform: translateY(-2px);
        box-shadow: 0 4px 12px rgba(239, 68, 68, 0.4);
    }

    .btn-propose, .btn-move {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
    }

    .btn-propose:hover, .btn-move:hover {
        transform: translateY(-2px);
        box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
    }

    .btn-approve {
        background: linear-gradient(135deg, #10b981 0%, #059669 100%);
        color: white;
    }

    .btn-approve:hover {
        transform: translateY(-2px);
        box-shadow: 0 4px 12px rgba(16, 185, 129, 0.4);
    }

    .btn-reject {
        background: linear-gradient(135deg, #f59e0b 0%, #f97316 100%);
        color: white;
    }

    .btn-reject:hover {
        transform: translateY(-2px);
        box-shadow: 0 4px 12px rgba(245, 158, 11, 0.4);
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

        .trainings-wrapper {
            padding: 1rem;
        }

        .action-buttons, .reschedule-actions {
            flex-direction: column;
        }

        .btn {
            width: 100%;
        }
    }
</style>
