<template>
  <form @submit.prevent="submitForm">
    <label>Student Name</label>
    <input type="text" v-model="studentName" required>

    <label>Student ID</label>
    <input type="text" v-model="studentId" required>

    <label>Email</label>
    <input type="email" v-model="email" required>

    <label>Club</label>
    <select v-model="club" required>
      <option value="">Select Club</option>
      <option>Programming Club</option>
      <option>Multimedia Club</option>
      <option>Robotics Club</option>
      <option>Cybersecurity Club</option>
      <option>Web Development Club</option>
    </select>

    <label>Membership Type</label>

    <div>
      <input type="radio" value="Regular Member" v-model="membershipType">
      Regular Member

      <input type="radio" value="Officer" v-model="membershipType">
      Officer

      <input type="radio" value="Volunteer" v-model="membershipType">
      Volunteer
    </div>

    <div class="check">
      <input type="checkbox" v-model="confirmation">
      I confirm that I want to join this club.
    </div>

    <label>Reason for Joining</label>
    <textarea v-model="reason" required></textarea>

    <button type="submit">Submit</button>
  </form>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['membership-submitted'])

const studentName = ref('')
const studentId = ref('')
const email = ref('')
const club = ref('')
const membershipType = ref('')
const confirmation = ref(false)
const reason = ref('')

function submitForm() {
  const data = {
    name: studentName.value,
    studentId: studentId.value,
    email: email.value,
    club: club.value,
    membershipType: membershipType.value,
    confirmation: confirmation.value,
    reason: reason.value
  }

  emit('membership-submitted', data)
}
</script>

<style scoped>
form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

input,
select,
textarea {
  padding: 8px;
  margin-bottom: 8px;
}

textarea {
  height: 80px;
}

button {
  padding: 10px;
  background: #333;
  color: white;
  border: none;
  cursor: pointer;
}

button:hover {
  background: #555;
}

.check {
  margin: 10px 0;
}
</style>