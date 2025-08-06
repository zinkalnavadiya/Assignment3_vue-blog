<template>
  <teleport to="body">
    <div class="overlay" @click.self="close">
      <div class="modal">
        <h3>Post Info</h3>
        <p><strong>Author:</strong> {{ post.author }}</p>
        <p><strong>Date:</strong> {{ post.date }}</p>
        <button @click="close">Close</button>
      </div>
    </div>
  </teleport>
</template>

<script setup>
const props = defineProps({
  post: Object
})
const emit = defineEmits(['close'])

function close() {
  emit('close')
}
</script>

<style scoped>
.overlay {
  position: fixed;
  top: 0; left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0,0,0,0.6);
  display: flex;
  align-items: center;
  justify-content: center;
}
.modal {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  width: 300px;
}
button {
  margin-top: 1rem;
}
</style>
