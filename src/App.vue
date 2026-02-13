<template>
  <div v-if="page" class="page">
    <NavBar :brand="page.brand" :items="page.nav" />

    <main>
      <section id="inicio" class="hero">
        <div class="hero__content">
          <p class="hero__pill">Cocina minimalista</p>
          <h1>{{ page.hero.title }}</h1>
          <p class="hero__subtitle">{{ page.hero.subtitle }}</p>
          <div class="hero__actions">
            <a class="btn btn--primary" :href="page.hero.cta.href">
              {{ page.hero.cta.label }}
            </a>
            <a class="btn btn--ghost" :href="page.hero.secondary.href">
              {{ page.hero.secondary.label }}
            </a>
          </div>
        </div>
        <div class="hero__card">
          <h3>{{ page.info.title }}</h3>
          <p>{{ page.info.text }}</p>
          <ul>
            <li v-for="bullet in page.info.bullets" :key="bullet">
              {{ bullet }}
            </li>
          </ul>
        </div>
      </section>

      <CardsSection
        :title="page.cardsTitle"
        :subtitle="page.cardsSubtitle"
        :cards="page.cards"
      />

      <section id="sobre" class="about">
        <div class="about__content">
          <h2>Una cocina simple y honesta</h2>
          <p>
            Técnicas básicas, ingredientes reales y pasos claros para cocinar sin
            prisa.
          </p>
        </div>
        <div class="about__stats">
          <div>
            <strong>30+</strong>
            <span>Recetas base</span>
          </div>
          <div>
            <strong>15</strong>
            <span>Técnicas esenciales</span>
          </div>
          <div>
            <strong>5 min</strong>
            <span>Preparación mínima</span>
          </div>
        </div>
      </section>

      <section id="contacto" class="contact">
        <div>
          <h2>{{ page.contact.title }}</h2>
          <p>{{ page.contact.text }}</p>
        </div>
        <button class="btn btn--primary">{{ page.contact.button }}</button>
      </section>
    </main>

    <footer class="footer">
      {{ page.footer }}
    </footer>
  </div>
</template>

<script>
import NavBar from './components/NavBar.vue'
import CardsSection from './components/CardsSection.vue'
import landingData from './data/landing.json'

export default {
  name: 'App',
  components: {
    NavBar,
    CardsSection
  },
  data() {
    return {
      page: null
    }
  },
  mounted() {
    this.page = landingData
  }
}
</script>

<style>
:root {
  color-scheme: light;
  --bg: #f3f1ee;
  --surface: #ffffff;
  --surface-2: #ece7e2;
  --text: #2c2a27;
  --muted: #6f6a64;
  --primary: #7d7468;
  --accent: #a18d7a;
  --radius: 14px;
  font-family: "Inter", "Segoe UI", system-ui, -apple-system, sans-serif;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
}

a {
  color: inherit;
  text-decoration: none;
}

.page {
  min-height: 100vh;
}

main {
  display: flex;
  flex-direction: column;
  gap: 40px;
}

.hero {
  padding: 72px 8vw 32px;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 28px;
  align-items: center;
}

.hero__content h1 {
  font-size: clamp(2.4rem, 3vw, 3.4rem);
  margin: 16px 0;
}

.hero__subtitle {
  color: var(--muted);
  line-height: 1.7;
}

.hero__actions {
  margin-top: 24px;
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

.hero__pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: var(--surface-2);
  color: var(--primary);
  padding: 6px 12px;
  border-radius: 999px;
  font-weight: 600;
  font-size: 0.82rem;
}

.hero__card {
  background: var(--surface);
  border-radius: var(--radius);
  padding: 24px;
  border: 1px solid rgba(0, 0, 0, 0.06);
  display: grid;
  gap: 12px;
}

.hero__card ul {
  list-style: none;
  display: grid;
  gap: 10px;
  color: var(--muted);
}

.hero__card li::before {
  content: "•";
  color: var(--accent);
  margin-right: 8px;
}

.btn {
  padding: 10px 18px;
  border-radius: 999px;
  border: 1px solid transparent;
  cursor: pointer;
  font-weight: 600;
  transition: background 0.2s ease, color 0.2s ease;
}

.btn--primary {
  background: var(--primary);
  color: #fff;
  box-shadow: none;
}

.btn--ghost {
  background: transparent;
  border-color: rgba(0, 0, 0, 0.15);
  color: var(--text);
}

.btn:hover {
  background: var(--surface-2);
}

.about {
  padding: 40px 8vw;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 26px;
  align-items: center;
}

.about__content p {
  color: var(--muted);
  line-height: 1.6;
}

.about__stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  gap: 18px;
  background: var(--surface-2);
  padding: 20px;
  border-radius: var(--radius);
}

.about__stats strong {
  font-size: 1.6rem;
  display: block;
}

.about__stats span {
  color: var(--muted);
  font-size: 0.9rem;
}

.contact {
  margin: 0 8vw 40px;
  background: var(--surface);
  padding: 24px;
  border-radius: var(--radius);
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  align-items: center;
  justify-content: space-between;
  border: 1px solid rgba(0, 0, 0, 0.06);
}

.contact p {
  color: var(--text);
  opacity: 0.9;
}

.footer {
  padding: 30px 8vw 40px;
  text-align: center;
  color: var(--muted);
  border-top: 1px solid rgba(0, 0, 0, 0.06);
}
</style>
