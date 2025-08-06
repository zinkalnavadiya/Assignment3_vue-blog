<template>
  <div>
    <h1>Blog Posts</h1>

    <!-- Search Input -->
    <input
      type="text"
      v-model="search"
      placeholder="Search by title or category"
    />

    <!-- Add Post Form -->
    <BlogForm @add-post="addPost" />

    <!-- Display Posts -->
    <div v-if="filteredPosts.length === 0">No matching posts found.</div>

    <div v-for="post in filteredPosts" :key="post.id" class="post">
      <h3>{{ post.title }}</h3>
      <p><strong>Category:</strong> {{ post.category }}</p>
      <p>{{ post.content }}</p>
      <button @click="openModal(post)">Show Info</button>
    </div>

    <!-- Modal -->
    <PostModal
      v-if="selectedPost"
      :post="selectedPost"
      @close="selectedPost = null"
    />
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import BlogForm from '../components/BlogForm.vue'
import PostModal from '../components/PostModal.vue'

const posts = ref([])
const search = ref('')
const selectedPost = ref(null)

// Load posts from JSON
onMounted(async () => {
  const res = await fetch('/posts.json')
  posts.value = await res.json()
})

// Add new post
function addPost(newPost) {
  posts.value.push(newPost)
}

// Show modal
function openModal(post) {
  selectedPost.value = post
}

// Filter posts by search term
const filteredPosts = computed(() =>
  posts.value.filter(post =>
    post.title.toLowerCase().includes(search.value.toLowerCase()) ||
    post.category.toLowerCase().includes(search.value.toLowerCase())
  )
)
</script>

<style scoped>
.post {
  background: #fff;
  border-radius: 10px;
  padding: 1.5rem;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  margin-bottom: 1.5rem;
  transition: transform 0.2s;
}
.post:hover {
  transform: translateY(-5px);
}
button {
  background: #4a90e2;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  cursor: pointer;
}
button:hover {
  background: #3c7dc0;
}
input {
  padding: 0.5rem;
  width: 100%;
  margin-bottom: 1rem;
  border-radius: 6px;
  border: 1px solid #ccc;
}

</style>
