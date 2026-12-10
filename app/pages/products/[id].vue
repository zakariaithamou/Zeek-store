<template>
  <div class="space-y-6 py-4">
    <div class="flex flex-wrap items-center justify-between gap-4">
      <NuxtLink
        to="/products"
        class="inline-flex items-center gap-2 text-sm font-bold text-gray-600 hover:text-[#12b488] transition"
      >
        <ArrowLeft class="w-4 h-4" />
        <span>Back to Catalog</span>
      </NuxtLink>

      <nav v-if="product" class="flex items-center gap-2 text-xs text-gray-400">
        <NuxtLink to="/" class="hover:text-gray-700">Home</NuxtLink>
        <span>/</span>
        <NuxtLink to="/products" class="hover:text-gray-700">Products</NuxtLink>
        <span>/</span>
        <span
          class="text-gray-600 font-medium capitalize truncate max-w-[180px]"
        >
          {{ product.category }}
        </span>
      </nav>
    </div>

    <ProductDetails v-if="product" :product="product" />
  </div>
</template>

<script setup>
import { ArrowLeft } from "lucide-vue-next";

const { id } = useRoute().params;
const uri = "https://fakestoreapi.com/products/" + id;

const { data: product } = await useFetch(uri, { key: id });

definePageMeta({
  layout: "products",
});
</script>
