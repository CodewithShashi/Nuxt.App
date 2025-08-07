<template>
  <div class="py-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Page Header -->
      <div class="mb-8">
        <h1 class="text-3xl font-bold text-gray-900 mb-2">All Categories</h1>
        <p class="text-gray-600">Browse products by category</p>
      </div>

      <!-- Categories Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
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
