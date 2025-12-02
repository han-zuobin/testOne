<script setup lang="ts">
import { defineAsyncComponent } from 'vue'
const G6View = defineAsyncComponent(() => import('./G6View.vue'))
</script>

<template>
  <div class="about">
    <h1>This is an about page</h1>
    <div>
      <G6View />
    </div>
  </div>
</template>

<style lang="scss">
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
    h1 {
      width: 50%;
    }
  }
}
</style>
