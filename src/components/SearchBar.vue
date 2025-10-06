<template>
  <div class="mb-4">
    <form @submit.prevent="onSearch" class="input-group">
      <input v-model="search" type="text" class="form-control" placeholder="Buscar Pokémon por nombre..." />
      <button class="btn btn-primary" type="submit">Buscar</button>
    </form>
  </div>
</template>

<script setup>
import { ref, defineEmits } from 'vue'
const emit = defineEmits(['search'])
const search = ref('')
function onSearch() {
  if (search.value.trim()) emit('search', search.value.trim().toLowerCase())
}
</script>
