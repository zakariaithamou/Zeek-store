<template>
  <div class="space-y-12 py-4">
    <section
      class="relative overflow-hidden rounded-2xl bg-gray-900 text-white shadow-lg"
    >
      <div class="grid grid-cols-1 lg:grid-cols-12 items-center">
        <div class="p-8 md:p-14 lg:col-span-7 space-y-6">
          <h1
            class="text-4xl md:text-5xl font-extrabold tracking-tight leading-tight"
          >
            Upgrade Your Everyday Gear at
            <span class="text-[#12b488]">Zeek Store.</span>
          </h1>

          <p class="text-gray-300 text-lg max-w-xl leading-relaxed">
            Discover top-rated electronics, essential accessories, and modern
            apparel. Curated quality with fast delivery straight to your door.
          </p>

          <div class="flex flex-wrap items-center gap-4 pt-2">
            <NuxtLink
              to="/products"
              class="inline-flex items-center gap-2 bg-[#12b488] hover:bg-[#0e9670] text-white font-bold px-7 py-3.5 rounded-lg transition shadow-md"
            >
              <ShoppingBag class="w-5 h-5" />
              <span>Shop All Products</span>
            </NuxtLink>
            <NuxtLink
              to="/about"
              class="bg-white/10 hover:bg-white/20 text-white font-semibold px-6 py-3.5 rounded-lg transition border border-white/15"
            >
              Why Zeek Store?
            </NuxtLink>
          </div>
        </div>

        <div
          class="lg:col-span-5 bg-gradient-to-br from-gray-800 to-gray-900 p-8 md:p-12 flex items-center justify-center border-t lg:border-t-0 lg:border-l border-gray-800"
        >
          <div
            v-if="featuredHero"
            class="bg-white text-gray-900 rounded-xl p-6 shadow-xl max-w-xs w-full text-center space-y-4"
          >
            <span
              class="inline-flex items-center gap-1 bg-amber-100 text-amber-800 text-xs font-bold px-2.5 py-1 rounded"
            >
              <Flame class="w-3.5 h-3.5" />
              <span>Best Seller</span>
            </span>
            <img
              :src="featuredHero.image"
              :alt="featuredHero.title"
              class="h-40 mx-auto object-contain"
            />
            <h3 class="font-bold text-gray-800 truncate">
              {{ featuredHero.title }}
            </h3>
            <p class="text-2xl font-extrabold text-[#12b488]">
              ${{ featuredHero.price }}
            </p>
            <NuxtLink
              :to="`/products/${featuredHero.id}`"
              class="btn w-full py-2.5 font-semibold inline-flex items-center justify-center gap-1.5"
            >
              <span>View Deal</span>
              <ArrowRight class="w-4 h-4" />
            </NuxtLink>
          </div>
        </div>
      </div>
    </section>

    <section>
      <div class="flex items-center justify-between mb-6">
        <h2 class="text-2xl font-bold text-gray-900">Shop by Category</h2>
        <NuxtLink
          to="/products"
          class="inline-flex items-center gap-1 text-sm font-semibold text-[#12b488] hover:underline"
        >
          <span>View full catalog</span>
          <ArrowRight class="w-4 h-4" />
        </NuxtLink>
      </div>

      <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
        <NuxtLink
          v-for="cat in categories"
          :key="cat.name"
          to="/products"
          class="group bg-white p-6 rounded-xl border border-gray-100 shadow-sm hover:border-[#12b488] hover:shadow-md transition flex flex-col items-center text-center gap-3"
        >
          <div
            class="w-14 h-14 rounded-full bg-gray-50 group-hover:bg-[#12b488]/10 text-gray-700 group-hover:text-[#12b488] flex items-center justify-center transition"
          >
            <component :is="cat.icon" class="w-7 h-7 stroke-[1.75]" />
          </div>
          <div>
            <h3
              class="font-bold text-gray-900 group-hover:text-[#12b488] transition"
            >
              {{ cat.name }}
            </h3>
            <p class="text-xs text-gray-500 mt-0.5">{{ cat.subtitle }}</p>
          </div>
        </NuxtLink>
      </div>
    </section>

    <section>
      <div class="flex items-center justify-between mb-6">
        <div>
          <h2 class="text-2xl font-bold text-gray-900">Trending Now</h2>
          <p class="text-sm text-gray-500">
            Top picks selected for you this week
          </p>
        </div>
        <NuxtLink to="/products" class="btn font-semibold">
          See All ({{ products?.length || 0 }})
        </NuxtLink>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-5">
        <div v-for="p in featuredProducts" :key="p.id">
          <ProductCard :product="p" />
        </div>
      </div>
    </section>

    <section class="bg-white rounded-2xl border border-gray-100 shadow-sm p-8">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
        <div class="flex items-start gap-4">
          <div
            class="w-11 h-11 shrink-0 rounded-lg bg-[#12b488]/10 text-[#12b488] flex items-center justify-center"
          >
            <Truck class="w-5 h-5" />
          </div>
          <div>
            <h4 class="font-bold text-gray-900">Fast Home Delivery</h4>
            <p class="text-xs text-gray-500 mt-1 leading-relaxed">
              Free shipping across Morocco on orders over $50 within 48h.
            </p>
          </div>
        </div>

        <div class="flex items-start gap-4">
          <div
            class="w-11 h-11 shrink-0 rounded-lg bg-[#12b488]/10 text-[#12b488] flex items-center justify-center"
          >
            <CreditCard class="w-5 h-5" />
          </div>
          <div>
            <h4 class="font-bold text-gray-900">Flexible Payment</h4>
            <p class="text-xs text-gray-500 mt-1 leading-relaxed">
              Pay online securely by card or Cash on Delivery at your doorstep.
            </p>
          </div>
        </div>

        <div class="flex items-start gap-4">
          <div
            class="w-11 h-11 shrink-0 rounded-lg bg-[#12b488]/10 text-[#12b488] flex items-center justify-center"
          >
            <RotateCcw class="w-5 h-5" />
          </div>
          <div>
            <h4 class="font-bold text-gray-900">Easy 30-Day Returns</h4>
            <p class="text-xs text-gray-500 mt-1 leading-relaxed">
              Changed your mind? Return any item easily within 30 days.
            </p>
          </div>
        </div>

        <div class="flex items-start gap-4">
          <div
            class="w-11 h-11 shrink-0 rounded-lg bg-[#12b488]/10 text-[#12b488] flex items-center justify-center"
          >
            <Headphones class="w-5 h-5" />
          </div>
          <div>
            <h4 class="font-bold text-gray-900">24/7 Customer Care</h4>
            <p class="text-xs text-gray-500 mt-1 leading-relaxed">
              Dedicated support team ready to assist before and after purchase.
            </p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import {
  Laptop,
  Shirt,
  ShoppingBag,
  Gem,
  Truck,
  CreditCard,
  RotateCcw,
  Headphones,
  ArrowRight,
  Sparkles,
  Flame,
} from "lucide-vue-next";

const { data: products } = await useFetch("https://fakestoreapi.com/products");

const featuredHero = computed(() => {
  if (!products.value) return null;
  return (
    products.value.find((p) => p.category === "electronics") ||
    products.value[0]
  );
});

const featuredProducts = computed(() => {
  return products.value ? products.value.slice(0, 4) : [];
});

const categories = [
  {
    name: "Electronics & Tech",
    subtitle: "SSDs, monitors & gear",
    icon: Laptop,
  },
  { name: "Men's Fashion", subtitle: "Jackets, tees & casuals", icon: Shirt },
  {
    name: "Women's Style",
    subtitle: "Coats, tops & essentials",
    icon: ShoppingBag,
  },
  { name: "Jewelry & Gifts", subtitle: "Rings, bracelets & gold", icon: Gem },
];
</script>
