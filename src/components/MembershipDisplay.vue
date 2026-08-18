<template>
  <div v-if="member" class="display">
    <h2>Membership Information</h2>

    <p><b>Name:</b> {{ member.name }}</p>
    <p><b>Student ID:</b> {{ member.studentId }}</p>
    <p><b>Email:</b> {{ member.email }}</p>
    <p><b>Club:</b> {{ member.club }}</p>
    <p><b>Membership Type:</b> {{ member.membershipType }}</p>
    <p><b>Confirmation:</b> {{ member.confirmation ? 'Yes' : 'No' }}</p>
    <p><b>Reason:</b> {{ member.reason }}</p>
  </div>
</template>

<script setup>
defineProps({
  member: Object
})
</script>

<style scoped>
.display {
  margin-top: 25px;
  padding: 15px;
  background: #eeeeee;
  border-radius: 8px;
}

h2 {
  margin-top: 0;
}
</style>