<script>
import avatar from '../assets/avatar.svg';

export default {
  name: 'ArticleCard',
  props: {
    article: { type: Object, required: true },
    selected: { type: Boolean, default: false },
  },
  emits: ['open-comments'],
  data() {
    return {
      avatar,
      likes: this.article.likes,
      liked: false,
    };
  },
  methods: {
    like() {
      this.likes += 1;
      this.liked = true;
    },
  },
};
</script>

<template>
  <article class="card" :class="{ selected }">
    <img class="image" :src="article.imageUrl" />
    <div class="body">
      <ul class="tags">
        <li v-for="tag in article.tags" :key="tag" class="tag">{{ tag }}</li>
      </ul>
      <h3 class="title">{{ article.title }}</h3>
      <p class="preview">{{ article.previewText }}</p>
      <div class="meta">
        <img :src="avatar" alt="" width="28" height="28" />
        <span class="author">{{ article.author }}</span>
      </div>
    </div>
    <footer class="footer">
      <button type="button" class="like" :class="{ liked }" v-on:click="like">
        <span v-if="liked">♥</span>
        <span v-else>♡</span>
        {{ likes }}
      </button>
      <button type="button" class="link" @click="$emit('open-comments', article.id)">
        Комментарии
      </button>
    </footer>
  </article>
</template>

<style scoped>
.card {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border: 1px solid var(--цвет-граница);
  border-radius: var(--радиус);
  background: var(--цвет-поверхность);
  box-shadow: var(--тень);
}

.selected {
  border-color: var(--цвет-акцент);
}

.image {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}

.body {
  display: flex;
  flex: 1;
  flex-direction: column;
  gap: 10px;
  padding: 16px 18px 0;
}

.tags {
  display: flex;
  gap: 6px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.tag {
  padding: 2px 10px;
  border-radius: 999px;
  background: var(--цвет-тег);
  color: var(--цвет-текст-второй);
  font-size: 13px;
}

.title {
  font-size: 19px;
}

.preview {
  margin: 0;
  color: var(--цвет-текст-второй);
}

.meta {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: auto;
  font-size: 14px;
}

.meta img {
  border-radius: 50%;
}

.author {
  font-weight: 600;
}

.footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 18px 16px;
}

.like {
  padding: 6px 14px;
  border: 1px solid var(--цвет-граница);
  border-radius: 999px;
  background: var(--цвет-поверхность);
  color: var(--цвет-текст-второй);
  font: inherit;
  font-size: 14px;
  cursor: pointer;
}

.like:hover,
.liked {
  border-color: var(--цвет-акцент);
  color: var(--цвет-акцент);
}

.liked {
  background: var(--цвет-акцент-фон);
}

.link {
  border: 0;
  background: none;
  color: var(--цвет-акцент);
  font: inherit;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
}
</style>
