<template>
  <div class="py-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Page Header -->
      <div class="mb-8">
        <h1 class="text-3xl font-bold text-gray-900 mb-2">All Products</h1>
        <p class="text-gray-600">Discover our complete collection of products</p>
      </div>

      <!-- Filters and Sort -->
      <div class="flex flex-col lg:flex-row gap-6 mb-8">
        <!-- Filters -->
        <div class="lg:w-1/4">
          <div class="card p-6">
            <h3 class="text-lg font-semibold text-gray-900 mb-4">Filters</h3>
            
            <!-- Category Filter -->
            <div class="mb-6">
              <h4 class="font-medium text-gray-900 mb-3">Category</h4>
              <div class="space-y-2">
                <label v-for="category in categories" :key="category.id" class="flex items-center">
                  <input 
                    type="checkbox" 
                    :value="category.id"
                    v-model="selectedCategories"
                    class="rounded border-gray-300 text-primary-600 focus:ring-primary-500"
                  />
                  <span class="ml-2 text-sm text-gray-700">{{ category.name }}</span>
                </label>
              </div>
            </div>

            <!-- Price Filter -->
            <div class="mb-6">
              <h4 class="font-medium text-gray-900 mb-3">Price Range</h4>
              <div class="space-y-2">
                <label class="flex items-center">
                  <input 
                    type="radio" 
                    name="price" 
                    value="0-50"
                    v-model="priceRange"
                    class="text-primary-600 focus:ring-primary-500"
                  />
                  <span class="ml-2 text-sm text-gray-700">Under $50</span>
                </label>
                <label class="flex items-center">
                  <input 
                    type="radio" 
                    name="price" 
                    value="50-100"
                    v-model="priceRange"
                    class="text-primary-600 focus:ring-primary-500"
                  />
                  <span class="ml-2 text-sm text-gray-700">$50 - $100</span>
                </label>
                <label class="flex items-center">
                  <input 
                    type="radio" 
                    name="price" 
                    value="100-200"
                    v-model="priceRange"
                    class="text-primary-600 focus:ring-primary-500"
                  />
                  <span class="ml-2 text-sm text-gray-700">$100 - $200</span>
                </label>
                <label class="flex items-center">
                  <input 
                    type="radio" 
                    name="price" 
                    value="200+"
                    v-model="priceRange"
                    class="text-primary-600 focus:ring-primary-500"
                  />
                  <span class="ml-2 text-sm text-gray-700">Over $200</span>
                </label>
              </div>
            </div>

            <!-- Rating Filter -->
            <div class="mb-6">
              <h4 class="font-medium text-gray-900 mb-3">Rating</h4>
              <div class="space-y-2">
                <label v-for="rating in [4, 3, 2, 1]" :key="rating" class="flex items-center">
                  <input 
                    type="checkbox" 
                    :value="rating"
                    v-model="selectedRatings"
                    class="rounded border-gray-300 text-primary-600 focus:ring-primary-500"
                  />
                  <span class="ml-2 text-sm text-gray-700">{{ rating }}+ stars</span>
                </label>
              </div>
            </div>

            <!-- Clear Filters -->
            <button 
              @click="clearFilters"
              class="w-full btn-secondary"
            >
              Clear Filters
            </button>
          </div>
        </div>

        <!-- Products Grid -->
        <div class="lg:w-3/4">
          <!-- Sort and View Options -->
          <div class="flex flex-col sm:flex-row justify-between items-center mb-6">
            <div class="flex items-center space-x-4 mb-4 sm:mb-0">
              <span class="text-sm text-gray-700">{{ filteredProducts.length }} products</span>
              <select 
                v-model="sortBy"
                class="input-field w-auto"
              >
                <option value="featured">Featured</option>
                <option value="price-low">Price: Low to High</option>
                <option value="price-high">Price: High to Low</option>
                <option value="rating">Highest Rated</option>
                <option value="newest">Newest</option>
              </select>
            </div>
            
            <div class="flex items-center space-x-2">
              <button 
                @click="viewMode = 'grid'"
                :class="viewMode === 'grid' ? 'text-primary-600' : 'text-gray-400'"
                class="p-2 hover:text-primary-600 transition-colors"
              >
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                  <path d="M5 3a2 2 0 00-2 2v2a2 2 0 002 2h2a2 2 0 002-2V5a2 2 0 00-2-2H5zM5 11a2 2 0 00-2 2v2a2 2 0 002 2h2a2 2 0 002-2v-2a2 2 0 00-2-2H5zM11 5a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V5zM11 13a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z" />
                </svg>
              </button>
              <button 
                @click="viewMode = 'list'"
                :class="viewMode === 'list' ? 'text-primary-600' : 'text-gray-400'"
                class="p-2 hover:text-primary-600 transition-colors"
              >
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M3 4a1 1 0 011-1h12a1 1 0 110 2H4a1 1 0 01-1-1zm0 4a1 1 0 011-1h12a1 1 0 110 2H4a1 1 0 01-1-1zm0 4a1 1 0 011-1h12a1 1 0 110 2H4a1 1 0 01-1-1zm0 4a1 1 0 011-1h12a1 1 0 110 2H4a1 1 0 01-1-1z" clip-rule="evenodd" />
                </svg>
              </button>
            </div>
          </div>

          <!-- Products Grid -->
          <div v-if="viewMode === 'grid'" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <ProductCard 
              v-for="product in filteredProducts" 
              :key="product.id" 
              :product="product" 
            />
          </div>

          <!-- Products List -->
          <div v-else class="space-y-4">
            <div v-for="product in filteredProducts" :key="product.id" class="card p-6">
              <div class="flex items-center space-x-6">
                <img 
                  :src="product.image" 
                  :alt="product.name"
                  class="w-24 h-24 object-cover rounded-lg"
                />
                <div class="flex-1">
                  <h3 class="text-lg font-semibold text-gray-900 mb-2">{{ product.name }}</h3>
                  <div class="flex items-center mb-2">
                    <div class="flex items-center">
                      <svg v-for="star in 5" :key="star" class="w-4 h-4" :class="star <= Math.floor(product.rating) ? 'text-yellow-400' : 'text-gray-300'" fill="currentColor" viewBox="0 0 20 20">
                        <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z" />
                      </svg>
                    </div>
                    <span class="text-sm text-gray-600 ml-1">{{ product.rating }}</span>
                    <span class="text-sm text-gray-500 ml-2">({{ product.reviews }})</span>
                  </div>
                  <p class="text-gray-600 text-sm mb-4">{{ product.description }}</p>
                </div>
                <div class="text-right">
                  <div class="flex items-center space-x-2 mb-4">
                    <span class="text-xl font-bold text-gray-900">${{ product.price }}</span>
                    <span v-if="product.originalPrice && product.originalPrice > product.price" class="text-sm text-gray-500 line-through">
                      ${{ product.originalPrice }}
                    </span>
                  </div>
                  <button class="btn-primary">
                    Add to Cart
                  </button>
                </div>
              </div>
            </div>
          </div>

          <!-- Pagination -->
          <div class="mt-12 flex justify-center">
            <nav class="flex items-center space-x-2">
              <button class="px-3 py-2 text-gray-500 hover:text-gray-700 disabled:opacity-50">
                Previous
              </button>
              <button class="px-3 py-2 bg-primary-600 text-white rounded-lg">1</button>
              <button class="px-3 py-2 text-gray-700 hover:text-gray-900">2</button>
              <button class="px-3 py-2 text-gray-700 hover:text-gray-900">3</button>
              <button class="px-3 py-2 text-gray-500 hover:text-gray-700">
                Next
              </button>
            </nav>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
