<template>
  <div class="app">
    <h1>College Club Membership</h1>

    <MembershipForm @membership-submitted="receiveData" />

    <MembershipDisplay :member="member" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import MembershipForm from './components/MembershipForm.vue'
import MembershipDisplay from './components/MembershipDisplay.vue'

const member = ref(null)

function receiveData(data) {
  member.value = data
}
</script>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f2f2f2;
}

.app {
  width: 600px;
  margin: 30px auto;
  background: white;
  padding: 25px;
  border-radius: 10px;
}

h1 {
  text-align: center;
}
</style>