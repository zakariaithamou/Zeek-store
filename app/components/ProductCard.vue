<template>
  <div
    class="card text-center flex flex-col justify-between p-5 hover:shadow-lg transition border border-gray-100"
  >
    <div>
      <div class="h-40 flex items-center justify-center my-3">
        <img
          :src="product.image"
          :alt="product.title"
          class="max-h-full max-w-[75%] object-contain hover:scale-105 transition duration-300"
        />
      </div>

      <span
        class="inline-block text-[11px] font-semibold uppercase tracking-wider text-gray-400 mb-1"
      >
        {{ product.category }}
      </span>

      <p
        class="font-bold text-gray-800 line-clamp-1 px-2"
        :title="product.title"
      >
        {{ product.title }}
      </p>

      <div class="flex items-center justify-center gap-3 mt-3">
        <p class="text-xl font-extrabold text-[#12b488]">
          ${{ product.price.toFixed(2) }}
        </p>
      </div>
    </div>

    <NuxtLink :to="`/products/${product.id}`" class="mt-5 block">
      <p class="btn w-full py-2.5 font-semibold hover:bg-[#0e9670] transition">
        View details
      </p>
    </NuxtLink>
  </div>
</template>

<script setup>
import { Star } from "lucide-vue-next";

const { product } = defineProps(["product"]);
</script>
