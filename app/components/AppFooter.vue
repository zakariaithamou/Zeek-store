<template>
  <footer class="bg-gray-900 text-gray-300 mt-16 border-t border-gray-800">
    <div class="container mx-auto px-4 py-12">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10">
        <!-- Colonne 1 : Marque & Description -->
        <div class="space-y-4">
          <NuxtLink
            to="/"
            class="inline-flex items-center gap-2 text-2xl font-extrabold text-white tracking-tight"
          >
            <ShoppingBag class="w-7 h-7 text-[#12b488]" />
            <span>Zeek <span class="text-[#12b488]">Store</span></span>
          </NuxtLink>
          <p class="text-sm text-gray-400 leading-relaxed">
            Your everyday destination for curated tech gear, modern fashion, and
            essential accessories with fast delivery.
          </p>
          <div class="flex items-center gap-3 pt-2">
            <a
              href="#"
              aria-label="Instagram"
              class="w-9 h-9 rounded-lg bg-gray-800 hover:bg-[#12b488] text-gray-300 hover:text-white flex items-center justify-center transition"
            >
              <Instagram class="w-4 h-4" />
            </a>
            <a
              href="#"
              aria-label="Twitter"
              class="w-9 h-9 rounded-lg bg-gray-800 hover:bg-[#12b488] text-gray-300 hover:text-white flex items-center justify-center transition"
            >
              <Twitter class="w-4 h-4" />
            </a>
            <a
              href="#"
              aria-label="GitHub"
              class="w-9 h-9 rounded-lg bg-gray-800 hover:bg-[#12b488] text-gray-300 hover:text-white flex items-center justify-center transition"
            >
              <Github class="w-4 h-4" />
            </a>
          </div>
        </div>

        <!-- Colonne 2 : Navigation -->
        <div>
          <h3
            class="text-white font-bold uppercase text-xs tracking-wider mb-4"
          >
            Navigation
          </h3>
          <ul class="space-y-2.5 text-sm">
            <li>
              <NuxtLink to="/" class="hover:text-[#12b488] transition"
                >Home</NuxtLink
              >
            </li>
            <li>
              <NuxtLink to="/products" class="hover:text-[#12b488] transition"
                >All Products</NuxtLink
              >
            </li>
            <li>
              <NuxtLink to="/about" class="hover:text-[#12b488] transition"
                >About Us</NuxtLink
              >
            </li>
          </ul>
        </div>

        <!-- Colonne 3 : Catégories -->
        <div>
          <h3
            class="text-white font-bold uppercase text-xs tracking-wider mb-4"
          >
            Categories
          </h3>
          <ul class="space-y-2.5 text-sm">
            <li>
              <NuxtLink to="/products" class="hover:text-[#12b488] transition"
                >Electronics & Tech</NuxtLink
              >
            </li>
            <li>
              <NuxtLink to="/products" class="hover:text-[#12b488] transition"
                >Men's Fashion</NuxtLink
              >
            </li>
            <li>
              <NuxtLink to="/products" class="hover:text-[#12b488] transition"
                >Women's Style</NuxtLink
              >
            </li>
            <li>
              <NuxtLink to="/products" class="hover:text-[#12b488] transition"
                >Jewelry & Gifts</NuxtLink
              >
            </li>
          </ul>
        </div>

        <!-- Colonne 4 : Contact & Newsletter -->
        <div class="space-y-4">
          <h3 class="text-white font-bold uppercase text-xs tracking-wider">
            Stay Updated
          </h3>
          <p class="text-sm text-gray-400">
            Subscribe to get special offers and new arrivals directly in your
            inbox.
          </p>
          <form @submit.prevent class="flex gap-2">
            <input
              type="email"
              placeholder="Enter your email"
              class="w-full px-3.5 py-2 rounded-lg bg-gray-800 border border-gray-700 text-sm text-white placeholder-gray-400 focus:outline-none focus:border-[#12b488]"
            />
            <button
              type="submit"
              class="bg-[#12b488] hover:bg-[#0e9670] text-white px-4 py-2 rounded-lg text-sm font-semibold transition shrink-0"
            >
              Join
            </button>
          </form>
          <div class="space-y-1.5 pt-2 text-xs text-gray-400">
            <p class="flex items-center gap-2">
              <MapPin class="w-4 h-4 text-[#12b488]" />
              <span>Safi / Agadir, Morocco</span>
            </p>
            <p class="flex items-center gap-2">
              <Mail class="w-4 h-4 text-[#12b488]" />
              <span>contact@zeekstore.ma</span>
            </p>
          </div>
        </div>
      </div>

      <!-- Barre inférieure : Copyright & Paiements -->
      <div
        class="border-t border-gray-800 mt-10 pt-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-gray-400"
      >
        <p>© {{ new Date().getFullYear() }} Zeek Store. All rights reserved.</p>
        <div class="flex items-center gap-4">
          <span class="inline-flex items-center gap-1.5">
            <ShieldCheck class="w-4 h-4 text-[#12b488]" />
            <span>100% Secure Payment</span>
          </span>
          <span>•</span>
          <span>Powered by Nuxt 3 & FakeStoreAPI</span>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import {
  ShoppingBag,
  Instagram,
  Twitter,
  Github,
  MapPin,
  Mail,
  ShieldCheck,
} from "lucide-vue-next";
</script>
