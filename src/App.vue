<script setup>
import { RouterView, RouterLink } from 'vue-router';

</script>

<template>
  <header class="container">
    <nav class="nav">
      <RouterLink class="btn-link" to="/">Home</RouterLink>
      <RouterLink class="btn-link" to="/about">About</RouterLink>
    </nav>
  </header>
  <main>
    <Transition name="router">
      <RouterView />
    </Transition>
  </main>

</template>

<style scoped>
.container {
  max-width: 300px;
  margin: 20px auto;
}

.nav {
  display: flex;
  gap: 10px;

}

.btn-link {
  padding: 10px 20px;
  border-radius: 10px;
  background-color: #6e6e6e;
  color: #fff;
  text-decoration: none;
  font-size: 18px;
}

.btn-link:hover {
  background-color: gray;
}

.router-enter-from {
  opacity: 0;
  transform: translateX(-30px);
}

.router-enter-to {
  opacity: 1;
  transform: translateX(0);
}

.router-enter-active {
  transition: all 1s ease;
}
</style>
