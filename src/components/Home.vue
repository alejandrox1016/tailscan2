<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { insforge } from '../lib/insforgeClient'
import { useRouter } from 'vue-router'

const router = useRouter()
const user = ref(null)
const heroSlideIndex = ref(0)
const storySlideIndex = ref(0)
const selectedFilter = ref('Todos')

const heroSlides = [
  {
    src: '/src/assets/img/cachorro.jpg',
    title: 'Rescate feliz',
    subtitle: 'Cada registro QR ayuda a que vuelvan a casa.'
  },
  {
    src: '/Multimedia.jpg',
    title: 'Conexion real',
    subtitle: 'Un simple escaneo puede cambiar toda una historia.'
  },
  {
    src: '/src/assets/img/mascota.png',
    title: 'Identidad segura',
    subtitle: 'Datos claros para actuar rapido cuando importa.'
  }
]

const adoptionFilters = ['Todos', 'Perros', 'Gatos', 'Perritos', 'Adultos']

const storySlides = [
  {
    name: 'Luna',
    age: '2 anos',
    image: '/src/assets/img/cachorro.jpg',
    rescue: 'Rescatada de una calle transitada',
    line: 'Hoy duerme tranquila y espera una familia para siempre.'
  },
  {
    name: 'Bruno',
    age: '4 anos',
    image: '/Multimedia.jpg',
    rescue: 'Supero una etapa de abandono',
    line: 'Ahora mueve la cola con cada persona que se acerca.'
  },
  {
    name: 'Mia',
    age: '1 ano',
    image: '/src/assets/img/mascota.png',
    rescue: 'Llego asustada al refugio',
    line: 'Aprendio a confiar y solo quiere un abrazo diario.'
  },
  {
    name: 'Nina',
    age: '3 anos',
    image: '/src/assets/img/cachorro.jpg',
    rescue: 'Fue encontrada en una plaza',
    line: 'Es juguetona, dulce y companera para toda aventura.'
  },
  {
    name: 'Toby',
    age: '2 anos',
    image: '/Multimedia.jpg',
    rescue: 'Recibio cuidados de emergencia',
    line: 'Hoy busca una casa donde lo quieran para siempre.'
  }
]

const adoptionCards = [
  {
    name: 'Nina',
    age: '2 anos',
    type: 'Perros',
    stage: 'Perritos',
    location: 'Zona Norte',
    image: '/src/assets/img/cachorro.jpg',
    mood: 'Juguetona y super sociable.'
  },
  {
    name: 'Bruno',
    age: '4 anos',
    type: 'Perros',
    stage: 'Adultos',
    location: 'Centro',
    image: '/Multimedia.jpg',
    mood: 'Tranquilo, noble y muy carinoso.'
  },
  {
    name: 'Mora',
    age: '1 ano',
    type: 'Gatos',
    stage: 'Perritos',
    location: 'Zona Sur',
    image: '/src/assets/img/mascota.png',
    mood: 'Curiosa, tierna y le encanta jugar.'
  }
]

let carouselTimer = null

onMounted(async () => {
  const { data, error } = await insforge.auth.getCurrentUser()
  if (error) user.value = null
  else user.value = data.user || null

  if (!user.value) router.push('/')

  carouselTimer = window.setInterval(() => {
    heroSlideIndex.value = (heroSlideIndex.value + 1) % heroSlides.length
    storySlideIndex.value = (storySlideIndex.value + 1) % storySlides.length
  }, 3600)
})

onBeforeUnmount(() => {
  if (carouselTimer) window.clearInterval(carouselTimer)
})

