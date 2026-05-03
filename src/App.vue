<script setup>
import { ref } from 'vue';


const showHeader = ref(false)
</script>

<template>
  <Transition name="fade">
    <h1 v-if="showHeader">You did it!</h1>
  </Transition>
  <p>
    Visit <button @click="showHeader = !showHeader">vuejs.org</button> to read the
    documentation
  </p>
</template>

<style scoped>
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
