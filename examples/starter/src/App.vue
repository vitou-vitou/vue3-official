<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <main>
    <h1>Vue Example Starter</h1>
    <p>Uses the local monorepo <code>vue</code> package via <code>workspace:*</code>.</p>
    <button type="button" @click="count++">Count: {{ count }}</button>
  </main>
</template>

<style>
main {
  font-family: system-ui, sans-serif;
  max-width: 32rem;
  margin: 2rem auto;
  padding: 0 1rem;
}

button {
  font-size: 1rem;
  padding: 0.5rem 1rem;
  cursor: pointer;
}
</style>
