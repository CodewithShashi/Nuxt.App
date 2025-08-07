<template>
  <div class="py-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Page Header -->
      <div class="mb-8">
        <h1 class="text-3xl font-bold text-gray-900 mb-2">Shopping Cart</h1>
        <p class="text-gray-600">{{ cartItems.length }} items in your cart</p>
      </div>

      <div v-if="cartItems.length === 0" class="text-center py-12">
        <div class="w-24 h-24 mx-auto mb-6 bg-gray-100 rounded-full flex items-center justify-center">
          <svg class="w-12 h-12 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4m0 0L7 13m0 0l-2.5 5M7 13l2.5 5m6-5v6a2 2 0 01-2 2H9a2 2 0 01-2-2v-6m6 0V9a2 2 0 00-2-2H9a2 2 0 00-2 2v4.01" />
          </svg>
        </div>
        <h2 class="text-2xl font-semibold text-gray-900 mb-4">Your cart is empty</h2>
        <p class="text-gray-600 mb-8">Looks like you haven't added any items to your cart yet.</p>
        <NuxtLink to="/products" class="btn-primary">
          Start Shopping
        </NuxtLink>
      </div>

      <div v-else class="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <!-- Cart Items -->
        <div class="lg:col-span-2">
          <div class="card">
            <div class="p-6 border-b border-gray-200">
              <h2 class="text-lg font-semibold text-gray-900">Cart Items</h2>
            </div>
            <div class="divide-y divide-gray-200">
              <div v-for="item in cartItems" :key="item.id" class="p-6">
                <div class="flex items-center space-x-4">
                  <img 
                    :src="item.image" 
                    :alt="item.name"
                    class="w-20 h-20 object-cover rounded-lg"
                  />
                  <div class="flex-1">
                    <h3 class="font-semibold text-gray-900 mb-1">{{ item.name }}</h3>
                    <p class="text-sm text-gray-600 mb-2">{{ item.description }}</p>
                    <div class="flex items-center justify-between">
                      <div class="flex items-center space-x-4">
                        <div class="flex items-center border border-gray-300 rounded-lg">
                          <button 
                            @click="updateQuantity(item.id, item.quantity - 1)"
                            :disabled="item.quantity <= 1"
                            class="px-3 py-1 text-gray-600 hover:text-gray-900 disabled:opacity-50"
                          >
                            -
                          </button>
                          <span class="px-4 py-1 text-gray-900">{{ item.quantity }}</span>
                          <button 
                            @click="updateQuantity(item.id, item.quantity + 1)"
                            class="px-3 py-1 text-gray-600 hover:text-gray-900"
                          >
                            +
                          </button>
                        </div>
                        <button 
                          @click="removeFromCart(item.id)"
                          class="text-red-600 hover:text-red-800 text-sm"
                        >
                          Remove
                        </button>
                      </div>
                      <div class="text-right">
                        <div class="flex items-center space-x-2">
                          <span class="text-lg font-bold text-gray-900">${{ (item.price * item.quantity).toFixed(2) }}</span>
                          <span v-if="item.originalPrice && item.originalPrice > item.price" class="text-sm text-gray-500 line-through">
                            ${{ (item.originalPrice * item.quantity).toFixed(2) }}
                          </span>
                        </div>
                        <span class="text-sm text-gray-600">${{ item.price }} each</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Order Summary -->
        <div class="lg:col-span-1">
          <div class="card p-6">
            <h2 class="text-lg font-semibold text-gray-900 mb-6">Order Summary</h2>
            
            <div class="space-y-4 mb-6">
              <div class="flex justify-between">
                <span class="text-gray-600">Subtotal ({{ totalItems }} items)</span>
                <span class="font-medium">${{ subtotal.toFixed(2) }}</span>
              </div>
              <div class="flex justify-between">
                <span class="text-gray-600">Shipping</span>
                <span class="font-medium">{{ shippingCost === 0 ? 'Free' : `$${shippingCost.toFixed(2)}` }}</span>
              </div>
              <div class="flex justify-between">
                <span class="text-gray-600">Tax</span>
                <span class="font-medium">${{ tax.toFixed(2) }}</span>
              </div>
              <div v-if="discount > 0" class="flex justify-between text-green-600">
                <span>Discount</span>
                <span>-${{ discount.toFixed(2) }}</span>
              </div>
              <div class="border-t border-gray-200 pt-4">
                <div class="flex justify-between text-lg font-bold">
                  <span>Total</span>
                  <span>${{ total.toFixed(2) }}</span>
                </div>
              </div>
            </div>

            <!-- Promo Code -->
            <div class="mb-6">
              <div class="flex space-x-2">
                <input 
                  v-model="promoCode"
                  type="text" 
                  placeholder="Promo code"
                  class="input-field flex-1"
                />
                <button 
                  @click="applyPromoCode"
                  class="btn-secondary whitespace-nowrap"
                >
                  Apply
                </button>
              </div>
              <p v-if="promoMessage" class="text-sm mt-2" :class="promoMessage.includes('Invalid') ? 'text-red-600' : 'text-green-600'">
                {{ promoMessage }}
              </p>
            </div>

            <!-- Checkout Button -->
            <button 
              @click="proceedToCheckout"
              class="w-full btn-primary text-lg py-3"
            >
              Proceed to Checkout
            </button>

            <!-- Continue Shopping -->
            <div class="mt-4 text-center">
              <NuxtLink to="/products" class="text-primary-600 hover:text-primary-700 text-sm">
                Continue Shopping
              </NuxtLink>
            </div>
          </div>

          <!-- Shipping Info -->
          <div class="card p-6 mt-6">
            <h3 class="font-semibold text-gray-900 mb-4">Shipping Information</h3>
            <div class="space-y-3 text-sm text-gray-600">
              <div class="flex items-center">
                <svg class="w-5 h-5 text-green-500 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                </svg>
                Free shipping on orders over $50
              </div>
              <div class="flex items-center">
                <svg class="w-5 h-5 text-green-500 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                </svg>
                Fast delivery within 2-3 business days
              </div>
              <div class="flex items-center">
                <svg class="w-5 h-5 text-green-500 mr-2" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                </svg>
                30-day return policy
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
// Mock cart data
const cartItems = ref([
  {
    id: 1,
    name: 'Wireless Headphones',
    price: 129.99,
    originalPrice: 199.99,
    image: 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400&h=400&fit=crop',
    quantity: 1,
    description: 'Premium wireless headphones with noise cancellation'
  },
  {
    id: 2,
    name: 'Smart Watch',
    price: 299.99,
    originalPrice: 399.99,
    image: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400&h=400&fit=crop',
    quantity: 2,
    description: 'Advanced smartwatch with health monitoring'
  }
])

