<template>
  <div class="space-y-8 py-4">
    <div class="flex flex-wrap items-center justify-center gap-3">
      <button
        v-for="tab in categoryTabs"
        :key="tab.value"
        @click="selectedCategory = tab.value"
        :class="[
          'inline-flex items-center gap-2 px-5 py-2.5 rounded-full text-sm font-bold border transition cursor-pointer',
          selectedCategory === tab.value
            ? 'bg-gray-900 text-white border-gray-900 shadow-sm'
            : 'bg-white text-gray-700 border-gray-300 hover:border-[#12b488] hover:text-[#12b488]',
        ]"
      >
        <component
          :is="tab.icon"
          :class="[
            'w-4 h-4',
            selectedCategory === tab.value
              ? 'text-[#12b488]'
              : 'text-[#12b488]',
          ]"
        />
        <span>{{ tab.label }}</span>
      </button>
    </div>

    <div
      class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pt-2"
    >
      <div>
        <h1
          class="text-3xl md:text-4xl font-extrabold text-gray-900 tracking-tight"
        >
          {{ activeCategoryTitle }}
        </h1>
        <p class="text-sm text-gray-500 mt-1">
          Showing
          <span class="font-bold text-gray-800">{{
            filteredProducts.length
          }}</span>
          products
        </p>
      </div>

      <div class="relative min-w-[220px]">
        <select
          v-model="sortBy"
          class="w-full appearance-none bg-white border border-gray-300 text-gray-800 font-bold text-sm px-4 py-3 pr-10 rounded-md focus:outline-none focus:border-[#12b488] cursor-pointer"
        >
          <option value="default">Sort by: Featured</option>
          <option value="price-asc">Price: Low to High</option>
          <option value="price-desc">Price: High to Low</option>
        </select>
        <ChevronDown
          class="w-4 h-4 text-gray-600 absolute right-3.5 top-1/2 -translate-y-1/2 pointer-events-none"
        />
      </div>
    </div>

    <div
      class="max-w-xl grid grid-cols-1 sm:grid-cols-2 bg-white border border-gray-200 rounded-md divide-y sm:divide-y-0 sm:divide-x divide-gray-300 shadow-xs"
    >
      <div class="relative">
        <select
          v-model="selectedCategory"
          class="w-full appearance-none bg-transparent text-gray-800 font-bold text-sm px-4 py-2.5 pr-9 focus:outline-none cursor-pointer"
        >
          <option value="all">Categories: All</option>
          <option value="electronics">Electronics & Tech</option>
          <option value="men's clothing">Men's Fashion</option>
          <option value="women's clothing">Women's Style</option>
          <option value="jewelery">Jewelry & Gifts</option>
        </select>
        <ChevronDown
          class="w-4 h-4 text-gray-700 absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none"
        />
      </div>

      <div class="relative">
        <select
          v-model="selectedPrice"
          class="w-full appearance-none bg-transparent text-gray-800 font-bold text-sm px-4 py-2.5 pr-9 focus:outline-none cursor-pointer"
        >
          <option value="all">Price: All</option>
          <option value="under-50">Under $50</option>
          <option value="50-150">$50 – $150</option>
          <option value="over-150">Over $150</option>
        </select>
        <ChevronDown
          class="w-4 h-4 text-gray-700 absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none"
        />
      </div>
    </div>

    <div
      v-if="filteredProducts.length > 0"
      class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-5"
    >
      <div v-for="p in filteredProducts" :key="p.id">
        <ProductCard :product="p" />
      </div>
    </div>

    <div
      v-else
      class="bg-white rounded-xl border border-gray-200 p-12 text-center space-y-3"
    >
      <p class="text-lg font-bold text-gray-800">
        No products match your selected filters.
      </p>
      <p class="text-sm text-gray-500">
        Try resetting your category or price filters.
      </p>
      <button
        @click="resetFilters"
        class="btn px-6 py-2.5 font-semibold mt-2 cursor-pointer"
      >
        Reset All Filters
      </button>
    </div>
  </div>
</template>

<script setup>
import {
  LayoutGrid,
  Laptop,
  Shirt,
  ShoppingBag,
  Gem,
  ChevronDown,
} from "lucide-vue-next";

definePageMeta({
  layout: "products",
});

const { data: products } = await useFetch("https://fakestoreapi.com/products");

const selectedCategory = ref("all");
const selectedPrice = ref("all");
const sortBy = ref("default");

const categoryTabs = [
  { label: "All Products", value: "all", icon: LayoutGrid },
  { label: "Electronics & Tech", value: "electronics", icon: Laptop },
  { label: "Men's Fashion", value: "men's clothing", icon: Shirt },
  { label: "Women's Style", value: "women's clothing", icon: ShoppingBag },
  { label: "Jewelry & Gifts", value: "jewelery", icon: Gem },
];

const activeCategoryTitle = computed(() => {
  const activeTab = categoryTabs.find(
    (t) => t.value === selectedCategory.value,
  );
  return activeTab ? activeTab.label : "All Products";
});

const filteredProducts = computed(() => {
  if (!products.value) return [];

  let list = [...products.value];

  if (selectedCategory.value !== "all") {
    list = list.filter((p) => p.category === selectedCategory.value);
  }

  if (selectedPrice.value === "under-50") {
    list = list.filter((p) => p.price < 50);
  } else if (selectedPrice.value === "50-150") {
    list = list.filter((p) => p.price >= 50 && p.price <= 150);
  } else if (selectedPrice.value === "over-150") {
    list = list.filter((p) => p.price > 150);
  }

  if (sortBy.value === "price-asc") {
    list.sort((a, b) => a.price - b.price);
  } else if (sortBy.value === "price-desc") {
    list.sort((a, b) => b.price - a.price);
  }

  return list;
});

const resetFilters = () => {
  selectedCategory.value = "all";
  selectedPrice.value = "all";
  sortBy.value = "default";
};
</script>
