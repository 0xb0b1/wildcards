<template>
    <login-layout>
        <div class="login-card fade-in">
            <div class="login-header">
                <div class="app-icon">&#128023;</div>
                <h1 class="login-title">Welcome Back</h1>
                <p class="login-subtitle">Sign in to continue your fitness journey</p>
            </div>

            <form class="login-form" v-on:submit.prevent="submit">
                <div class="test-credentials">
                    <div class="credentials-title">Test Accounts</div>
                    <div class="credentials-list">
                        <div v-for="user in getTestUsers()" :key="user.login" class="credential-item">
                            <span class="credential-role">{{ user.role.charAt(0).toUpperCase() + user.role.slice(1) }}</span>
                            <a href="#" class="credential-link"
                               v-bind:data-login="user.login"
                               v-bind:data-password="user.password"
                               v-on:click="loadCredentials">
                                {{ user.login }}:{{ user.password }}
                            </a>
                        </div>
                    </div>
                </div>

                <div class="form-group">
                    <label for="inputEmail" class="form-label">Email address</label>
                    <input type="email" id="inputEmail" class="form-control" v-model="login"
                           placeholder="Enter your email" required autofocus>
                </div>

                <div class="form-group">
                    <label for="inputPassword" class="form-label">Password</label>
                    <input type="password" id="inputPassword" class="form-control" v-model="password"
                           placeholder="Enter your password" required>
                </div>

                <div class="form-options">
                    <label class="remember-me">
                        <input type="checkbox" value="remember-me">
                        <span>Remember me</span>
                    </label>
                </div>

                <button class="btn btn-primary btn-block btn-login" type="submit" :disabled="showLoader">
                    <span v-if="!showLoader">Sign in</span>
                    <span v-if="showLoader" class="spinner-grow spinner-grow-sm"
                          style="width: 1.3rem; height: 1.3rem;"
                          role="status" aria-hidden="true"></span>
                </button>
            </form>

            <div class="login-footer">
                <p>&copy; 2017-2025 Wild Workouts</p>
            </div>
        </div>
    </login-layout>
</template>

<script>
    import LoginLayout from '../layouts/Login'
    import {getTestUsers, loginUser} from '../repositories/user'
    import {Auth} from "../repositories/auth";


    export default {
        name: "Login",
        components: {
            LoginLayout,
        },
        mounted() {
            if (Auth.isLoggedIn()) {
                this.$router.push({name: 'trainingsList'});
            }
        },
        methods: {
            submit: function () {
                let self = this
                this.showLoader = true

                loginUser(this.login, this.password)
                    .then(function () {
                        self.$toast.info("Hey buddy!")
                        self.$router.push({name: 'trainingsList'})
                    })
                    .catch(error => {
                        self.$toast.error("Failed to log in")
                        console.error(error)
                        self.showLoader = false
                    })
            },
            loadCredentials(event) {
                this.login = event.target.getAttribute('data-login');
                this.password = event.target.getAttribute('data-password');
            },
            getTestUsers,
        }
        ,
        data: function () {
            return {
                'login': '',
                'password': '',
                'showLoader': false,
            }
        }
    }
</script>

<style scoped>
    .login-card {
        background: white;
        border-radius: 20px;
        box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        width: 100%;
        max-width: 450px;
        padding: 3rem;
        margin: 0 auto;
    }

    .login-header {
        text-align: center;
        margin-bottom: 2rem;
    }

    .app-icon {
        font-size: 4rem;
        margin-bottom: 1rem;
        animation: bounce 2s infinite;
    }

    @keyframes bounce {
        0%, 100% { transform: translateY(0); }
        50% { transform: translateY(-10px); }
    }

    .login-title {
        font-size: 2rem;
        font-weight: 700;
        color: #1f2937;
        margin-bottom: 0.5rem;
    }

    .login-subtitle {
        color: #6b7280;
        font-size: 1rem;
    }

    .login-form {
        margin-top: 2rem;
    }

    .test-credentials {
        background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%);
        border-radius: 12px;
        padding: 1.25rem;
        margin-bottom: 1.5rem;
        border: 2px solid #e5e7eb;
    }

    .credentials-title {
        font-weight: 600;
        color: #4b5563;
        margin-bottom: 0.75rem;
        font-size: 0.9rem;
        text-transform: uppercase;
        letter-spacing: 0.5px;
    }

    .credentials-list {
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
    }

    .credential-item {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 0.5rem;
        background: white;
        border-radius: 8px;
    }

    .credential-role {
        font-weight: 600;
        color: #6366f1;
        font-size: 0.85rem;
    }

    .credential-link {
        color: #6366f1;
        text-decoration: none;
        font-family: 'Courier New', monospace;
        font-size: 0.85rem;
        transition: all 0.2s;
    }

    .credential-link:hover {
        color: #4f46e5;
        text-decoration: underline;
    }

    .form-group {
        margin-bottom: 1.5rem;
    }

    .form-label {
        display: block;
        font-weight: 600;
        color: #374151;
        margin-bottom: 0.5rem;
        font-size: 0.95rem;
    }

    .form-control {
        width: 100%;
        padding: 0.875rem 1rem;
        border: 2px solid #e5e7eb;
        border-radius: 10px;
        font-size: 1rem;
        transition: all 0.3s;
    }

    .form-control:focus {
        border-color: #6366f1;
        box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
        outline: none;
    }

    .form-options {
        margin-bottom: 1.5rem;
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    .remember-me {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        font-size: 0.9rem;
        color: #6b7280;
        cursor: pointer;
    }

    .remember-me input[type="checkbox"] {
        width: 18px;
        height: 18px;
        cursor: pointer;
    }

    .btn-login {
        width: 100%;
        padding: 1rem;
        font-size: 1.1rem;
        font-weight: 600;
        border-radius: 10px;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        border: none;
        color: white;
        transition: all 0.3s;
        cursor: pointer;
    }

    .btn-login:hover:not(:disabled) {
        transform: translateY(-2px);
        box-shadow: 0 10px 20px rgba(102, 126, 234, 0.4);
    }

    .btn-login:disabled {
        opacity: 0.7;
        cursor: not-allowed;
    }

    .login-footer {
        margin-top: 2rem;
        text-align: center;
        color: #9ca3af;
        font-size: 0.85rem;
    }

    @media (max-width: 640px) {
        .login-card {
            padding: 2rem;
            max-width: 90%;
        }

        .login-title {
            font-size: 1.5rem;
        }
    }
</style>