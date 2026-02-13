<template>
  <article class="card">
    <div class="card__icon">{{ icon }}</div>
    <div class="card__body">
      <h3>{{ title }}</h3>
      <p>{{ text }}</p>
    </div>
    <span class="card__tag">{{ tag }}</span>
  </article>
</template>

<script>
export default {
  name: 'CardItem',
  props: {
    title: {
      type: String,
      required: true
    },
    text: {
      type: String,
      required: true
    },
    tag: {
      type: String,
      required: true
    },
    icon: {
      type: String,
      required: true
    }
  }
}
</script>

<style scoped>
.card {
  background: #ffffff;
  border-radius: 14px;
  padding: 24px;
  border: 1px solid rgba(0, 0, 0, 0.06);
  display: grid;
  gap: 16px;
  position: relative;
  overflow: hidden;
  min-height: 220px;
  transition: border 0.2s ease;
}

.card:hover {
  border-color: rgba(0, 0, 0, 0.18);
}

.card__icon {
  font-size: 1.8rem;
  width: 48px;
  height: 48px;
  background: #ece7e2;
  display: grid;
  place-items: center;
  border-radius: 14px;
}

.card__body h3 {
  font-size: 1.2rem;
  margin-bottom: 8px;
}

.card__body p {
  color: #6f6a64;
  line-height: 1.6;
}

.card__tag {
  position: absolute;
  top: 20px;
  right: 20px;
  background: #ece7e2;
  color: #6f6a64;
  padding: 6px 12px;
  border-radius: 999px;
  font-size: 0.78rem;
  font-weight: 600;
}
</style>
