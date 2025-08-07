<template>
  <div class="py-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Page Header -->
      <div class="mb-12 text-center">
        <h1 class="text-4xl font-bold text-gray-900 mb-4">About ShopNuxt</h1>
        <p class="text-xl text-gray-600 max-w-3xl mx-auto">
          Your trusted destination for quality products and exceptional shopping experiences
        </p>
      </div>

      <!-- Mission Section -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 mb-16">
        <div>
          <h2 class="text-3xl font-bold text-gray-900 mb-6">Our Mission</h2>
          <p class="text-lg text-gray-700 mb-6">
            At ShopNuxt, we believe that shopping should be more than just a transaction. 
            It should be an experience that brings joy, convenience, and value to your life.
          </p>
          <p class="text-lg text-gray-700 mb-6">
            We curate the finest selection of products from trusted brands, ensuring that 
            every item in our collection meets our high standards for quality and value.
          </p>
          <p class="text-lg text-gray-700">
            Our commitment to customer satisfaction drives everything we do, from our 
            carefully designed website to our exceptional customer service.
          </p>
        </div>
        <div class="bg-gradient-to-br from-primary-100 to-primary-200 rounded-lg p-8">
          <div class="text-center">
            <div class="w-24 h-24 bg-primary-600 rounded-full flex items-center justify-center mx-auto mb-6">
              <svg class="w-12 h-12 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <h3 class="text-2xl font-bold text-gray-900 mb-4">Quality Guaranteed</h3>
            <p class="text-gray-700">
              Every product is carefully selected and tested to ensure the highest quality standards.
            </p>
          </div>
        </div>
      </div>

      <!-- Values Section -->
      <div class="mb-16">
        <h2 class="text-3xl font-bold text-gray-900 mb-12 text-center">Our Values</h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="card p-6 text-center">
            <div class="w-16 h-16 bg-primary-100 rounded-lg flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-primary-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />
              </svg>
            </div>
            <h3 class="text-xl font-semibold text-gray-900 mb-2">Customer First</h3>
            <p class="text-gray-600">
              Your satisfaction is our top priority. We're here to help you find exactly what you need.
            </p>
          </div>
          
          <div class="card p-6 text-center">
            <div class="w-16 h-16 bg-green-100 rounded-lg flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4" />
              </svg>
            </div>
            <h3 class="text-xl font-semibold text-gray-900 mb-2">Fast Delivery</h3>
            <p class="text-gray-600">
              Quick and reliable shipping to get your products to you when you need them.
            </p>
          </div>
          
          <div class="card p-6 text-center">
            <div class="w-16 h-16 bg-yellow-100 rounded-lg flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-yellow-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <h3 class="text-xl font-semibold text-gray-900 mb-2">Quality Assured</h3>
            <p class="text-gray-600">
              Every product meets our rigorous quality standards before reaching your door.
            </p>
          </div>
        </div>
      </div>

      <!-- Stats Section -->
      <div class="bg-gray-50 rounded-lg p-8 mb-16">
        <h2 class="text-3xl font-bold text-gray-900 mb-8 text-center">Our Numbers</h2>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center">
            <div class="text-3xl font-bold text-primary-600 mb-2">10K+</div>
            <div class="text-gray-600">Happy Customers</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-primary-600 mb-2">500+</div>
            <div class="text-gray-600">Products</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-primary-600 mb-2">24/7</div>
            <div class="text-gray-600">Support</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-primary-600 mb-2">99%</div>
            <div class="text-gray-600">Satisfaction</div>
          </div>
        </div>
      </div>

      <!-- Team Section -->
      <div class="mb-16">
        <h2 class="text-3xl font-bold text-gray-900 mb-12 text-center">Meet Our Team</h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="card p-6 text-center">
            <div class="w-24 h-24 bg-gray-200 rounded-full mx-auto mb-4"></div>
            <h3 class="text-xl font-semibold text-gray-900 mb-2">Sarah Johnson</h3>
            <p class="text-primary-600 mb-2">Founder & CEO</p>
            <p class="text-gray-600 text-sm">
              Passionate about creating exceptional shopping experiences for our customers.
            </p>
          </div>
          
          <div class="card p-6 text-center">
            <div class="w-24 h-24 bg-gray-200 rounded-full mx-auto mb-4"></div>
            <h3 class="text-xl font-semibold text-gray-900 mb-2">Mike Chen</h3>
            <p class="text-primary-600 mb-2">Head of Operations</p>
            <p class="text-gray-600 text-sm">
              Ensuring smooth operations and excellent customer service every day.
            </p>
          </div>
          
          <div class="card p-6 text-center">
            <div class="w-24 h-24 bg-gray-200 rounded-full mx-auto mb-4"></div>
            <h3 class="text-xl font-semibold text-gray-900 mb-2">Emily Davis</h3>
            <p class="text-primary-600 mb-2">Customer Success</p>
            <p class="text-gray-600 text-sm">
              Dedicated to making sure every customer has an amazing experience.
            </p>
          </div>
        </div>
      </div>

      <!-- CTA Section -->
      <div class="bg-primary-600 rounded-lg p-8 text-center text-white">
        <h2 class="text-3xl font-bold mb-4">Ready to Start Shopping?</h2>
        <p class="text-xl mb-6 text-primary-100">
          Discover our amazing collection of products today!
        </p>
        <NuxtLink to="/products" class="btn-secondary text-lg px-8 py-3">
          Browse Products
        </NuxtLink>
      </div>
    </div>
  </div>
</template>
