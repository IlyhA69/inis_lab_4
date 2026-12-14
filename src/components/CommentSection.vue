<script>
export default {
  name: 'CommentSection',
  props: {
    title: { type: String, required: true },
    comments: { type: Array, required: true },
  },
  emits: ['add-comment'],
  data() {
    return {
      newComment: '',
    };
  },
  methods: {
    submit() {
      const text = this.newComment.trim();
      if (!text) return;
      this.$emit('add-comment', text);
      this.newComment = '';
    },
  },
};
</script>

<template>
  <aside class="section">
    <h2 class="heading">Комментарии</h2>
    <p class="about">{{ title }}</p>

    <ul v-if="comments.length" class="list">
      <li v-for="comment in comments" :key="comment.id" class="comment">
        <strong>{{ comment.author }}</strong>
        <p>{{ comment.text }}</p>
      </li>
    </ul>
    <p v-else class="empty">Пока никто не написал. Будьте первым.</p>

    <form class="form" @submit.prevent="submit">
      <textarea v-model="newComment" rows="3" placeholder="Ваш комментарий"></textarea>
      <button type="submit" :disabled="!newComment.trim()">Отправить</button>
    </form>
  </aside>
</template>

<style scoped>
.section {
  position: sticky;
  top: 24px;
  padding: 20px;
  border: 1px solid var(--цвет-граница);
  border-radius: var(--радиус);
  background: var(--цвет-поверхность);
}

.heading {
  font-size: 22px;
}

.about {
  margin: 4px 0 16px;
  color: var(--цвет-текст-второй);
  font-size: 14px;
}

.list {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin: 0 0 16px;
  padding: 0;
  list-style: none;
}

.comment p {
  margin: 2px 0 0;
}

.empty {
  color: var(--цвет-текст-второй);
}

.form {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

textarea {
  padding: 10px 12px;
  border: 1px solid var(--цвет-граница);
  border-radius: var(--радиус);
  font: inherit;
  resize: vertical;
}

button {
  align-self: flex-end;
  padding: 9px 18px;
  border: 0;
  border-radius: 999px;
  background: var(--цвет-акцент);
  color: #fff;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
}

button:disabled {
  opacity: 0.5;
  cursor: default;
}
</style>
