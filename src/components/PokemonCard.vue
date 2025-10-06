<template>
  <div class="card h-100">
    <img :src="pokemon.image" class="card-img-top" :alt="pokemon.name" style="background: #f2f2f2; object-fit: contain; height: 150px;" />
    <div class="card-body">
      <h5 class="card-title text-capitalize">{{ pokemon.name }}</h5>
      <p class="mb-1"><strong>Tipo:</strong> <span v-for="t in pokemon.types" :key="t" class="badge bg-info text-dark me-1">{{ t }}</span></p>
      <p class="mb-1"><strong>Habilidades:</strong> <span v-for="a in pokemon.abilities" :key="a" class="badge bg-warning text-dark me-1">{{ a }}</span></p>
      <button class="btn btn-outline-danger w-100 mt-2" @click="$emit('add-favorite', pokemon)">Agregar a Favoritos</button>
    </div>
  </div>
</template>

<script setup>
defineProps({ pokemon: Object })
</script>
