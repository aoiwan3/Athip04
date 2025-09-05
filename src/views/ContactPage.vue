<!-- filepath: src/views/ContactPage.vue -->
<template>
  <div class="bg">
    <div class="container">
      <h1>ติดต่อเรา</h1>
      <p>อีเมล: athipaoiwan0@gmail.com</p>
      <p>โทรศัพท์: 089-476-5349</p>
      <router-link to="/" class="btn">กลับหน้าหลัก</router-link>
    </div>
    <div class="shape shape1"></div>
    <div class="shape shape2"></div>
  </div>
</template>

<style scoped>
.bg {
  min-height: 100vh;
  background: linear-gradient(120deg, #fbc2eb 0%, #a6c1ee 100%);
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
p {
  color: #222;
  font-size: 1.1em;
  margin-bottom: 10px;
}
.btn {
  background: #fff;
  color: #222;
  border: 2px solid #ff9800;
  padding: 12px 28px;
  border-radius: 12px;
  font-weight: 600;
  box-shadow: 0 2px 8px #ff980022;
  transition: background 0.2s, color 0.2s;
  text-decoration: none;
}
.btn:hover {
  background: #ff9800;
  color: #fff;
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
  background: #ff9800;
  top: 80px;
  left: 12vw;
  animation: float 6s infinite alternate;
}
.shape2 {
  width: 80px;
  height: 80px;
  background: #1976d2;
  bottom: 60px;
  right: 8vw;
  animation: float 7s infinite alternate-reverse;
}
@keyframes float {
  0% { transform: translateY(0);}
  100% { transform: translateY(30px);}
}
</style>