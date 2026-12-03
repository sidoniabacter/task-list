<script setup>
import { onMounted, onUnmounted } from "vue";
let timerId = null;
onMounted(() => {
  timerId = setInterval(() => console.log("tic"), 1000);
});
onUnmounted(() => clearInterval(timerId));
</script>

<template>
  <div class="text-center">
    <h1 class="text-xl font-bold">Ceas</h1>
  </div>
</template>

<style></style>
