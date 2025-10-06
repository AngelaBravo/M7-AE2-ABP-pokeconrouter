

<template>
  <header>
    <!-- <img alt="Vue logo" class="logo" src="@/assets/logo.svg" width="125" height="125" />
    
    <div class="wrapper">
      <HelloWorld msg="You did it!" /> -->
      
      <nav>
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/favoritos">Favoritos</RouterLink>
      </nav>
    <!-- </div> -->
       <div>
         <Header @show-favorites="showFavorites = true" />
         <div v-if="!showFavorites" class="container py-4">
           <SearchBar @search="searchPokemon" />
           <div v-if="searchResult">
        <h4 class="mb-3">Resultado de búsqueda</h4>
        <div class="row g-3">
          <div class="col-12 col-sm-6 col-md-4 col-lg-3">
            <PokemonCard :pokemon="searchResult" @add-favorite="addFavorite" />
          </div>
        </div>
      </div>
      <div v-else>
        <h4 class="mb-3">Pokémones al azar</h4>
        <PokemonList :pokemons="pokemons" @add-favorite="addFavorite" />
      </div>
    </div>
    <FavoritesSection
    v-if="showFavorites"
    :favorites="favorites"
    @remove-favorite="removeFavorite"
    @close="showFavorites = false"
    @order="orderFavorites"
    />
  </div>
  
</header>

<RouterView />
</template>

<script setup>  
import { RouterLink, RouterView } from 'vue-router'
import { ref, onMounted } from 'vue'
import Header from './components/Header.vue'
import SearchBar from './components/SearchBar.vue'
import PokemonList from './components/PokemonList.vue'
import PokemonCard from './components/PokemonCard.vue'
// import FavoritesSection from './components/FavoritesSection.vue'

const pokemons = ref([])
const favorites = ref([])
const showFavorites = ref(false)
const searchResult = ref(null)

function getRandomIds(count, max) {
  const set = new Set()
  while (set.size < count) set.add(Math.floor(Math.random() * max) + 1)
  return Array.from(set)
}

async function fetchPokemon(id) {
  const res = await fetch(`https://pokeapi.co/api/v2/pokemon/${id}`)
  if (!res.ok) return null
  const data = await res.json()
  return {
    id: data.id,
    name: data.name,
    image: data.sprites.front_default,
    types: data.types.map(t => t.type.name),
    abilities: data.abilities.map(a => a.ability.name)
  }
}

async function loadRandomPokemons() {
  pokemons.value = []
  const ids = getRandomIds(20, 1025)
  const results = await Promise.all(ids.map(fetchPokemon))
  pokemons.value = results.filter(Boolean)
}

async function searchPokemon(name) {
  searchResult.value = null
  try {
    const res = await fetch(`https://pokeapi.co/api/v2/pokemon/${name}`)
    if (!res.ok) {
      searchResult.value = null
      return
    }
    const data = await res.json()
    searchResult.value = {
      id: data.id,
      name: data.name,
      image: data.sprites.front_default,
      types: data.types.map(t => t.type.name),
      abilities: data.abilities.map(a => a.ability.name)
    }
  } catch {
    searchResult.value = null
  }
}

function addFavorite(pokemon) {
  if (!favorites.value.some(f => f.id === pokemon.id)) {
    favorites.value.push(pokemon)
  }
}

function removeFavorite(id) {
  favorites.value = favorites.value.filter(f => f.id !== id)
}

function orderFavorites(order) {
  favorites.value.sort((a, b) =>
    order === 'az' ? a.name.localeCompare(b.name) : b.name.localeCompare(a.name)
  )
}

onMounted(loadRandomPokemons)
</script>



<style scoped>
/* @import 'https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css'; */

header {
  line-height: 1.5;
  max-height: 100vh;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

nav {
  width: 100%;
  font-size: 12px;
  text-align: center;
  margin-top: 2rem;
}

nav a.router-link-exact-active {
  color: var(--color-text);
}

nav a.router-link-exact-active:hover {
  background-color: transparent;
}

nav a {
  display: inline-block;
  padding: 0 1rem;
  border-left: 1px solid var(--color-border);
}

nav a:first-of-type {
  border: 0;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }

  nav {
    text-align: left;
    margin-left: -1rem;
    font-size: 1rem;

    padding: 1rem 0;
    margin-top: 1rem;
  }
}
</style>
