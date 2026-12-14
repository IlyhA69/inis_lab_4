<script>
import ArticleCard from './ArticleCard.vue';

export default {
  name: 'ArticleList',
  components: { ArticleCard },
  props: {
    articles: { type: Array, required: true },
    selectedId: { type: Number, default: null },
  },
  emits: ['open-comments'],
};
</script>

<template>
  <section>
    <h1 class="heading">Свежие рецензии</h1>
    <div class="grid">
      <ArticleCard
        v-for="article in articles"
        :key="article.id"
        :article="article"
        :selected="article.id === selectedId"
        @open-comments="$emit('open-comments', $event)"
      />
    </div>
  </section>
</template>

<style scoped>
.heading {
  margin-bottom: 20px;
  font-size: 32px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}
</style>
