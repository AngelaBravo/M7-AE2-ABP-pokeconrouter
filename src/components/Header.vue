<template>
  <header class="bg-primary text-white p-3 d-flex justify-content-between align-items-center">
    <h1 class="h3">Pokédex</h1>
    <button class="btn btn-light" @click="$emit('show-favorites')">Favoritos</button>
  </header>
</template>

<script setup>
// No logic needed, emits event to parent
</script>
