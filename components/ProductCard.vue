<template>
  <div class="card group">
    <div class="relative overflow-hidden">
      <img 
        :src="product.image" 
        :alt="product.name"
        class="w-full h-48 object-cover group-hover:scale-105 transition-transform duration-200"
      />
      <div v-if="product.isNew" class="absolute top-2 left-2">
        <span class="bg-primary-600 text-white text-xs px-2 py-1 rounded-full">New</span>
      </div>
      <div v-if="product.originalPrice && product.originalPrice > product.price" class="absolute top-2 right-2">
        <span class="bg-red-500 text-white text-xs px-2 py-1 rounded-full">
          {{ Math.round(((product.originalPrice - product.price) / product.originalPrice) * 100) }}% OFF
        </span>
      </div>
      <button class="absolute bottom-2 right-2 bg-white rounded-full p-2 shadow-md opacity-0 group-hover:opacity-100 transition-opacity duration-200">
        <svg class="w-5 h-5 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />
        </svg>
      </button>
    </div>
    
    <div class="p-4">
      <h3 class="font-semibold text-gray-900 mb-2 group-hover:text-primary-600 transition-colors">
        {{ product.name }}
      </h3>
      
      <div class="flex items-center mb-2">
        <div class="flex items-center">
          <div class="flex items-center">
            <svg v-for="star in 5" :key="star" class="w-4 h-4" :class="star <= Math.floor(product.rating) ? 'text-yellow-400' : 'text-gray-300'" fill="currentColor" viewBox="0 0 20 20">
              <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z" />
            </svg>
          </div>
          <span class="text-sm text-gray-600 ml-1">{{ product.rating }}</span>
        </div>
        <span class="text-sm text-gray-500 ml-2">({{ product.reviews }})</span>
      </div>
      
      <div class="flex items-center justify-between">
        <div class="flex items-center space-x-2">
          <span class="text-lg font-bold text-gray-900">${{ product.price }}</span>
          <span v-if="product.originalPrice && product.originalPrice > product.price" class="text-sm text-gray-500 line-through">
            ${{ product.originalPrice }}
          </span>
        </div>
        <button class="btn-primary text-sm px-3 py-1">
          Add to Cart
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  product: {
    type: Object,
    required: true
  }
})
</script>
