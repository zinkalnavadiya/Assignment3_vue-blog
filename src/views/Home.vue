<template>
  <div class="home">
    <img src="https://cdn-icons-png.flaticon.com/512/5968/5968672.png" width="80" />
    <h1>Welcome to VueBlog 🚀</h1>
    <p>Explore coding thoughts, food fun, and lifestyle content curated by creative minds.</p>
    <RouterLink to="/posts">
      <button>Start Reading</button>
    </RouterLink>
  </div>
</template>

<style scoped>
.home {
  text-align: center;
}
button {
  margin-top: 1rem;
  background: #4a90e2;
  color: white;
  padding: 0.7rem 1.2rem;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}
</style>
