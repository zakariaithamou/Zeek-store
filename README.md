<div align="center">

# Zeek Store

**A modern, responsive e-commerce storefront built with Nuxt 3, Tailwind CSS, and FakeStoreAPI.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-zeek--store.netlify.app-12b488?style=for-the-badge&logo=netlify&logoColor=white)](https://zeek-store.netlify.app/)
[![Nuxt 3](https://img.shields.io/badge/Nuxt_3-00DC82?style=for-the-badge&logo=nuxt.js&logoColor=white)](https://nuxt.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Lucide Icons](https://img.shields.io/badge/Lucide_Icons-F56565?style=for-the-badge&logo=lucide&logoColor=white)](https://lucide.dev/)

🌐 **Live Storefront:** [https://zeek-store.netlify.app/](https://zeek-store.netlify.app/)

</div>

---

##  Overview

**Zeek Store** is a full-featured e-commerce web application built using **Nuxt 3**. It consumes live product catalog data from the [FakeStoreAPI](https://fakestoreapi.com/) and delivers a sleek retail shopping experience with real-time filtering, dynamic routing, custom layouts, and automated continuous deployment via **GitHub** and **Netlify**.

---

##  Key Features

- ** Retail Storefront Homepage (`/`):** High-contrast promotional hero banner with a live best-seller spotlight card, quick-access category tiles, trending products showcase, and a customer reassurance bar.
- **Interactive Product Catalog (`/products`):**
  - Category pill navigation (*All Products*, *Electronics & Tech*, *Men's Fashion*, *Women's Style*, *Jewelry & Gifts*).
  - Connected multi-filter bar (**Category** & **Price Range**: Under \$50, \$50–\$150, Over \$150).
  - Real-time sorting (**Featured**, **Price: Low to High**, **Price: High to Low**).
- **Dynamic Product Details (`/products/[id]`):** Dedicated product pages fetched dynamically by route ID, featuring star ratings, stock status, quantity selector, and interactive add-to-cart feedback.
- **Brand Story Page (`/about`):** Clean overview of Zeek Store's mission, delivery commitments, and catalog highlights.
- **Custom Layouts & Reusable Components:** Separate `default` and `products` layouts sharing a sticky glassmorphic navigation bar and a multi-column `<AppFooter />`.

---

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Framework** | [Nuxt 3](https://nuxt.com/) (Vue 3 Composition API & File-Based Routing) |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) (`@nuxtjs/tailwindcss`) |
| **Icons** | [Lucide Vue Next](https://lucide.dev/) |
| **Data Source** | [FakeStoreAPI](https://fakestoreapi.com/) via Nuxt `useFetch` |
| **Hosting & CI/CD** | [Netlify](https://www.netlify.com/) (Continuous Deployment from GitHub) |

---

## 📂 Project Structure

```text
zeek-store/
├── app/
│   ├── assets/
│   │   └── css/
│   │       └── tailwind.css       # Global Tailwind styles & custom utility classes
│   ├── components/
│   │   ├── AppFooter.vue          # Reusable multi-column store footer
│   │   ├── ProductCard.vue        # Product grid card with price & rating
│   │   └── ProductDetails.vue     # Detailed product view with quantity counter
│   ├── layouts/
│   │   ├── default.vue            # Main storefront layout
│   │   └── products.vue           # Dedicated catalog layout
│   ├── pages/
│   │   ├── index.vue              # Store homepage
│   │   ├── about.vue              # About page
│   │   └── products/
│   │       ├── index.vue          # Filterable & sortable product catalog
│   │       └── [id].vue           # Dynamic product detail route
│   └── app.vue                    # Root Nuxt application shell
├── nuxt.config.ts                 # Nuxt configuration & modules
└── package.json                   # Project dependencies & scripts
```

---

## 💻 Local Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/zakariaithamou/Zeek-store.git](https://github.com/zakariaithamou/Zeek-store.git)
   cd Zeek-store
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

---

## ☁️ Deployment & Useful Commands

This project is configured for **Continuous Deployment (CI/CD)** on **Netlify**:

- **Live URL:** [https://zeek-store.netlify.app/](https://zeek-store.netlify.app/)
- **Build Command:** `npm run build`
- **Publish Directory:** `dist` / `.output/public`

### Build & Preview Locally
```bash
npm run build
npm run preview
```

### Push Updates to GitHub (Triggers Auto-Deploy on Netlify)
```bash
git add .
git commit -m "Update Zeek Store"
git push -u origin main
```

---
