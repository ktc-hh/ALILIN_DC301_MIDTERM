<template>
  <div class="form-container">
    <h2>Enrollment Form</h2>

    <form @submit.prevent="submitForm">

      <div class="form-group">
        <label for="studentName">Student Name</label>
        <input
          id="studentName"
          type="text"
          v-model="studentName"
          required
        />
      </div>

      <div class="form-group">
        <label for="studentId">Student ID</label>
        <input
          id="studentId"
          type="text"
          v-model="studentId"
          required
        />
      </div>

      <div class="form-group">
        <label for="email">Email</label>
        <input
          id="email"
          type="email"
          v-model="email"
          required
        />
      </div>

      <div class="form-group">
        <label for="course">Course</label>
        <select
          id="course"
          v-model="course"
          required
        >
          <option value="" disabled>Select a course</option>
          <option value="BSIT">BSIT</option>
          <option value="BSCS">BSCS</option>
          <option value="BSIS">BSIS</option>
        </select>
      </div>

      <div class="form-group">
        <label>Year Level</label>

        <div class="radio-group">
          <label>
            <input
              type="radio"
              value="1st Year"
              v-model="yearLevel"
              required
            />
            1st Year
          </label>

          <label>
            <input
              type="radio"
              value="2nd Year"
              v-model="yearLevel"
            />
            2nd Year
          </label>

          <label>
            <input
              type="radio"
              value="3rd Year"
              v-model="yearLevel"
            />
            3rd Year
          </label>

          <label>
            <input
              type="radio"
              value="4th Year"
              v-model="yearLevel"
            />
            4th Year
          </label>
        </div>
      </div>

      <!-- Confirmation -->
      <div class="form-group confirmation">
        <label>
          <input
            type="checkbox"
            v-model="confirmation"
            required
          />
          I confirm that I want to enroll in this course.
        </label>
      </div>

    //Reason 
      <div class="form-group">
        <label for="reason">Reason for Enrollment</label>
        <textarea
          id="reason"
          v-model="reason"
          rows="5"
          required
        ></textarea>
      </div>

      <button type="submit">
        Submit Enrollment
      </button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const studentName = ref('')
const studentId = ref('')
const email = ref('')
const course = ref('')
const yearLevel = ref('')
const confirmation = ref(false)
const reason = ref('')

const emit = defineEmits(['enrollment-submitted'])

const submitForm = () => {
  const enrollmentData = {
    name: studentName.value,
    studentId: studentId.value,
    email: email.value,
    course: course.value,
    yearLevel: yearLevel.value,
    confirmation: confirmation.value,
    reason: reason.value
  }

  emit('enrollment-submitted', enrollmentData)
}
</script>

<style scoped>
.form-container {
  padding: 25px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: #fafafa;
}

h2 {
  margin-top: 0;
  color: #374151;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 7px;
  font-weight: bold;
  color: #374151;
}

input[type="text"],
input[type="email"],
select,
textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #bbb;
  border-radius: 5px;
  font-size: 15px;
}

textarea {
  resize: vertical;
}

.radio-group {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.radio-group label {
  font-weight: normal;
  margin-bottom: 0;
}

.radio-group input {
  margin-right: 5px;
}

.confirmation label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: normal;
}

.confirmation input {
  width: 16px;
  height: 16px;
}

button {
  width: 100%;
  padding: 12px;
  border: none;
  border-radius: 5px;
  background-color: #2563eb;
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background-color: #1d4ed8;
}
</style>
