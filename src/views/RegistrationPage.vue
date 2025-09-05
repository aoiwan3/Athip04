<!-- filepath: src/views/RegistrationPage.vue -->
<template>
  <div class="bg">
    <div class="container">
      <h1>สมัครสมาชิก</h1>
      <form @submit.prevent="submitForm">
        <input type="text" v-model="name" placeholder="ชื่อ-นามสกุล" required />
        <input type="email" v-model="email" placeholder="อีเมล" required />
        <input type="text" v-model="activity" placeholder="กิจกรรมที่สนใจ" required />
        <button type="submit" class="btn">สมัครสมาชิก</button>
      </form>
      <p v-if="submitted" class="success">สมัครสมาชิกสำเร็จ!</p>
      <router-link to="/" class="btn">กลับหน้าหลัก</router-link>
    </div>
    <div class="shape shape1"></div>
    <div class="shape shape2"></div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
const name = ref('');
const email = ref('');
const activity = ref('');
const submitted = ref(false);

function submitForm() {
  submitted.value = true;
}
</script>

<style scoped>
.bg {
  min-height: 100vh;
  background: linear-gradient(120deg, #d4fc79 0%, #96e6a1 100%);
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}
.container {
  max-width: 500px;
  margin: 60px auto;
  padding: 40px 32px;
  background: rgba(255,255,255,0.85);
  border-radius: 24px;
  box-shadow: 0 4px 24px #0002;
  text-align: center;
  position: relative;
  z-index: 2;
}
h1 {
  color: #222;
  margin-bottom: 18px;
  font-weight: 700;
  font-size: 2em;
}
form {
  display: flex;
  flex-direction: column;
  gap: 14px;
  margin-bottom: 16px;
}
input {
  padding: 12px;
  border-radius: 10px;
  border: 1px solid #ccc;
  font-size: 1em;
  color: #222;
  background: #f9f9f9;
}
.btn {
  background: #fff;
  color: #222;
  border: 2px solid #8e24aa;
  padding: 12px 28px;
  border-radius: 12px;
  font-weight: 600;
  box-shadow: 0 2px 8px #8e24aa22;
  transition: background 0.2s, color 0.2s;
  text-decoration: none;
  border: none;
  cursor: pointer;
}
.btn:hover {
  background: #8e24aa;
  color: #fff;
}
.success {
  color: #388e3c;
  margin-bottom: 12px;
  font-weight: 600;
}
.shape {
  position: absolute;
  border-radius: 50%;
  opacity: 0.18;
  z-index: 1;
}
.shape1 {
  width: 120px;
  height: 120px;
  background: #8e24aa;
  top: 80px;
  left: 10vw;
  animation: float 6s infinite alternate;
}
.shape2 {
  width: 80px;
  height: 80px;
  background: #388e3c;
  bottom: 60px;
  right: 8vw;
  animation: float 7s infinite alternate-reverse;
}
@keyframes float {
  0% { transform: translateY(0);}
  100% { transform: translateY(30px);}
}
</style>