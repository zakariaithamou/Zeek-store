<template>
  <div
    class="bg-white rounded-2xl shadow-sm border border-gray-100 overflow-hidden"
  >
    <div class="grid grid-cols-1 lg:grid-cols-12">
      <div
        class="lg:col-span-5 bg-white p-8 md:p-12 flex items-center justify-center border-b lg:border-b-0 lg:border-r border-gray-100"
      >
        <div
          class="relative w-full max-w-sm aspect-square flex items-center justify-center p-4"
        >
          <img
            :src="product.image"
            :alt="product.title"
            class="max-h-full max-w-full object-contain hover:scale-105 transition duration-300"
          />
        </div>
      </div>

      <div
        class="lg:col-span-7 p-8 md:p-12 flex flex-col justify-between space-y-6"
      >
        <div class="space-y-4">
          <!-- Category Badge -->
          <div class="flex flex-wrap items-center gap-3">
            <span
              class="px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider bg-[#12b488]/10 text-[#12b488]"
            >
              {{ product.category }}
            </span>
          </div>

          <h1
            class="text-2xl md:text-4xl font-extrabold text-gray-900 leading-tight"
          >
            {{ product.title }}
          </h1>

          <div v-if="product.rating" class="flex items-center gap-3 text-sm">
            <div
              class="inline-flex items-center gap-1 bg-amber-50 text-amber-700 font-bold px-2.5 py-1 rounded-md"
            >
              <Star class="w-4 h-4 fill-amber-400 text-amber-400" />
              <span>{{ product.rating.rate }}</span>
            </div>
          </div>

          <div class="pt-2 pb-4 border-b border-gray-100">
            <p class="text-3xl md:text-4xl font-extrabold text-[#12b488]">
              ${{ product.price.toFixed(2) }}
            </p>
            <p class="text-xs text-gray-400 mt-1">
              Tax included. Free shipping on orders over $50.
            </p>
          </div>

          <div class="space-y-2 pt-1">
            <h3
              class="text-sm font-bold uppercase tracking-wider text-gray-900"
            >
              Product Description
            </h3>
            <p class="text-gray-600 text-sm md:text-base leading-relaxed">
              {{ product.description }}
            </p>
          </div>
        </div>

        <div class="space-y-5 pt-4 border-t border-gray-100">
          <div class="flex flex-wrap items-center gap-4">
            <div
              class="inline-flex items-center border border-gray-300 rounded-lg bg-gray-50"
            >
              <button
                type="button"
                @click="quantity > 1 && quantity--"
                class="p-3 text-gray-600 hover:text-gray-900 transition cursor-pointer"
                aria-label="Decrease quantity"
              >
                <Minus class="w-4 h-4" />
              </button>
              <span class="px-4 font-bold text-gray-900 select-none">{{
                quantity
              }}</span>
              <button
                type="button"
                @click="quantity++"
                class="p-3 text-gray-600 hover:text-gray-900 transition cursor-pointer"
                aria-label="Increase quantity"
              >
                <Plus class="w-4 h-4" />
              </button>
            </div>

            <button
              type="button"
              @click="handleAddToCart"
              class="flex-1 min-w-[200px] inline-flex items-center justify-center gap-2 bg-[#12b488] hover:bg-[#0e9670] text-white font-bold px-8 py-3.5 rounded-lg shadow-sm transition cursor-pointer"
            >
              <ShoppingCart class="w-5 h-5" />
              <span>{{
                added
                  ? "Added to Cart!"
                  : `Add to Cart — $${(product.price * quantity).toFixed(2)}`
              }}</span>
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import {
  Star,
  ShoppingCart,
  Minus,
  Plus,
} from "lucide-vue-next";

const { product } = defineProps(["product"]);

const quantity = ref(1);
const added = ref(false);

const handleAddToCart = () => {
  added.value = true;
  setTimeout(() => {
    added.value = false;
  }, 2000);
};
</script>