// Mock data for products
const products = ref([
  {
    id: 1,
    name: 'Wireless Headphones',
    price: 129.99,
    originalPrice: 199.99,
    image: 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400&h=400&fit=crop',
    rating: 4.5,
    reviews: 128,
    category: 1,
    description: 'Premium wireless headphones with noise cancellation and 30-hour battery life.'
  },
  {
    id: 2,
    name: 'Smart Watch',
    price: 299.99,
    originalPrice: 399.99,
    image: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400&h=400&fit=crop',
    rating: 4.8,
    reviews: 89,
    category: 1,
    description: 'Advanced smartwatch with health monitoring and GPS tracking.'
  },
  {
    id: 3,
    name: 'Laptop Stand',
    price: 49.99,
    originalPrice: 79.99,
    image: 'https://images.unsplash.com/photo-1586953208448-b95a79798f07?w=400&h=400&fit=crop',
    rating: 4.2,
    reviews: 56,
    category: 1,
    description: 'Adjustable laptop stand for ergonomic workspace setup.'
  },
  {
    id: 4,
    name: 'Coffee Maker',
    price: 89.99,
    originalPrice: 129.99,
    image: 'https://images.unsplash.com/photo-1517668808822-9ebb02f2a0e6?w=400&h=400&fit=crop',
    rating: 4.6,
    reviews: 203,
    category: 3,
    description: 'Programmable coffee maker with built-in grinder and thermal carafe.'
  },
  {
    id: 5,
    name: 'Running Shoes',
    price: 89.99,
    originalPrice: 119.99,
    image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400&h=400&fit=crop',
    rating: 4.7,
    reviews: 156,
    category: 4,
    description: 'Lightweight running shoes with superior cushioning and breathable mesh.'
  },
  {
    id: 6,
    name: 'Denim Jacket',
    price: 79.99,
    originalPrice: 99.99,
    image: 'https://images.unsplash.com/photo-1576995853123-5a10305d93c0?w=400&h=400&fit=crop',
    rating: 4.3,
    reviews: 78,
    category: 2,
    description: 'Classic denim jacket with modern fit and comfortable stretch fabric.'
  }
])

