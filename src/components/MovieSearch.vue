<script setup>
import { ref } from 'vue'

const query = ref('')
const movies = ref([])
const isLoading = ref(false)
const error = ref('')
const API_KEY = '[YOUR_API_KEY]'
async function searchMovies() {
  isLoading.value = true
  error.value = ''
  movies.value = []

  if (!query.value.trim()) {
    error.value = 'Please enter a movie title to search.'
    isLoading.value = false
    return
  }

  try {
    const response = await fetch(`https://www.omdbapi.com/?s=${encodeURIComponent(query.value)}&apikey=${API_KEY}`)

    if (!response.ok) {
      throw new Error('Network response was not ok.')
    }

    const data = await response.json()

    if (data.Response === "True") {
      movies.value = data.Search
    } else {
      error.value = data.Error || 'No movies found. Please try a different title.'
    }
  } catch (err) {
    error.value = err.message
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <div class="row justify-content-center">
    <div class="col-md-8">
      <form @submit.prevent="searchMovies" class="mb-5">
        <div class="input-group input-group-lg">
          <input
            type="text"
            class="form-control"
            v-model="query"
            placeholder="Search for movies by title..."
          />
          <button class="btn btn-primary" type="submit">Search</button>
        </div>
        <div class="text-danger mt-2" v-if="error">{{ error }}</div>
      </form>

      <div v-if="isLoading" class="text-center">
        <div class="spinner-border text-primary" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
        <p class="mt-2">Fetching movie data...</p>
      </div>

      <div v-if="movies.length > 0" class="row row-cols-1 row-cols-sm-2 row-cols-md-3 g-4">
        <div v-for="movie in movies" :key="movie.imdbID" class="col">
          <div class="card h-100 shadow-sm">
            <img :src="movie.Poster === 'N/A' ? 'https://via.placeholder.com/300x450?text=No+Image' : movie.Poster" class="card-img-top" :alt="movie.Title">
            <div class="card-body">
              <h5 class="card-title">{{ movie.Title }}</h5>
              <p class="card-text"><small class="text-body-secondary">{{ movie.Year }}</small></p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