const goToGeneradorQR = () => router.push('/generador-qr')
const goToLogin = () => router.push('/')
const scrollToSection = (id) => {
  const section = document.getElementById(id)
  if (section) section.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

const activeHero = computed(() => heroSlides[heroSlideIndex.value])
const activeStory = computed(() => storySlides[storySlideIndex.value])

const filteredAdoptions = computed(() => {
  if (selectedFilter.value === 'Todos') return adoptionCards

  return adoptionCards.filter(
    (pet) => pet.type === selectedFilter.value || pet.stage === selectedFilter.value
  )
})

const nextStory = () => {
  storySlideIndex.value = (storySlideIndex.value + 1) % storySlides.length
}

const prevStory = () => {
  storySlideIndex.value =
    (storySlideIndex.value - 1 + storySlides.length) % storySlides.length
}
</script>

<template>
  <div class="home-page">
    <header class="topbar">
      <div class="brand" @click="goToLogin" role="button" tabindex="0">
        <img src="/src/assets/img/mascota.png" alt="TailScan" class="brand-logo" />
        <div>
          <p class="eyebrow">Comunidad de bienestar animal</p>
          <h1>TailScan</h1>
        </div>
      </div>

      <nav class="menu">
        <button type="button" class="menu-item active">Inicio</button>
        <button type="button" class="menu-item" @click="goToGeneradorQR">Registrar mascota</button>
        <button type="button" class="menu-item" @click="scrollToSection('adopciones')">Adopciones</button>
        <button type="button" class="menu-item" @click="scrollToSection('servicios')">Servicios</button>
      </nav>
    </header>

    <main class="hero-wrap">
      <section class="hero-copy">
        <p class="chip">Tu mascota, segura en segundos</p>
        <h2>
          Identidad clara para
          <span>quien mas quieres</span>
        </h2>
        <p class="lead">
          Registra a tu mascota en minutos. Si se pierde, podran contactarte rapido.
          Tambien puedes descubrir adopciones y servicios confiables.
        </p>

        <div class="hero-actions">
          <button class="btn btn-primary" @click="goToGeneradorQR">Crear QR ahora</button>
          <button class="btn btn-light">Ver mascotas en adopcion</button>
        </div>

        <div class="mini-stats">
          <article>
            <strong>+500</strong>
            <span>mascotas registradas</span>
          </article>
          <article>
            <strong>24/7</strong>
            <span>acceso a datos QR</span>
          </article>
          <article>
            <strong>1 clic</strong>
            <span>para compartir contacto</span>
          </article>
        </div>
      </section>

      <section class="hero-media">
        <div class="photo-frame">
          <img :src="activeHero.src" :alt="activeHero.title" class="main-image" />
          <div class="floating-tag">Amor en cada huella</div>
        </div>

        <div class="carousel-copy">
          <h4>{{ activeHero.title }}</h4>
          <p>{{ activeHero.subtitle }}</p>
          <div class="carousel-dots">
            <button
              v-for="(_, idx) in heroSlides"
              :key="idx"
              type="button"
              class="dot"
              :class="{ active: idx === heroSlideIndex }"
              @click="heroSlideIndex = idx"
              :aria-label="`Mostrar slide ${idx + 1}`"
            />
          </div>
        </div>
      </section>
    </main>

    <section class="pets-section">
      <div class="pets-head">
        <p class="chip">Mascotas protagonistas</p>
        <h3>Historias que valen una segunda oportunidad</h3>
      </div>

      <div class="pets-grid">
        <article class="pet-card">
          <img src="/src/assets/img/cachorro.jpg" alt="Mascota juguetona" class="pet-photo" />
          <h4>Luna</h4>
          <p>Activa, curiosa y siempre lista para pasear.</p>
        </article>
        <article class="pet-card">
          <img src="/src/assets/img/mascota.png" alt="Mascota sonriente" class="pet-photo" />
          <h4>Toby</h4>
          <p>Companero fiel con una energia que enamora.</p>
        </article>
        <article class="pet-card">
          <img src="/Multimedia.jpg" alt="Mascota en retrato" class="pet-photo" />
          <h4>Mia</h4>
          <p>Dulce, carinosa y con su QR siempre a mano.</p>
        </article>
      </div>
    </section>

    <section id="adopciones" class="adoption-section">
      <div class="adoption-head">
        <p class="chip">Modo adopciones</p>
        <h3>Conoce mascotas listas para un nuevo hogar</h3>
        <p>
          Filtra rapido y elige el perfil que mejor encaja contigo.
        </p>
      </div>

      <div class="story-carousel">
        <button type="button" class="story-nav" @click="prevStory" aria-label="Anterior historia">‹</button>

        <article class="story-card">
          <img :src="activeStory.image" :alt="activeStory.name" class="story-image" />
          <div class="story-body">
            <p class="story-tag">Historia real</p>
            <h4>{{ activeStory.name }} · {{ activeStory.age }}</h4>
            <p class="story-rescue">{{ activeStory.rescue }}</p>
            <p class="story-line">{{ activeStory.line }}</p>
            <button type="button" class="btn btn-primary">Quiero adoptarlo</button>
          </div>
        </article>

        <button type="button" class="story-nav" @click="nextStory" aria-label="Siguiente historia">›</button>
      </div>

      <div class="story-dots">
        <button
          v-for="(_, idx) in storySlides"
          :key="idx"
          type="button"
          class="dot"
          :class="{ active: idx === storySlideIndex }"
          @click="storySlideIndex = idx"
          :aria-label="`Ir a historia ${idx + 1}`"
        />
      </div>

      <div class="adoption-filters">
        <button
          v-for="filter in adoptionFilters"
          :key="filter"
          type="button"
          class="filter-chip"
          :class="{ active: selectedFilter === filter }"
          @click="selectedFilter = filter"
        >
          {{ filter }}
        </button>
      </div>

      <div class="adoption-grid">
        <article v-for="pet in filteredAdoptions" :key="pet.name" class="adoption-card">
          <img :src="pet.image" :alt="pet.name" class="adoption-image" />
          <div class="adoption-body">
            <div class="adoption-top">
              <h4>{{ pet.name }}</h4>
              <span class="badge">{{ pet.age }}</span>
            </div>
            <p class="adoption-mood">{{ pet.mood }}</p>
            <div class="meta-row">
              <span>{{ pet.type }}</span>
              <span>{{ pet.stage }}</span>
              <span>{{ pet.location }}</span>
            </div>
            <button type="button" class="btn btn-primary adoption-btn">Quiero conocerlo</button>
          </div>
        </article>
      </div>
    </section>

    <section id="servicios" class="services-section">
      <div class="services-head">
        <p class="chip">Servicios TailScan</p>
        <h3>Herramientas utiles para su cuidado diario</h3>
      </div>

      <div class="services-grid">
        <article class="service-card">
          <h4>Identificacion QR</h4>
          <p>Una ficha simple con tus datos para actuar rapido si se extravia.</p>
        </article>
        <article class="service-card">
          <h4>Red de adopcion</h4>
          <p>Perfiles claros para conectar con refugios y familias responsables.</p>
        </article>
        <article class="service-card">
          <h4>Acompañamiento</h4>
          <p>Guias practicas para una adaptacion tranquila y segura.</p>
        </article>
      </div>
    </section>

    <section class="testimonial-section">
      <article class="testimonial-card">
        <p class="quote">
          "Gracias a su QR encontramos a Kira en menos de dos horas. La persona que la vio
          escaneo el codigo y nos llamo de inmediato."
        </p>
        <p class="author">Mariana R. · Usuaria TailScan</p>
      </article>
      <article class="testimonial-card">
        <p class="quote">
          "Adoptamos a Bruno desde la app. El perfil era claro, honesto y nos enamoramos al instante."
        </p>
        <p class="author">Carlos y Ana · Familia adoptante</p>
      </article>
    </section>

    <section class="closing-cta">
      <h3>Una mascota protegida, una familia mas tranquila</h3>
      <p>Empieza hoy y crea su identificacion en menos de un minuto.</p>
      <button type="button" class="btn btn-primary" @click="goToGeneradorQR">Empezar ahora</button>
    </section>

    <section class="team-section">
      <div class="team-head">
        <p class="chip">Equipo TailScan</p>
        <h3>Equipo que impulsa este proyecto</h3>
      </div>

      <div class="team-grid">
        <div class="team-card">
          <img src="/src/assets/img/aida.png" alt="Aida Lopez" class="team-img" />
          <h4>Aida Lopez</h4>
        </div>
        <div class="team-card">
          <img src="/src/assets/img/naho.png" alt="Nahomy Flores" class="team-img" />
          <h4>Nahomy Flores</h4>
        </div>
        <div class="team-card">
          <img src="/src/assets/img/gerardo.png" alt="Gerardo Echeverria" class="team-img" />
          <h4>Gerardo Echeverria</h4>
        </div>
        <div class="team-card">
          <img src="/src/assets/img/lis.png" alt="Lisdary Diaz" class="team-img" />
          <h4>Lisdary Diaz</h4>
        </div>
        <div class="team-card">
          <img src="/src/assets/img/avril.png" alt="Avril Rendon" class="team-img" />
          <h4>Avril Rendon</h4>
        </div>
      </div>
    </section>

    <footer class="site-footer">
      <p>TailScan · Cuidado, tecnologia y adopcion responsable.</p>
    </footer>
  </div>
</template>

<style scoped>
.home-page {
  min-height: 100vh;
  padding: 1.4rem clamp(1rem, 2.5vw, 2.5rem) 3.5rem;
}

.topbar {
  max-width: 1180px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 0.9rem 1.1rem;
  border: 1px solid color-mix(in srgb, var(--line) 80%, #ffffff);
  border-radius: var(--radius-lg);
  background: color-mix(in srgb, var(--surface) 88%, transparent);
  backdrop-filter: blur(10px);
}

.brand {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  cursor: pointer;
}

.brand-logo {
  width: 50px;
  height: 50px;
}

.eyebrow {
  font-size: 0.74rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--muted);
}

.brand h1 {
  font-size: clamp(1.45rem, 3vw, 1.8rem);
}

.menu {
  display: flex;
  gap: 0.4rem;
  flex-wrap: wrap;
  justify-content: flex-end;
}

.menu-item {
  border: none;
  background: transparent;
  color: var(--muted);
  padding: 0.6rem 0.8rem;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
}

.menu-item:hover {
  background: var(--surface-soft);
}

.menu-item.active {
  background: var(--primary);
  color: #ffffff;
}

.hero-wrap {
  max-width: 1180px;
  margin: 2rem auto 0;
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 1.6rem;
}

.hero-copy,
.hero-media {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
}

.hero-copy {
  padding: clamp(1.2rem, 3vw, 2.2rem);
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.chip {
  width: fit-content;
  background: color-mix(in srgb, var(--primary) 12%, #ffffff);
  color: var(--primary-strong);
  font-weight: 700;
  font-size: 0.78rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  border-radius: 999px;
  padding: 0.45rem 0.85rem;
}

.hero-copy h2 {
  font-size: clamp(2rem, 4.8vw, 3.2rem);
  line-height: 1.04;
}

.hero-copy h2 span {
  color: var(--primary);
}

.lead {
  color: var(--muted);
  line-height: 1.6;
  max-width: 58ch;
}

.hero-actions {
  display: flex;
  gap: 0.8rem;
  flex-wrap: wrap;
}

.btn {
  border: none;
  border-radius: 12px;
  padding: 0.78rem 1.2rem;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn-primary {
  background: var(--primary);
  color: #ffffff;
}

.btn-primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 10px 20px rgba(102, 56, 33, 0.2);
}

.btn-light {
  background: color-mix(in srgb, var(--primary) 10%, #ffffff);
  color: var(--primary-strong);
}

.mini-stats {
  margin-top: 0.6rem;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.6rem;
}

.mini-stats article {
  background: color-mix(in srgb, var(--surface-soft) 75%, var(--surface));
  border: 1px solid var(--line);
  border-radius: 12px;
  padding: 0.75rem;
}

.mini-stats strong {
  display: block;
  color: var(--primary-strong);
  font-size: 1.05rem;
}

.mini-stats span {
  color: var(--muted);
  font-size: 0.8rem;
}

.hero-media {
  padding: 1rem;
  display: grid;
  place-items: center;
  position: relative;
  align-content: center;
  gap: 0.85rem;
}

.photo-frame {
  position: relative;
  width: 100%;
  border-radius: 18px;
  overflow: hidden;
}

.photo-frame::after {
  content: '';
  position: absolute;
  inset: auto 0 0 0;
  height: 38%;
  background: rgba(18, 42, 75, 0.16);
}

.main-image {
  width: 100%;
  height: 100%;
  max-height: 540px;
  object-fit: cover;
  display: block;
}

.floating-tag {
  position: absolute;
  right: 0.9rem;
  bottom: 0.9rem;
  background: color-mix(in srgb, var(--primary) 90%, #ffffff);
  color: #ffffff;
  font-weight: 700;
  font-size: 0.82rem;
  border-radius: 999px;
  padding: 0.42rem 0.75rem;
  border: 1px solid color-mix(in srgb, var(--line) 55%, #ffffff);
}

.carousel-copy {
  width: 100%;
  background: color-mix(in srgb, var(--surface-soft) 66%, #ffffff);
  border: 1px solid var(--line);
  border-radius: 14px;
  padding: 0.8rem;
}

.carousel-copy h4 {
  color: var(--primary-strong);
}

.carousel-copy p {
  margin-top: 0.4rem;
  color: var(--muted);
  font-size: 0.9rem;
}

.carousel-dots {
  margin-top: 0.65rem;
  display: flex;
  gap: 0.4rem;
}

.dot {
  width: 11px;
  height: 11px;
  border-radius: 999px;
  border: none;
  cursor: pointer;
  background: color-mix(in srgb, var(--line) 55%, #ffffff);
}

.dot.active {
  width: 24px;
  background: var(--primary);
}

.pets-section {
  max-width: 1180px;
  margin: 1.6rem auto 0;
  padding: clamp(1rem, 2.5vw, 2rem);
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
}

.adoption-section {
  max-width: 1180px;
  margin: 1.6rem auto 0;
  padding: clamp(1rem, 2.5vw, 2rem);
  background: #ffffff;
  border: 1px solid var(--line);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
}

.services-section {
  max-width: 1180px;
  margin: 1.6rem auto 0;
  padding: clamp(1rem, 2.5vw, 2rem);
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
}

.services-head h3 {
  margin-top: 0.55rem;
}

.services-grid {
  margin-top: 0.9rem;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 0.9rem;
}

.service-card {
  border: 1px solid var(--line);
  border-radius: 14px;
  padding: 0.95rem;
  background: color-mix(in srgb, var(--surface-soft) 52%, #ffffff);
}

.service-card h4 {
  color: var(--primary-strong);
}

.service-card p {
  margin-top: 0.45rem;
  color: var(--muted);
  line-height: 1.45;
}

.testimonial-section {
  max-width: 1180px;
  margin: 1.6rem auto 0;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 0.9rem;
}

.testimonial-card {
  background: #ffffff;
  border: 1px solid var(--line);
  border-radius: 16px;
  padding: 1rem;
  box-shadow: var(--shadow);
}

.quote {
  color: var(--text);
  line-height: 1.5;
  font-weight: 600;
}

.author {
  margin-top: 0.75rem;
  color: var(--muted);
  font-size: 0.88rem;
}

.closing-cta {
  max-width: 1180px;
  margin: 1.6rem auto 0;
  padding: clamp(1rem, 2.5vw, 2rem);
  border-radius: var(--radius-lg);
  border: 1px solid var(--line);
  background: var(--surface-soft);
  text-align: center;
}

.closing-cta p {
  margin-top: 0.5rem;
  color: var(--muted);
}

.closing-cta .btn {
  margin-top: 0.9rem;
}

.site-footer {
  max-width: 1180px;
  margin: 1.2rem auto 0;
  padding: 0.9rem 0.2rem 0;
  border-top: 1px solid var(--line);
  text-align: center;
  color: var(--muted);
  font-size: 0.86rem;
}

.story-carousel {
  margin-top: 1rem;
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: 0.7rem;
}

.story-nav {
  width: 40px;
  height: 40px;
  border: 1px solid var(--line);
  border-radius: 999px;
  background: #ffffff;
  color: var(--primary-strong);
  font-size: 1.4rem;
  line-height: 1;
  cursor: pointer;
}

.story-card {
  border: 1px solid var(--line);
  border-radius: 18px;
  overflow: hidden;
  background: #ffffff;
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
}

.story-image {
  width: 100%;
  height: 100%;
  max-height: 260px;
  object-fit: cover;
}

.story-body {
  padding: 1rem;
}

.story-tag {
  width: fit-content;
  background: color-mix(in srgb, var(--primary) 10%, #ffffff);
  color: var(--primary-strong);
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding: 0.35rem 0.55rem;
}

.story-body h4 {
  margin-top: 0.55rem;
  color: var(--primary-strong);
}

.story-rescue {
  margin-top: 0.45rem;
  color: var(--muted);
  font-size: 0.9rem;
  font-weight: 700;
}

.story-line {
  margin-top: 0.4rem;
  color: var(--muted);
  line-height: 1.45;
}

.story-body .btn {
  margin-top: 0.7rem;
}

.story-dots {
  margin-top: 0.6rem;
  display: flex;
  justify-content: center;
  gap: 0.4rem;
}

.adoption-head p {
  margin-top: 0.55rem;
  max-width: 64ch;
  color: var(--muted);
}

.adoption-filters {
  margin-top: 0.9rem;
  display: flex;
  gap: 0.55rem;
  flex-wrap: wrap;
}

.filter-chip {
  border: 1px solid var(--line);
  background: color-mix(in srgb, var(--surface-soft) 68%, #ffffff);
  color: var(--primary-strong);
  font-weight: 700;
  padding: 0.45rem 0.75rem;
  border-radius: 999px;
  cursor: pointer;
}

.filter-chip.active {
  background: var(--primary);
  color: #ffffff;
  border-color: transparent;
}

.adoption-grid {
  margin-top: 1rem;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 0.9rem;
}

.adoption-card {
  border: 1px solid var(--line);
  border-radius: 16px;
  overflow: hidden;
  background: color-mix(in srgb, var(--surface-soft) 60%, #ffffff);
}

.adoption-image {
  width: 100%;
  height: 190px;
  object-fit: cover;
}

.adoption-body {
  padding: 0.85rem;
}

.adoption-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem;
}

.adoption-top h4 {
  color: var(--primary-strong);
}

.badge {
  font-size: 0.76rem;
  font-weight: 700;
  background: color-mix(in srgb, var(--primary) 10%, #ffffff);
  color: var(--primary-strong);
  border-radius: 999px;
  padding: 0.35rem 0.55rem;
}

.adoption-mood {
  margin-top: 0.5rem;
  color: var(--muted);
  font-size: 0.9rem;
}

.meta-row {
  margin-top: 0.6rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
}

.meta-row span {
  font-size: 0.76rem;
  font-weight: 700;
  border: 1px solid var(--line);
  padding: 0.28rem 0.5rem;
  border-radius: 999px;
  color: var(--primary-strong);
}

.adoption-btn {
  margin-top: 0.75rem;
  width: 100%;
}

.pets-head {
  margin-bottom: 1rem;
}

.pets-head h3 {
  margin-top: 0.6rem;
  font-size: clamp(1.45rem, 3.5vw, 1.9rem);
}

.pets-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 0.9rem;
}

.pet-card {
  background: #ffffff;
  border: 1px solid var(--line);
  border-radius: 16px;
  padding: 0.8rem;
  box-shadow: var(--shadow);
}

.pet-photo {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 12px;
}

.pet-card h4 {
  margin-top: 0.65rem;
  color: var(--primary-strong);
}

.pet-card p {
  margin-top: 0.35rem;
  color: var(--muted);
  font-size: 0.92rem;
  line-height: 1.45;
}

.team-section {
  max-width: 1180px;
  margin: 1.6rem auto 0;
  padding: clamp(1rem, 2.5vw, 2rem);
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
}

.team-head {
  margin-bottom: 1.1rem;
}

.team-head h3 {
  margin-top: 0.6rem;
  font-size: clamp(1.5rem, 3.5vw, 2rem);
}

.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
  gap: 0.8rem;
}

.team-card {
  background: var(--surface-soft);
  border: 1px solid var(--line);
  border-radius: 16px;
  padding: 0.8rem;
  text-align: center;
}

.home-page,
.hero-copy,
.hero-media,
.pets-section,
.adoption-section,
.services-section,
.testimonial-section,
.closing-cta,
.team-section {
  animation: rise-in 0.7s ease both;
}

.hero-media {
  animation-delay: 0.08s;
}

.pets-section {
  animation-delay: 0.15s;
}

.adoption-section {
  animation-delay: 0.19s;
}

.services-section {
  animation-delay: 0.22s;
}

.testimonial-section {
  animation-delay: 0.24s;
}

.closing-cta {
  animation-delay: 0.26s;
}

.team-section {
  animation-delay: 0.28s;
}

@keyframes rise-in {
  from {
    opacity: 0;
    transform: translateY(14px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.team-img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: 12px;
}

.team-card h4 {
  margin-top: 0.65rem;
  font-size: 1rem;
}

@media (max-width: 980px) {
  .hero-wrap {
    grid-template-columns: 1fr;
  }

  .mini-stats {
    grid-template-columns: 1fr;
  }

  .pet-photo {
    height: 180px;
  }

  .story-card {
    grid-template-columns: 1fr;
  }

  .story-image {
    max-height: 200px;
  }

  .story-carousel {
    grid-template-columns: 1fr;
  }

  .story-nav {
    display: none;
  }
}

@media (max-width: 760px) {
  .topbar {
    align-items: flex-start;
    flex-direction: column;
  }

  .menu {
    width: 100%;
    justify-content: flex-start;
  }
}
</style>