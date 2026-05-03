<script setup>
import { ref } from 'vue';


const showHeader = ref(false)
</script>

<template>
  <div class="container">
    <Transition name="fade">
      <h1 v-if="showHeader">Hello World!</h1>
      <h1 v-else="showHeader">Goodbye!</h1>
    </Transition>
    <button class="btn-show" @click="showHeader = !showHeader">Show Header</button>
  </div>

</template>

<style scoped>
.container {
  position: relative;
}

h1 {
  position: absolute;
  left: 0;
  top: 0;
}

.btn-show {
  padding: 10px 20px;
  border-radius: 10px;
  cursor: pointer;
  border: none;
  margin-top: 70px;
}

.fade-enter-from {
  opacity: 0;
}

.fade-enter-to {
  opacity: 1;
}

.fade-enter-active {
  transition: all 1s ease;
}


.fade-leave-from {
  opacity: 1;
}

.fade-leave-to {
  opacity: 0;
}

.fade-leave-active {
  transition: all 1s ease;
}
</style>
