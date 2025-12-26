  <script setup>
import { ref } from 'vue'

defineProps({
  msg: String,
})


</script>

<template>
  <h1>{{ msg }}</h1>
  <h3>Лабораторна робота №3</h3>
  <h2>Інформація про студента</h2>
    <ul>
      <li><strong>ПІБ:</strong>Віктор Дичук</li>
      <li><strong>Спеціальність:</strong>Кібербезпека</li>
      <li><strong>Курс:</strong>(4)</li>
      <li><strong>Група:</strong>(1БС-22б)</li>
    </ul>
</template>

<style scoped>
.read-the-docs {
  color: #888;
}
</style>
