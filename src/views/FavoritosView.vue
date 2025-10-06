<template>
  <div class="container py-4">
    <div class="d-flex justify-content-between align-items-center mb-3">
      <h2 class="h4">Favoritos</h2>
      <button class="btn btn-secondary" @click="$emit('close')">Volver</button>
    </div>
    <div class="mb-3 d-flex align-items-center">
      <label class="me-2">Ordenar:</label>
      <select v-model="order" class="form-select w-auto" @change="emitOrder">
        <option value="az">A-Z</option>
        <option value="za">Z-A</option>
      </select>
    </div>
    <div class="row g-3">
      <div v-for="pokemon in paginated" :key="pokemon.id" class="col-12 col-sm-6 col-md-4 col-lg-3">
        <div class="card h-100">
          <img :src="pokemon.image" class="card-img-top" :alt="pokemon.name" style="background: #f2f2f2; object-fit: contain; height: 150px;" />
          <div class="card-body">
            <h5 class="card-title text-capitalize">{{ pokemon.name }}</h5>
            <p class="mb-1"><strong>Tipo:</strong> <span v-for="t in pokemon.types" :key="t" class="badge bg-info text-dark me-1">{{ t }}</span></p>
            <p class="mb-1"><strong>Habilidades:</strong> <span v-for="a in pokemon.abilities" :key="a" class="badge bg-warning text-dark me-1">{{ a }}</span></p>
            <button class="btn btn-outline-danger w-100 mt-2" @click="$emit('remove-favorite', pokemon.id)">Eliminar</button>
          </div>
        </div>
      </div>
    </div>
    <nav v-if="totalPages > 1" class="mt-4">
      <ul class="pagination justify-content-center">
        <li class="page-item" :class="{ disabled: page === 1 }">
          <button class="page-link" @click="page--" :disabled="page === 1">Anterior</button>
        </li>
        <li class="page-item" v-for="n in totalPages" :key="n" :class="{ active: n === page }">
          <button class="page-link" @click="goToPage(n)">{{ n }}</button>
        </li>
        <li class="page-item" :class="{ disabled: page === totalPages }">
          <button class="page-link" @click="page++" :disabled="page === totalPages">Siguiente</button>
        </li>
      </ul>
    </nav>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
const props = defineProps({ favorites: Array })
const emit = defineEmits(['remove-favorite', 'close', 'order'])
const order = ref('az')
const page = ref(1)
const perPage = 5
const sorted = computed(() => {
  const arr = [...props.favorites]
  arr.sort((a, b) => order.value === 'az' ? a.name.localeCompare(b.name) : b.name.localeCompare(a.name))
  return arr
})
const totalPages = computed(() => Math.ceil(sorted.value.length / perPage))
const paginated = computed(() => sorted.value.slice((page.value-1)*perPage, page.value*perPage))
function goToPage(n) { if (n >= 1 && n <= totalPages.value) page.value = n }
function emitOrder() { emit('order', order.value) }
watch(() => props.favorites, () => { page.value = 1 })
</script>


<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}
</style>
