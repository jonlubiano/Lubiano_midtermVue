<template>
  <form @submit.prevent="submitForm">
    <div class="mb-3">
      <label for="name" class="form-label">Name</label>
      <input type="text" class="form-control" id="name" v-model="form.name" required>
    </div>
    <div class="mb-3">
      <label for="email" class="form-label">Email address</label>
      <input type="email" class="form-control" id="email" v-model="form.email" required>
    </div>
    <div class="mb-3">
      <label for="message" class="form-label">Message</label>
      <textarea class="form-control" id="message" v-model="form.message" rows="3" required></textarea>
    </div>

    <div v-if="successMessage" class="alert alert-success mt-3" role="alert">
      {{ successMessage }}
    </div>

    <button type="submit" class="btn btn-primary">Submit</button>
  </form>
</template>

<script setup>
import { reactive, ref } from 'vue';

const form = reactive({
  name: '',
  email: '',
  message: '',
});

const successMessage = ref(null);

const submitForm = () => {
  if (form.name && form.email && form.message) {
    console.log('Form submitted:', form);

    successMessage.value = 'Thank you for your message! We will get back to you shortly.';

    form.name = '';
    form.email = '';
    form.message = '';
  } else {
    alert('Please fill out all fields.');
  }
};
</script>
