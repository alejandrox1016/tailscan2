<script setup>
import { ref } from 'vue'
import QRCode from 'qrcode'

const nombre = ref('')
const contacto = ref('')
const preview = ref('')
const qrCanvas = ref(null)

const onImageChange = (e) => {
  const file = e.target.files[0]
  if (file) {
    const reader = new FileReader()
    reader.onload = (event) => {
      preview.value = event.target.result
    }
    reader.readAsDataURL(file)
  }
}

const crearQR = async () => {
  if (!qrCanvas.value || !nombre.value || !contacto.value) {
    alert('Por favor completa el nombre y el contacto')
    return
  }

  const data = `Nombre: ${nombre.value}\nContacto: ${contacto.value}`

  try {
    await QRCode.toCanvas(qrCanvas.value, data, {
      width: 280,
      margin: 2,
      color: { 
        dark: '#264653', 
        light: '#f7f7f5' 
      }
    })
  } catch (err) {
    console.error('Error al generar QR:', err)
  }
}
</script>

<template>
  <div class="qr-page">
    <div class="qr-container">
      <div class="header">
        <img src="/src/assets/img/mascota.png" alt="TailScan" class="logo-img" />
        <p class="eyebrow">Identificacion digital</p>
        <h1>Generador QR</h1>
        <p class="subtitle">Crea una ficha simple para identificar a tu mascota rapidamente.</p>
      </div>

      <form @submit.prevent class="form">
        <div class="input-group">
          <label>Nombre de la Mascota</label>
          <input v-model="nombre" type="text" placeholder="Ej: Max" required>
        </div>

        <div class="input-group">
          <label>Contacto (Teléfono o Email)</label>
          <input v-model="contacto" type="text" placeholder="Ej: 1234567890 o email" required>
        </div>

        <div class="input-group">
          <label>Foto de la Mascota (opcional)</label>
          <input type="file" accept="image/*" @change="onImageChange">
        </div>

        <div class="preview">
          <img v-if="preview" :src="preview" alt="Vista previa" />
          <span v-else>Vista previa de la imagen</span>
        </div>

        <button type="button" @click="crearQR" class="btn-generate">
          Generar codigo QR
        </button>

        <div class="qr-result">
          <canvas ref="qrCanvas"></canvas>
        </div>
      </form>
    </div>
  </div>
</template>

<style scoped>
.qr-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  position: relative;
}

.qr-page::before {
  content: '';
  position: absolute;
  top: 20px;
  left: 20px;
  width: 120px;
  height: 120px;
  background: url('/src/assets/img/mascota.png') center/contain no-repeat;
  opacity: 0.14;
  pointer-events: none;
}

.qr-container {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 24px;
  padding: 34px 30px;
  width: 100%;
  max-width: 500px;
  box-shadow: var(--shadow);
  text-align: left;
}

.header {
  margin-bottom: 1rem;
  text-align: center;
}

.logo-img {
  width: 64px;
  margin-bottom: 0.75rem;
}

.eyebrow {
  margin-bottom: 0.15rem;
  font-size: 0.76rem;
  color: var(--muted);
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

h1 {
  font-size: clamp(1.8rem, 4vw, 2.25rem);
  font-weight: 700;
  margin: 0;
}

.subtitle {
  font-size: 0.95rem;
  color: var(--muted);
  margin-top: 0.45rem;
}

.form {
  width: 100%;
}

.input-group {
  margin-bottom: 0.8rem;
  text-align: left;
}

.input-group label {
  display: block;
  margin-bottom: 0.35rem;
  font-weight: 700;
  color: var(--primary-strong);
  font-size: 0.86rem;
}

.input-group input {
  width: 100%;
  padding: 0.82rem 0.9rem;
  background: var(--surface-soft);
  border: 1px solid var(--line);
  border-radius: 12px;
  color: var(--primary-strong);
  font-size: 0.95rem;
  box-sizing: border-box;
}

.input-group input:focus {
  outline: none;
  border-color: var(--primary);
  background: var(--surface);
  box-shadow: 0 0 0 3px color-mix(in srgb, var(--primary) 20%, transparent);
}

.preview {
  border: 1.5px dashed var(--line);
  border-radius: 14px;
  min-height: 180px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: var(--surface-soft);
  margin: 0.9rem 0;
  overflow: hidden;
  color: var(--muted);
  font-size: 0.92rem;
}

.preview img {
  max-width: 100%;
  max-height: 100%;
  object-fit: cover;
}

.btn-generate {
  width: 100%;
  padding: 0.9rem;
  background: var(--primary);
  color: #ffffff;
  font-weight: 700;
  font-size: 1rem;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  margin: 0.65rem 0 1rem;
  transition: all 0.2s;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn-generate:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 22px color-mix(in srgb, var(--primary-strong) 34%, transparent);
}

.qr-result {
  margin-top: 0.2rem;
  padding: 1rem;
  background: var(--surface-soft);
  border: 1px solid var(--line);
  border-radius: 14px;
  display: flex;
  justify-content: center;
}

@media (max-width: 520px) {
  .qr-container {
    padding: 26px 18px;
  }
}
</style>