<template>
  <div class="space-y-16 py-6">
    <section
      class="bg-white rounded-2xl shadow-sm p-8 md:p-14 text-center border border-gray-100"
    >
      <span
        class="inline-block px-3 py-1 text-xs font-semibold tracking-wider text-[#12b488] uppercase bg-[#12b488]/10 rounded-full mb-4"
      >
        Welcome to Zeek Store
      </span>
      <h1
        class="text-4xl md:text-5xl font-extrabold text-gray-900 tracking-tight mb-6"
      >
        Style and quality,
        <span class="text-[#12b488]">delivered to your door.</span>
      </h1>
      <p class="max-w-2xl mx-auto text-lg text-gray-600 mb-8 leading-relaxed">
        Founded with a passion for making great products accessible in just a
        few clicks,
        <strong>Zeek Store</strong> curates the finest fashion, electronics, and
        everyday essentials at the best value for money.
      </p>
      <div class="flex flex-wrap justify-center gap-4">
        <NuxtLink
          to="/products"
          class="btn px-6 py-3 text-base font-medium shadow-sm hover:opacity-90 transition"
        >
          Explore Catalog
        </NuxtLink>
        <NuxtLink
          to="/"
          class="px-6 py-3 text-base font-medium text-gray-700 bg-gray-100 rounded-md hover:bg-gray-200 transition"
        >
          Back to Home
        </NuxtLink>
      </div>
    </section>

    <section class="grid grid-cols-2 md:grid-cols-4 gap-6">
      <div class="card text-center p-6">
        <p class="text-3xl font-extrabold text-[#12b488]">100+</p>
        <p class="text-sm text-gray-500 mt-1 font-medium">Happy Customers</p>
      </div>
      <div class="card text-center p-6">
        <p class="text-3xl font-extrabold text-[#12b488]">4.9 / 5</p>
        <p class="text-sm text-gray-500 mt-1 font-medium">Average Rating</p>
      </div>
      <div class="card text-center p-6">
        <p class="text-3xl font-extrabold text-[#12b488]">24h / 48h</p>
        <p class="text-sm text-gray-500 mt-1 font-medium">Fast Shipping</p>
      </div>
      <div class="card text-center p-6">
        <p class="text-3xl font-extrabold text-[#12b488]">100%</p>
        <p class="text-sm text-gray-500 mt-1 font-medium">Secure Checkout</p>
      </div>
    </section>

    <section
      class="grid grid-cols-1 md:grid-cols-2 gap-10 items-center bg-white rounded-2xl shadow-sm p-8 md:p-12 border border-gray-100"
    >
      <div class="space-y-4">
        <h2 class="text-3xl font-bold text-gray-900">Our Story</h2>
        <p class="text-gray-600 leading-relaxed">
          It all started with a simple idea: online shopping should be seamless,
          transparent, and inspiring. At <strong>Zeek Store</strong>, we cut out
          unnecessary middlemen to bring you trendy, durable items at fair
          prices.
        </p>
        <p class="text-gray-600 leading-relaxed">
          Whether you are looking for casual wear, elegant jewelry, or
          high-performance tech gear, every item in our catalog is carefully
          vetted before hitting our store.
        </p>
      </div>
      <div class="bg-gray-50 rounded-xl p-8 border border-gray-100 space-y-4">
        <h3 class="text-xl font-bold text-gray-800">Our Commitments</h3>
        <ul class="space-y-3 text-gray-600">
          <li class="flex items-start gap-3">
            <span class="text-[#12b488] font-bold">✓</span>
            <span
              ><strong>Certified Quality:</strong> Products tested and approved
              by our team.</span
            >
          </li>
          <li class="flex items-start gap-3">
            <span class="text-[#12b488] font-bold">✓</span>
            <span
              ><strong>30-Day Returns:</strong> Hassle-free money-back
              guarantee.</span
            >
          </li>
          <li class="flex items-start gap-3">
            <span class="text-[#12b488] font-bold">✓</span>
            <span
              ><strong>Responsive Support:</strong> A dedicated customer care
              team available 24/7.</span
            >
          </li>
        </ul>
      </div>
    </section>

    <section>
      <div class="text-center mb-10">
        <h2 class="text-3xl font-bold text-gray-900">Why Choose Zeek Store?</h2>
        <p class="text-gray-500 mt-2">
          Three core pillars that drive our store every day.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="card p-6 space-y-3">
          <h3 class="text-xl font-bold text-gray-800">Express Delivery</h3>
          <p class="text-gray-600 text-sm leading-relaxed">
            All orders placed before 3 PM are packed and shipped the same day
            with real-time tracking.
          </p>
        </div>

        <div class="card p-6 space-y-3">
          <h3 class="text-xl font-bold text-gray-800">Secure Payments</h3>
          <p class="text-gray-600 text-sm leading-relaxed">
            Your payment details are encrypted end-to-end using industry-leading
            e-commerce security standards.
          </p>
        </div>

        <div class="card p-6 space-y-3">
          <h3 class="text-xl font-bold text-gray-800">Premium Selection</h3>
          <p class="text-gray-600 text-sm leading-relaxed">
            Regularly updated collections bringing you the latest trends in
            tech, fashion, and jewelry.
          </p>
        </div>
      </div>
    </section>

    <section
      class="bg-[#12b488] rounded-2xl p-8 md:p-12 text-center text-white shadow-md"
    >
      <h2 class="text-3xl font-bold mb-3">
        Ready to discover our latest arrivals?
      </h2>
      <p class="text-white/90 max-w-xl mx-auto mb-6">
        Browse our entire collection and take advantage of today's deals on Zeek
        Store.
      </p>
      <NuxtLink
        to="/products"
        class="inline-block bg-white text-[#12b488] font-bold px-8 py-3 rounded-md shadow hover:bg-gray-100 transition"
      >
        Shop All Products
      </NuxtLink>
    </section>
  </div>
</template>
