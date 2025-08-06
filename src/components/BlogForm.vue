<template>
  <form @submit.prevent="submitPost">
    <h2>Add New Post</h2>

    <label>Title:</label>
    <input v-model="newPost.title" required />

    <label>Category:</label>
    <input v-model="newPost.category" required />

    <label>Content:</label>
    <textarea v-model="newPost.content" required></textarea>

    <button type="submit">Add Post</button>
  </form>
</template>

<script setup>
import { reactive } from 'vue'

const emit = defineEmits(['add-post'])

const newPost = reactive({
  title: '',
  category: '',
  content: ''
})

function submitPost() {
  const post = {
    ...newPost,
    id: Date.now(),
    author: 'Anonymous',
    date: new Date().toISOString().split('T')[0]
  }
  emit('add-post', post)

  // Clear form
  newPost.title = ''
  newPost.category = ''
  newPost.content = ''
}
</script>

<style scoped>
form {
  border: 1px solid #aaa;
  padding: 1rem;
  margin-bottom: 2rem;
}
input, textarea {
  display: block;
  margin-bottom: 0.5rem;
  width: 100%;
  padding: 0.5rem;
}
button {
  padding: 0.5rem 1rem;
}
</style>
