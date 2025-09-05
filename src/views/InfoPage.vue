<!-- filepath: src/views/InfoPage.vue -->
<template>
  <div class="bg">
    <div class="container">
      <h1>ข้อมูลกิจกรรม</h1>
      <ul>
        <li>กิจกรรมกีฬา</li>
        <li>กิจกรรมวิชาการ</li>
        <li>กิจกรรมจิตอาสา</li>
        <li>กิจกรรมศิลปะและดนตรี</li>
      </ul>
      <router-link to="/" class="btn">กลับหน้าหลัก</router-link>
    </div>
    <div class="shape shape1"></div>
    <div class="shape shape2"></div>
  </div>
</template>

<style scoped>
.bg {
  min-height: 100vh;
  background: linear-gradient(120deg, #f6d365 0%, #fda085 100%);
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
ul {
  text-align: left;
  margin-bottom: 24px;
  color: #222;
  font-size: 1.1em;
  padding-left: 20px;
}
li {
  margin: 10px 0;
  padding-left: 8px;
  border-left: 4px solid #1976d2;
}
.btn {
  background: #fff;
  color: #222;
  border: 2px solid #1976d2;
  padding: 12px 28px;
  border-radius: 12px;
  font-weight: 600;
  box-shadow: 0 2px 8px #1976d222;
  transition: background 0.2s, color 0.2s;
  text-decoration: none;
}
.btn:hover {
  background: #1976d2;
  color: #fff;
}
.shape {
  position: absolute;
  border-radius: 50%;
  opacity: 0.18;
  z-index: 1;
}
.shape1 {
  width: 140px;
  height: 140px;
  background: #1976d2;
  top: 60px;
  left: 8vw;
  animation: float 5s infinite alternate;
}
.shape2 {
  width: 100px;
  height: 100px;
  background: #f57c00;
  bottom: 80px;
  right: 10vw;
  animation: float 8s infinite alternate-reverse;
}
@keyframes float {
  0% { transform: translateY(0);}
  100% { transform: translateY(30px);}
}
</style>