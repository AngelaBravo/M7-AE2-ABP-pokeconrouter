<template>
  <div class="row g-3">
    <div v-for="pokemon in pokemons" :key="pokemon.id" class="col-12 col-sm-6 col-md-4 col-lg-3">
      <PokemonCard :pokemon="pokemon" @add-favorite="$emit('add-favorite', $event)" />
    </div>
  </div>
</template>

<script setup>
import PokemonCard from './PokemonCard.vue'
defineProps({ pokemons: Array })
</script>
