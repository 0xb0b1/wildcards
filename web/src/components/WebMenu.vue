<template>
    <nav class="modern-nav">
        <div class="nav-container">
            <div class="nav-brand">
                <span class="brand-icon">&#128023;</span>
                <span class="brand-text">Wild Workouts</span>
            </div>

            <div class="nav-links">
                <router-link class="nav-link" :to="{ name: 'scheduleTraining' }" v-if="userType === 'attendee'">
                    <span class="link-icon">&#10133;</span>
                    <span>Schedule Training</span>
                </router-link>
                <router-link class="nav-link" :to="{ name: 'trainingsList' }">
                    <span class="link-icon">&#128170;</span>
                    <span>Trainings</span>
                </router-link>
                <router-link class="nav-link" :to="{ name: 'calendar' }">
                    <span class="link-icon">&#128197;</span>
                    <span>Calendar</span>
                </router-link>
                <router-link class="nav-link" :to="{ name: 'setSchedule' }" v-if="userType === 'trainer'">
                    <span class="link-icon">&#9200;</span>
                    <span>Set Schedule</span>
                </router-link>
            </div>

            <button class="btn-logout" v-on:click="signOut">
                <span class="logout-icon">&#128682;</span>
                <span>Logout</span>
            </button>
        </div>
    </nav>
</template>

<script>
    import {getUserRole} from '../repositories/user'
    import {Auth} from "../repositories/auth";

    export default {
        name: "WebMenu",
        methods: {
            signOut: function () {
                Auth.logout().finally(function () {
                    self.$router.push({name: 'login'});
                })
            }
        },
        data: function () {
            return {
                'userType': getUserRole(),
            }
        }
    }
</script>

<style scoped>
    .modern-nav {
        background: white;
        box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
        position: sticky;
        top: 0;
        z-index: 1000;
        margin-bottom: 2rem;
    }

    .nav-container {
        max-width: 1400px;
        margin: 0 auto;
        padding: 1.25rem 2rem;
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 3rem;
    }

    .nav-brand {
        display: flex;
        align-items: center;
        gap: 0.75rem;
        font-weight: 700;
        font-size: 1.25rem;
        color: #1f2937;
        cursor: pointer;
        transition: all 0.3s;
    }

    .nav-brand:hover {
        color: #6366f1;
    }

    .brand-icon {
        font-size: 2rem;
        animation: pulse 2s infinite;
    }

    @keyframes pulse {
        0%, 100% { transform: scale(1); }
        50% { transform: scale(1.1); }
    }

    .brand-text {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
    }

    .nav-links {
        display: flex;
        gap: 1rem;
        flex: 1;
        justify-content: center;
        align-items: center;
    }

    .nav-link {
        display: flex;
        align-items: center;
        gap: 0.625rem;
        padding: 0.875rem 1.75rem;
        border-radius: 12px;
        color: #4b5563;
        text-decoration: none;
        font-weight: 600;
        transition: all 0.3s;
        position: relative;
        white-space: nowrap;
    }

    .nav-link:hover {
        background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%);
        color: #6366f1;
        transform: translateY(-2px);
    }

    .nav-link.router-link-active {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
    }

    .nav-link.router-link-active .link-icon {
        animation: bounce 1s infinite;
    }

    @keyframes bounce {
        0%, 100% { transform: translateY(0); }
        50% { transform: translateY(-3px); }
    }

    .link-icon {
        font-size: 1.2rem;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .btn-logout {
        display: flex;
        align-items: center;
        gap: 0.625rem;
        padding: 0.875rem 1.75rem;
        border: 2px solid #ef4444;
        background: transparent;
        color: #ef4444;
        border-radius: 12px;
        font-weight: 600;
        cursor: pointer;
        transition: all 0.3s;
    }

    .btn-logout:hover {
        background: #ef4444;
        color: white;
        transform: translateY(-2px);
        box-shadow: 0 4px 12px rgba(239, 68, 68, 0.4);
    }

    .logout-icon {
        font-size: 1.1rem;
    }

    @media (max-width: 968px) {
        .nav-container {
            flex-direction: column;
            gap: 1rem;
        }

        .nav-links {
            flex-direction: column;
            width: 100%;
        }

        .nav-link {
            width: 100%;
            justify-content: center;
        }

        .btn-logout {
            width: 100%;
            justify-content: center;
        }
    }
</style>