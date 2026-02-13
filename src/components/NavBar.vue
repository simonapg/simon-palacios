<template>
  <header class="nav">
    <div class="nav__brand">{{ brand }}</div>
    <nav class="nav__links">
      <a v-for="item in items" :key="item.href" :href="item.href">
        {{ item.label }}
      </a>
    </nav>
  </header>
</template>

<script>
export default {
  name: 'NavBar',
  props: {
    brand: {
      type: String,
      required: true
    },
    items: {
      type: Array,
      required: true
    }
  }
}
</script>

<style scoped>
.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 22px 8vw;
  background: #f3f1ee;
  position: sticky;
  top: 0;
  z-index: 10;
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}

.nav__brand {
  font-weight: 700;
  font-size: 1.2rem;
  letter-spacing: 0.02em;
}

.nav__links {
  display: flex;
  gap: 1.6rem;
  font-size: 0.98rem;
  color: #6f6a64;
}

.nav__links a:hover {
  color: #2c2a27;
}

@media (max-width: 720px) {
  .nav {
    flex-direction: column;
    gap: 12px;
  }

  .nav__links {
    flex-wrap: wrap;
    justify-content: center;
  }
}
</style>