const categories = ref([
  { id: 1, name: 'Electronics' },
  { id: 2, name: 'Fashion' },
  { id: 3, name: 'Home & Garden' },
  { id: 4, name: 'Sports' }
])

// Reactive filters
const selectedCategories = ref([])
const priceRange = ref('')
const selectedRatings = ref([])
const sortBy = ref('featured')
const viewMode = ref('grid')

// Computed filtered products
const filteredProducts = computed(() => {
  let filtered = [...products.value]

  // Filter by category
  if (selectedCategories.value.length > 0) {
    filtered = filtered.filter(product => selectedCategories.value.includes(product.category))
  }

  // Filter by price range
  if (priceRange.value) {
    const [min, max] = priceRange.value.split('-').map(Number)
    filtered = filtered.filter(product => {
      if (max) {
        return product.price >= min && product.price <= max
      } else {
        return product.price >= min
      }
    })
  }

  // Filter by rating
  if (selectedRatings.value.length > 0) {
    filtered = filtered.filter(product => 
      selectedRatings.value.some(rating => product.rating >= rating)
    )
  }

  // Sort products
  switch (sortBy.value) {
    case 'price-low':
      filtered.sort((a, b) => a.price - b.price)
      break
    case 'price-high':
      filtered.sort((a, b) => b.price - a.price)
      break
    case 'rating':
      filtered.sort((a, b) => b.rating - a.rating)
      break
    case 'newest':
      filtered.sort((a, b) => b.id - a.id)
      break
    default:
      // Featured - keep original order
      break
  }

  return filtered
})

// Clear all filters
const clearFilters = () => {
  selectedCategories.value = []
  priceRange.value = ''
  selectedRatings.value = []
  sortBy.value = 'featured'
}
</script>
