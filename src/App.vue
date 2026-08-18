<script setup>
import { ref } from 'vue'
import EnrollmentForm from './components/EnrollmentForm.vue'
import EnrollmentDisplay from './components/EnrollmentDisplay.vue'

// Reactive state
const submittedEnrollment = ref(null)

// Receive data from EnrollmentForm
const handleEnrollment = (data) => {
  submittedEnrollment.value = data
}
</script>

<style scoped>
.app {
  max-width: 800px;
  margin: 40px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #2c3e50;
}
</style>

<template>
  <div class="app">
    <h1>College Course Enrollment</h1>

    <EnrollmentForm @enrollment-submitted="handleEnrollment" />

    <EnrollmentDisplay
      v-if="submittedEnrollment"
      :enrollment="submittedEnrollment"
    />
  </div>
</template>

