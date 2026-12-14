<script>
import ArticleList from './components/ArticleList.vue';
import CommentSection from './components/CommentSection.vue';
import logo from './assets/logo.svg';
import { articles } from './data/articles.js';
import { previewUrl } from './data/previews.js';

export default {
  name: 'App',
  components: { ArticleList, CommentSection },
  data() {
    return {
      logo,
      articles: articles.slice(0, 6).map((article) => ({
        ...article,
        imageUrl: previewUrl(article.image),
      })),
      selectedId: 1,
      comments: {
        1: [
          { id: 1, author: 'Олег', text: 'Пересмотрел после рецензии. Сцена с дрезиной всё так же лучшая.' },
          { id: 2, author: 'Катя', text: 'Согласна про большой экран, дома фильм теряет половину.' },
        ],
      },
    };
  },
  computed: {
    selectedArticle() {
      return this.articles.find((article) => article.id === this.selectedId);
    },
    selectedComments() {
      return this.comments[this.selectedId] || [];
    },
  },
  methods: {
    openComments(id) {
      this.selectedId = id;
    },
    addComment(text) {
      const list = this.comments[this.selectedId] || [];
      this.comments[this.selectedId] = [...list, { id: Date.now(), author: 'Вы', text }];
    },
  },
};
</script>

<template>
  <header class="header">
    <div class="inner">
      <img :src="logo" alt="Кадр" height="32" />
      <span class="tagline">блог о кино</span>
    </div>
  </header>

  <main class="main">
    <ArticleList
      :articles="articles"
      :selected-id="selectedId"
      @open-comments="openComments"
    />
    <CommentSection
      v-if="selectedArticle"
      :title="selectedArticle.title"
      :comments="selectedComments"
      @add-comment="addComment"
    />
  </main>
</template>

<style scoped>
.header {
  border-bottom: 1px solid var(--цвет-граница);
  background: var(--цвет-поверхность);
}

.inner {
  display: flex;
  align-items: center;
  gap: 16px;
  max-width: 1120px;
  margin: 0 auto;
  padding: 14px 24px;
}

.tagline {
  color: var(--цвет-текст-второй);
}

.main {
  display: grid;
  grid-template-columns: 1fr 340px;
  gap: 32px;
  align-items: start;
  max-width: 1120px;
  margin: 0 auto;
  padding: 32px 24px 64px;
}
</style>
