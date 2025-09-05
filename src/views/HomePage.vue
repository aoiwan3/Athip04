<!-- filepath: src/views/HomePage.vue -->
<template>
  <div class="bg">
    <div class="container">
      <h1>ยินดีต้อนรับสู่กิจกรรมนักเรียน</h1>
      <p>เลือกดูข้อมูลกิจกรรมที่คุณสนใจได้เลย!</p>
      
      <div class="btn-group">
        <router-link to="/info" class="btn">ดูข้อมูลกิจกรรม</router-link>
        <router-link to="/contact" class="btn">ติดต่อเรา</router-link>
        <router-link to="/register" class="btn">สมัครสมาชิก</router-link>
        
      </div>
      <VisitorCounter />
    </div>
    
    <div class="shape shape1"></div>
    <div class="shape shape2"></div>
    
  </div>
</template>
<script setup>
import VisitorCounter from './VisitorCounter.vue'
</script>
<style scoped>
.bg {
  min-height: 100vh;
  background: linear-gradient(135deg, #e0eafc 0%, #cfdef3 100%);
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
  font-size: 2.2em;
  letter-spacing: 1px;
}
p {
  color: #222;
  margin-bottom: 24px;
  font-size: 1.1em;
}
.btn-group {
  display: flex;
  justify-content: center;
  gap: 16px;
  flex-wrap: wrap;
}
.btn {
  background: #fff;
  color: #222;
  border: 2px solid #4caf50;
  padding: 12px 28px;
  border-radius: 12px;
  font-weight: 600;
  box-shadow: 0 2px 8px #4caf5022;
  transition: background 0.2s, color 0.2s;
  text-decoration: none;
}
.btn:hover {
  background: #4caf50;
  color: #fff;
}
.shape {
  position: absolute;
  border-radius: 50%;
  opacity: 0.25;
  z-index: 1;
}
.shape1 {
  width: 180px;
  height: 180px;
  background: #4caf50;
  top: 40px;
  left: 10vw;
  animation: float 6s infinite alternate;
}
.shape2 {
  width: 120px;
  height: 120px;
  background: #1976d2;
  bottom: 60px;
  right: 12vw;
  animation: float 7s infinite alternate-reverse;
}
@keyframes float {
  0% { transform: translateY(0);}
  100% { transform: translateY(30px);}
}
</style>