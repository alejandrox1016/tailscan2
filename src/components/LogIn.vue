<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { insforge } from '../lib/insforgeClient'

const user = ref('')
const password = ref('')
const router = useRouter()

const socialLogin = async (provider) => {
  try {
    const { data, error } = await insforge.auth.signInWithOAuth(provider, {
      redirectTo: `${window.location.origin}/home`,
    })
    if (error) throw error
    if (data?.url) window.location.href = data.url
  } catch (error) {
    alert('Error: ' + error.message)
  }
}

const login = async () => {
  try {
    const { error } = await insforge.auth.signInWithPassword({
      email: user.value,
      password: password.value,
    })
    if (error) throw error
    router.push('/home')
  } catch (error) {
    alert('Error en usuario o contraseña: ' + error.message)
  }
}
</script>

<template>
  <div class="login-page">
    <div class="login-card">
      <div class="logo-section">
        <img src="/src/assets/img/mascota.png" alt="TailScan" class="dog-icon" />
        <p class="eyebrow">Acceso seguro</p>
        <h1>Bienvenido a TailScan</h1>
        <p class="welcome">Inicia sesion para gestionar perfiles y codigos QR de mascotas.</p>
      </div>

      <form @submit.prevent="login" class="form">
        <div class="input-group">
          <label>Correo electronico</label>
          <input 
            v-model="user" 
            type="email" 
            placeholder="Correo electrónico" 
            required 
          />
        </div>

        <div class="input-group">
          <label>Contrasena</label>
          <input 
            v-model="password" 
            type="password" 
            placeholder="Contraseña" 
            required 
          />
        </div>

        <button type="submit" class="btn-login">
          Iniciar Sesión
        </button>
      </form>

      <div class="social-section">
        <span class="or-text">O continua con</span>
        
        <button @click="socialLogin('google')" class="btn-social google">
          Continuar con Google
        </button>
        <button @click="socialLogin('github')" class="btn-social github">
          Continuar con GitHub
        </button>
      </div>

      <div class="extra-links">
        <a href="#">¿Olvidaste tu contraseña?</a>
        <router-link to="/signin">Crear cuenta nueva</router-link>
      </div>
    </div>
  </div>
</template>

<style scoped>
.login-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  position: relative;
}

.login-page::before {
  content: '';
  position: absolute;
  top: 24px;
  right: 24px;
  width: 120px;
  height: 120px;
  background: url('/src/assets/img/mascota.png') center/contain no-repeat;
  opacity: 0.16;
  pointer-events: none;
}

.login-card {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 24px;
  padding: 42px 34px;
  width: 100%;
  max-width: 430px;
  box-shadow: var(--shadow);
  text-align: left;
}

.dog-icon {
  width: 64px;
  margin-bottom: 14px;
}

.eyebrow {
  margin-bottom: 0.2rem;
  font-size: 0.76rem;
  color: var(--muted);
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

h1 {
  font-size: clamp(1.8rem, 4vw, 2.25rem);
  margin-bottom: 0.45rem;
}

.welcome {
  font-size: 0.96rem;
  color: var(--muted);
  line-height: 1.5;
  margin-bottom: 1.4rem;
}

.logo-section {
  text-align: center;
}

.input-group {
  margin-bottom: 0.85rem;
}

.input-group label {
  display: block;
  font-size: 0.86rem;
  font-weight: 700;
  color: var(--primary-strong);
  margin-bottom: 0.35rem;
}

.form input {
  width: 100%;
  padding: 0.85rem 0.95rem;
  background: var(--surface-soft);
  border: 1px solid var(--line);
  border-radius: 12px;
  color: var(--primary-strong);
  font-size: 0.95rem;
  transition: all 0.2s ease;
}

.form input::placeholder {
  color: color-mix(in srgb, var(--muted) 75%, white);
}

.form input:focus {
  outline: none;
  border-color: var(--primary);
  background: var(--surface);
  box-shadow: 0 0 0 3px color-mix(in srgb, var(--primary) 20%, transparent);
}

.btn-login {
  width: 100%;
  padding: 0.88rem;
  background: var(--primary);
  color: #ffffff;
  font-weight: 700;
  font-size: 1rem;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  margin: 0.6rem 0 1rem;
  transition: all 0.2s ease;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn-login:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 22px color-mix(in srgb, var(--primary-strong) 34%, transparent);
}

.or-text {
  display: block;
  margin: 0.9rem 0 0.65rem;
  font-size: 0.85rem;
  color: var(--muted);
  text-align: center;
}

.btn-social {
  width: 100%;
  padding: 0.77rem;
  border-radius: 12px;
  font-weight: 700;
  margin-bottom: 0.55rem;
  cursor: pointer;
  border: 1px solid transparent;
  transition: 0.2s;
}

.google {
  background: var(--surface-soft);
  color: var(--primary-strong);
  border-color: var(--line);
}

.google:hover {
  background: color-mix(in srgb, var(--accent) 16%, var(--surface));
}

.github {
  background: var(--primary-strong);
  color: var(--surface);
}

.github:hover {
  background: color-mix(in srgb, var(--primary-strong) 82%, #12212e);
}

.extra-links {
  margin-top: 1rem;
  font-size: 0.9rem;
  display: flex;
  justify-content: space-between;
  gap: 0.6rem;
  flex-wrap: wrap;
}

.extra-links a {
  color: var(--primary);
  text-decoration: none;
  font-weight: 600;
}

.extra-links a:hover {
  text-decoration: underline;
}

@media (max-width: 520px) {
  .login-card {
    padding: 30px 20px;
  }

  .extra-links {
    justify-content: center;
  }
}
</style>