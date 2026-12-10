<template>
  <div class="min-h-screen flex flex-col bg-gray-50 text-gray-800">
    <!-- Sticky Store Header -->
    <header
      class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-gray-100 shadow-sm"
    >
      <nav
        class="container mx-auto px-4 py-3.5 flex items-center justify-between"
      >
        <NuxtLink
          to="/products"
          class="inline-flex items-center gap-2 text-2xl font-extrabold text-gray-900 tracking-tight"
        >
          <div
            class="w-9 h-9 rounded-lg bg-[#12b488]/10 text-[#12b488] flex items-center justify-center"
          >
            <ShoppingBag class="w-5 h-5 stroke-[2.2]" />
          </div>
          <span>Zeek <span class="text-[#12b488]">Store</span></span>
        </NuxtLink>

        <ul class="flex items-center gap-6 text-sm font-semibold text-gray-600">
          <li>
            <NuxtLink to="/" class="hover:text-[#12b488] transition"
              >Home</NuxtLink
            >
          </li>
          <li>
            <NuxtLink to="/about" class="hover:text-[#12b488] transition"
              >About</NuxtLink
            >
          </li>
          <li>
            <NuxtLink
              to="/products"
              class="text-[#12b488] border-b-2 border-[#12b488] py-1"
            >
              Catalog
            </NuxtLink>
          </li>
        </ul>
      </nav>
    </header>

    <main class="container mx-auto px-4 py-6 flex-grow">
      <slot />
    </main>

    <AppFooter />
  </div>
</template>

<script setup>
import { ShoppingBag } from "lucide-vue-next";
</script>
