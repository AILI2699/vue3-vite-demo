<template>
  <div class="box">
    <h1>{{ msg }}</h1>
    <button @click="changeText">点我换文字</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const msg = ref('hello 这里是艾笠 Vue')
const changeText = () => {
  msg.value = '这是我第一个作业（虽然全是豆包帮我做的吧）！'
}
</script>

<style scoped>
.box {
  margin-top: 50px;
  text-align: center;
}
h1 {
  color: #42b983;
}
button {
  padding: 8px 16px;
  font-size: 16px;
}
</style>
