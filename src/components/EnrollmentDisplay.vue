<script setup>
defineProps({
  enrollment: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="display-container">
    <h2>Enrollment Information</h2>

    <div class="info">
      <strong>Student Name:</strong>
      <span>{{ enrollment.name }}</span>
    </div>

    <div class="info">
      <strong>Student ID:</strong>
      <span>{{ enrollment.studentId }}</span>
    </div>

    <div class="info">
      <strong>Email:</strong>
      <span>{{ enrollment.email }}</span>
    </div>

    <div class="info">
      <strong>Course:</strong>
      <span>{{ enrollment.course }}</span>
    </div>

    <div class="info">
      <strong>Year Level:</strong>
      <span>{{ enrollment.yearLevel }}</span>
    </div>

    <div class="info">
      <strong>Enrollment Confirmation:</strong>
      <span>
        {{ enrollment.confirmation ? 'Confirmed' : 'Not Confirmed' }}
      </span>
    </div>

    <div class="info reason">
      <strong>Reason for Enrollment:</strong>
      <p>{{ enrollment.reason }}</p>
    </div>
  </div>
</template>


<style scoped>
.display-container {
  margin-top: 30px;
  padding: 25px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  background-color: #f8fafc;
}

h2 {
  margin-top: 0;
  margin-bottom: 20px;
  color: #374151;
}

.info {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  padding: 12px 0;
  border-bottom: 1px solid #e5e7eb;
}

.info strong {
  color: #374151;
}

.info span {
  color: #111827;
  text-align: right;
}

.reason {
  display: block;
}

.reason p {
  margin-bottom: 0;
  margin-top: 8px;
  color: #111827;
  line-height: 1.5;
}
</style>
