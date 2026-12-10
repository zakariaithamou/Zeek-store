<template>
  <div class="card text-center flex flex-col justify-between">
    <img
      :src="product.image"
      :alt="product.title"
      class="max-h-[120px] max-w-[70%] mx-auto my-4 object-contain"
    />
    <p class="font-bold text-gray-500 m-4 truncate">{{ product.title }}</p>
    <NuxtLink :to="`/products/${product.id}`">
      <p class="btn my-4 w-full">View details</p>
    </NuxtLink>
  </div>
</template>

<script setup>
const { product } = defineProps(["product"]);
</script>
