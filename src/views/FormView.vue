<template>
  <div class="container mt-4">
    <h2>Form Input</h2>
    <form @submit.prevent="handleSubmit">
      <div class="mb-3">
        <label class="form-label">Name</label>
        <input v-model="name" class="form-control" required />
      </div>
      <div v-if="error" class="alert alert-danger">{{ error }}</div>
      <button class="btn btn-primary" type="submit">Submit</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const name = ref('');
const error = ref('');

function handleSubmit() {
  if (!name.value.trim()) {
    error.value = "Name is required";
    return;
  }

  error.value = '';
  alert(`Submitted: ${name.value}`);
}
</script>
