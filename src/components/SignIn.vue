<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { insforge } from '../lib/insforgeClient'

const fullname = ref('')
const username = ref('')
const email = ref('')
const password = ref('')
const confirmPassword = ref('')
const router = useRouter()

const register = async (e) => {
  e.preventDefault()

  if (password.value.length < 6) {
    alert('La contraseña debe tener al menos 6 caracteres')
    return
  }
  if (password.value !== confirmPassword.value) {
    alert('Las contraseñas no coinciden')
    return
  }

  try {
    const { error } = await insforge.auth.signUp({
      email: email.value,
      password: password.value,
      name: fullname.value
    })

    if (error) throw error

    alert('¡Registro exitoso! Revisa tu correo para verificar tu cuenta.')
    router.push('/')
  } catch (error) {
    alert('Error al registrarse: ' + error.message)
  }
}
</script>

<template>
  <div class="register-page">
    <div class="register-card">
      <div class="logo-section">
        <img src="/src/assets/img/mascota.png" alt="TailScan" class="dog-icon" />
        <p class="eyebrow">Nuevo acceso</p>
        <h1>Crea tu cuenta</h1>
        <p class="welcome">Empieza a registrar mascotas y gestionar tus codigos QR.</p>
      </div>

      <form @submit="register" class="form">
        <div class="input-group">
          <label>Nombre completo</label>
          <input v-model="fullname" type="text" placeholder="Nombre completo" required>
        </div>
        <div class="input-group">
          <label>Usuario</label>
          <input v-model="username" type="text" placeholder="Usuario" required>
        </div>
        <div class="input-group">
          <label>Correo electronico</label>
          <input v-model="email" type="email" placeholder="Correo electrónico" required>
        </div>
        <div class="input-group">
          <label>Contrasena</label>
          <input v-model="password" type="password" placeholder="Contraseña" required>
        </div>
        <div class="input-group">
          <label>Confirmar contrasena</label>
          <input v-model="confirmPassword" type="password" placeholder="Confirmar contraseña" required>
        </div>

        <button type="submit" class="btn-register">
          Registrarse
        </button>
      </form>

      <div class="footer-links">
        <p>¿Ya tienes cuenta? <router-link to="/">Iniciar sesión</router-link></p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.register-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  position: relative;
}

.register-page::before {
  content: '';
  position: absolute;
  bottom: 24px;
  left: 24px;
  width: 120px;
  height: 120px;
  background: url('/src/assets/img/mascota.png') center/contain no-repeat;
  opacity: 0.16;
  pointer-events: none;
}

.register-card {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 24px;
  padding: 38px 32px;
  width: 100%;
  max-width: 460px;
  box-shadow: var(--shadow);
  text-align: left;
}

.logo-section {
  margin-bottom: 1.2rem;
  text-align: center;
}

.dog-icon {
  width: 62px;
  margin-bottom: 0.8rem;
}

.eyebrow {
  font-size: 0.76rem;
  color: var(--muted);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: 0.2rem;
}

h1 {
  font-size: clamp(1.8rem, 4vw, 2.2rem);
  margin: 0 0 0.35rem;
}

.welcome {
  font-size: 0.95rem;
  color: var(--muted);
}

.form {
  width: 100%;
}

.input-group {
  margin-bottom: 0.75rem;
}

.input-group label {
  display: block;
  font-size: 0.84rem;
  font-weight: 700;
  color: var(--primary-strong);
  margin-bottom: 0.3rem;
}

.form input {
  width: 100%;
  padding: 0.82rem 0.9rem;
  background: var(--surface-soft);
  border: 1px solid var(--line);
  border-radius: 12px;
  color: var(--primary-strong);
  font-size: 0.95rem;
  box-sizing: border-box;
}

.form input:focus {
  outline: none;
  border-color: var(--primary);
  background: var(--surface);
  box-shadow: 0 0 0 3px color-mix(in srgb, var(--primary) 20%, transparent);
}

.btn-register {
  width: 100%;
  padding: 0.88rem;
  background: var(--primary);
  color: #ffffff;
  font-weight: 700;
  font-size: 1rem;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  margin-top: 0.6rem;
  transition: all 0.2s;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn-register:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 22px color-mix(in srgb, var(--primary-strong) 34%, transparent);
}

.footer-links {
  margin-top: 1rem;
  font-size: 0.92rem;
  text-align: center;
  color: var(--muted);
}

.footer-links a,
.footer-links router-link {
  color: var(--primary);
  text-decoration: none;
  font-weight: 700;
}

.footer-links a:hover {
  text-decoration: underline;
}

@media (max-width: 520px) {
  .register-card {
    padding: 28px 20px;
  }
}
</style>