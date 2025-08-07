<template>
  <div>
    <!-- Hero Section -->
    <section class="relative bg-gradient-to-r from-primary-600 to-primary-800 text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-4xl md:text-6xl font-bold mb-6">
              Discover Amazing Products
            </h1>
            <p class="text-xl mb-8 text-primary-100">
              Shop the latest trends with our curated collection of premium products. 
              Quality guaranteed, satisfaction assured.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <NuxtLink to="/products" class="btn-primary text-lg px-8 py-3">
                Shop Now
              </NuxtLink>
              <NuxtLink to="/categories" class="btn-secondary text-lg px-8 py-3">
                Browse Categories
              </NuxtLink>
            </div>
          </div>
          <div class="hidden lg:block">
            <div class="relative">
              <div class="absolute inset-0 bg-gradient-to-r from-primary-400 to-primary-600 rounded-lg transform rotate-3"></div>
              <div class="relative bg-white rounded-lg p-8 transform -rotate-1">
                <div class="grid grid-cols-2 gap-4">
                  <div class="bg-gray-100 rounded-lg p-4">
                    <div class="w-16 h-16 bg-primary-200 rounded-lg mb-2"></div>
                    <div class="h-4 bg-gray-300 rounded mb-2"></div>
                    <div class="h-3 bg-gray-300 rounded w-2/3"></div>
                  </div>
                  <div class="bg-gray-100 rounded-lg p-4">
                    <div class="w-16 h-16 bg-secondary-200 rounded-lg mb-2"></div>
                    <div class="h-4 bg-gray-300 rounded mb-2"></div>
                    <div class="h-3 bg-gray-300 rounded w-1/2"></div>
                  </div>
                  <div class="bg-gray-100 rounded-lg p-4">
                    <div class="w-16 h-16 bg-green-200 rounded-lg mb-2"></div>
                    <div class="h-4 bg-gray-300 rounded mb-2"></div>
                    <div class="h-3 bg-gray-300 rounded w-3/4"></div>
                  </div>
                  <div class="bg-gray-100 rounded-lg p-4">
                    <div class="w-16 h-16 bg-yellow-200 rounded-lg mb-2"></div>
                    <div class="h-4 bg-gray-300 rounded mb-2"></div>
                    <div class="h-3 bg-gray-300 rounded w-1/3"></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Categories Section -->
    <section class="py-16 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-12">
          <h2 class="text-3xl font-bold text-gray-900 mb-4">Shop by Category</h2>
          <p class="text-lg text-gray-600">Find exactly what you're looking for</p>
        </div>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
          <div v-for="category in categories" :key="category.id" class="group">
            <NuxtLink :to="`/categories/${category.slug}`" class="block">
              <div class="card p-6 text-center group-hover:scale-105 transition-transform duration-200">
                <div class="w-16 h-16 mx-auto mb-4 rounded-lg flex items-center justify-center" :class="category.bgColor">
                  <component :is="category.icon" class="w-8 h-8 text-white" />
                </div>
                <h3 class="font-semibold text-gray-900 mb-2">{{ category.name }}</h3>
                <p class="text-sm text-gray-600">{{ category.count }} products</p>
              </div>
            </NuxtLink>
          </div>
        </div>
      </div>
    </section>

    <!-- Featured Products -->
    <section class="py-16 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-12">
          <h2 class="text-3xl font-bold text-gray-900 mb-4">Featured Products</h2>
          <p class="text-lg text-gray-600">Handpicked products you'll love</p>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          <ProductCard 
            v-for="product in featuredProducts" 
            :key="product.id" 
            :product="product" 
          />
        </div>
        <div class="text-center mt-12">
          <NuxtLink to="/products" class="btn-primary">
            View All Products
          </NuxtLink>
        </div>
      </div>
    </section>

    <!-- Special Offers -->
    <section class="py-16 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
          <div class="card p-8">
            <div class="flex items-center mb-4">
              <div class="w-12 h-12 bg-primary-100 rounded-lg flex items-center justify-center mr-4">
                <svg class="w-6 h-6 text-primary-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
              </div>
              <div>
                <h3 class="text-xl font-semibold text-gray-900">Limited Time Offer</h3>
                <p class="text-gray-600">Flash sale ends in 24 hours</p>
              </div>
            </div>
            <p class="text-gray-700 mb-6">
              Don't miss out on our biggest sale of the year! Up to 70% off on selected items.
            </p>
            <NuxtLink to="/deals" class="btn-primary">
              Shop Deals
            </NuxtLink>
          </div>
          
          <div class="card p-8">
            <div class="flex items-center mb-4">
              <div class="w-12 h-12 bg-secondary-100 rounded-lg flex items-center justify-center mr-4">
                <svg class="w-6 h-6 text-secondary-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4" />
                </svg>
              </div>
              <div>
                <h3 class="text-xl font-semibold text-gray-900">Free Shipping</h3>
                <p class="text-gray-600">On orders over $50</p>
              </div>
            </div>
            <p class="text-gray-700 mb-6">
              Enjoy free shipping on all orders over $50. No hidden fees, no surprises.
            </p>
            <NuxtLink to="/shipping" class="btn-secondary">
              Learn More
            </NuxtLink>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
// Mock data for categories
const categories = ref([
  {
    id: 1,
    name: 'Electronics',
    slug: 'electronics',
    count: 156,
    bgColor: 'bg-blue-500',
    icon: 'DevicePhoneMobileIcon'
  },
  {
    id: 2,
    name: 'Fashion',
    slug: 'fashion',
    count: 234,
    bgColor: 'bg-pink-500',
    icon: 'ShoppingBagIcon'
  },
  {
    id: 3,
    name: 'Home & Garden',
    slug: 'home-garden',
    count: 89,
    bgColor: 'bg-green-500',
    icon: 'HomeIcon'
  },
  {
    id: 4,
    name: 'Sports',
    slug: 'sports',
    count: 67,
    bgColor: 'bg-orange-500',
    icon: 'TrophyIcon'
  }
])

// Mock data for featured products
const featuredProducts = ref([
  {
    id: 1,
    name: 'Wireless Headphones',
    price: 129.99,
    originalPrice: 199.99,
    image: 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400&h=400&fit=crop',
    rating: 4.5,
    reviews: 128,
    isNew: true
  },
  {
    id: 2,
    name: 'Smart Watch',
    price: 299.99,
    originalPrice: 399.99,
    image: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400&h=400&fit=crop',
    rating: 4.8,
    reviews: 89,
    isNew: false
  },
  {
    id: 3,
    name: 'Laptop Stand',
    price: 49.99,
    originalPrice: 79.99,
    image: 'https://images.unsplash.com/photo-1586953208448-b95a79798f07?w=400&h=400&fit=crop',
    rating: 4.2,
    reviews: 56,
    isNew: false
  },
  {
    id: 4,
    name: 'Coffee Maker',
    price: 89.99,
    originalPrice: 129.99,
    image: 'https://images.unsplash.com/photo-1517668808822-9ebb02f2a0e6?w=400&h=400&fit=crop',
    rating: 4.6,
    reviews: 203,
    isNew: true
  }
])

// Icons for categories
const DevicePhoneMobileIcon = {
  template: `<svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 18h.01M8 21h8a2 2 0 002-2V5a2 2 0 00-2-2H8a2 2 0 00-2 2v14a2 2 0 002 2z" />
  </svg>`
}

const ShoppingBagIcon = {
  template: `<svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
  </svg>`
}

const HomeIcon = {
  template: `<svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
  </svg>`
}

const TrophyIcon = {
  template: `<svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z" />
  </svg>`
}
</script>
