<template>
  <section id="tarjetas" class="cards">
    <div class="cards__heading">
      <h2>{{ title }}</h2>
      <p>{{ subtitle }}</p>
    </div>
    <div class="cards__grid">
      <CardItem
        v-for="card in cards"
        :key="card.id"
        :title="card.title"
        :text="card.text"
        :tag="card.tag"
        :icon="card.icon"
      />
    </div>
  </section>
</template>

<script>
import CardItem from './CardItem.vue'

export default {
  name: 'CardsSection',
  components: {
    CardItem
  },
  props: {
    title: {
      type: String,
      required: true
    },
    subtitle: {
      type: String,
      required: true
    },
    cards: {
      type: Array,
      required: true
    }
  }
}
</script>

<style scoped>
.cards {
  padding: 80px 8vw 40px;
}

.cards__heading {
  text-align: center;
  margin-bottom: 36px;
}

.cards__heading h2 {
  font-size: 2rem;
  margin-bottom: 12px;
}

.cards__heading p {
  color: #b2bad3;
}

.cards__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 22px;
}
</style>
