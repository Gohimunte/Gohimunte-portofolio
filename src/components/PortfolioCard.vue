<template>
  <div class="card">
    <img :src="item.image" alt="" />
    <h3>{{ item.title }}</h3>
    <p>{{ item.description }}</p>
  </div>
</template>

<script setup>
defineProps(['item'])
</script>

<style>
.card {
  border: 1px solid #eee;
  padding: 10px;
  border-radius: 10px;
}
img {
  width: 100%;
}
</style>