const promoCode = ref('')
const promoMessage = ref('')
const appliedDiscount = ref(0)

// Computed values
const subtotal = computed(() => {
  return cartItems.value.reduce((sum, item) => {
    return sum + (item.price * item.quantity)
  }, 0)
})

const totalItems = computed(() => {
  return cartItems.value.reduce((sum, item) => sum + item.quantity, 0)
})

const shippingCost = computed(() => {
  return subtotal.value >= 50 ? 0 : 9.99
})

const tax = computed(() => {
  return subtotal.value * 0.08 // 8% tax
})

const discount = computed(() => {
  return appliedDiscount.value
})

const total = computed(() => {
  return subtotal.value + shippingCost.value + tax.value - discount.value
})

// Methods
const updateQuantity = (itemId, newQuantity) => {
  if (newQuantity < 1) return
  
  const item = cartItems.value.find(item => item.id === itemId)
  if (item) {
    item.quantity = newQuantity
  }
}

const removeFromCart = (itemId) => {
  const index = cartItems.value.findIndex(item => item.id === itemId)
  if (index > -1) {
    cartItems.value.splice(index, 1)
  }
}

const applyPromoCode = () => {
  if (!promoCode.value) {
    promoMessage.value = 'Please enter a promo code'
    return
  }

  const validCodes = {
    'SAVE10': 0.1,
    'SAVE20': 0.2,
    'FREESHIP': 0
  }

  if (validCodes[promoCode.value]) {
    if (promoCode.value === 'FREESHIP') {
      appliedDiscount.value = shippingCost.value
      promoMessage.value = 'Free shipping applied!'
    } else {
      appliedDiscount.value = subtotal.value * validCodes[promoCode.value]
      promoMessage.value = `${promoCode.value} applied!`
    }
  } else {
    promoMessage.value = 'Invalid promo code'
    appliedDiscount.value = 0
  }
}

const proceedToCheckout = () => {
  // In a real app, this would redirect to checkout
  alert('Proceeding to checkout...')
}
</script>
