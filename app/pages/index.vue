<script setup lang="ts">
import { ref, onMounted, computed } from 'vue'

// --- OG Images Setup (MANDATORY) ---
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// --- Business Data State ---
const business = ref<Record<string, any> | null>(null)
const isLoading = ref(true)
const loadError = ref(false)

const fetchBusiness = async () => {
  isLoading.value = true
  loadError.value = false
  try {
    business.value = await $fetch('/api/info.json')
  } catch (error) {
    console.error('Unable to load business information', error)
    loadError.value = true
  } finally {
    isLoading.value = false
  }
}

onMounted(fetchBusiness)

// --- Derived Data ---
const businessName = computed(() => business.value?.title || 'Business')
const description = computed(() => business.value?.description || 'Professional beauty salon and barber services in Islamabad.')
const address = computed(() => business.value?.address || 'Islamabad, Pakistan')

// SEO
useHead({
  title: businessName,
})

useSeoMeta({
  title: `${businessName.value} - ${business.value?.category || 'Beauty Salon'}`,
  description: description,
  ogTitle: businessName,
  ogDescription: description,
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900">
    <!-- Loading State -->
    <div v-if="isLoading" class="flex min-h-screen items-center justify-center">
      <div class="flex flex-col items-center gap-4">
        <UIcon name="i-lucide-loader-circle" class="size-10 animate-spin text-gray-400" />
        <p class="text-gray-500 font-medium">Loading your experience...</p>
      </div>
    </div>

    <!-- Error State -->
    <div v-else-if="loadError" class="flex min-h-screen items-center justify-center p-4">
      <div class="max-w-md text-center">
        <UIcon name="i-lucide-alert-triangle" class="size-12 text-red-500 mx-auto mb-4" />
        <h2 class="text-xl font-bold mb-2">Something went wrong</h2>
        <p class="text-gray-600 mb-6">We couldn't load the business information. Please try again.</p>
        <UButton label="Retry" @click="fetchBusiness" color="black" />
      </div>
    </div>

    <!-- Main Content -->
    <div v-else-if="business">
      <!-- Navbar -->
      <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/80 backdrop-blur-md">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
          <div class="font-bold text-lg tracking-tight">{{ businessName }}</div>
          <nav class="hidden md:flex gap-6 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-black">About</a>
            <a href="#reviews" class="hover:text-black">Reviews</a>
            <a href="#contact" class="hover:text-black">Contact</a>
          </nav>
          <UButton label="Call Now" :to="`tel:${business.value.phone}`" color="black" size="sm" />
        </div>
      </header>

      <!-- Hero -->
      <section class="py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div>
            <div class="inline-flex items-center gap-2 rounded-full bg-gray-100 px-3 py-1 text-xs font-semibold uppercase tracking-wider text-gray-600 mb-6">
              <UIcon name="i-lucide-star" class="text-amber-400" />
              {{ business.value.review_rating }} Rating ({{ business.value.review_count }} Reviews)
            </div>
            <h1 class="text-5xl lg:text-6xl font-extrabold tracking-tight mb-6 leading-tight">{{ businessName }}</h1>
            <p class="text-lg text-gray-600 mb-8 max-w-lg">{{ business.value.category }} providing premium grooming services in the heart of Islamabad.</p>
            <div class="flex gap-4">
              <UButton label="Get Directions" :to="business.value.link" color="black" size="lg" />
            </div>
          </div>
          <div class="relative">
            <img 
              v-if="business.value.thumbnail" 
              :src="business.value.thumbnail" 
              alt="Business hero" 
              class="w-full h-auto rounded-3xl shadow-2xl object-cover aspect-[4/3]"
            />
            <div v-else class="w-full h-64 bg-gray-100 rounded-3xl flex items-center justify-center">
              <UIcon name="i-lucide-image" class="size-16 text-gray-300" />
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 bg-gray-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div>
              <h2 class="text-3xl font-bold mb-6">Welcome to {{ businessName }}</h2>
              <p class="text-gray-600 leading-relaxed">Located in the vibrant Liberty Square Plaza, we provide professional hair and beauty services to help you look your best. Our team of experienced stylists is dedicated to providing excellence with every visit.</p>
              <div class="mt-8 flex flex-wrap gap-4">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="text-gray-400" />
                  <span class="text-sm">{{ business.value.complete_address.borough }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="text-gray-400" />
                  <span class="text-sm">{{ business.value.phone }}</span>
                </div>
              </div>
            </div>
            <div class="h-64 lg:h-96 bg-gray-200 rounded-3xl overflow-hidden">
               <div class="w-full h-full bg-gray-200 flex items-center justify-center text-gray-400">
                  Professional Grooming Services
               </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12 text-center">Customer Testimonials</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in business.value.user_reviews.slice(0, 3)" :key="review.review_id" class="border border-gray-100 p-6 rounded-2xl bg-white shadow-sm">
              <div class="flex items-center gap-1 mb-4">
                <UIcon v-for="n in 5" :key="n" name="i-lucide-star" :class="n <= review.Rating ? 'text-amber-400' : 'text-gray-200'" class="size-4" />
              </div>
              <p class="text-gray-600 text-sm italic mb-4 leading-relaxed">"{{ review.Description.substring(0, 150) }}..."</p>
              <div class="flex items-center gap-3">
                <img :src="review.ProfilePicture" alt="Reviewer" class="size-10 rounded-full bg-gray-100" />
                <span class="font-semibold text-sm">{{ review.Name }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact / Footer -->
      <footer id="contact" class="bg-gray-900 text-gray-400 py-16">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid md:grid-cols-3 gap-12">
          <div>
            <h3 class="text-white font-bold text-lg mb-4">{{ businessName }}</h3>
            <p class="text-sm leading-relaxed">{{ address }}</p>
          </div>
          <div>
            <h3 class="text-white font-bold text-lg mb-4">Opening Hours</h3>
            <div class="text-sm space-y-1">
               <p v-for="(hours, day) in business.value.open_hours" :key="day">{{ day }}: {{ hours[0] }}</p>
            </div>
          </div>
          <div>
             <h3 class="text-white font-bold text-lg mb-4">Connect</h3>
             <UButton label="Call Now" :to="`tel:${business.value.phone}`" color="white" variant="ghost" class="px-0" icon="i-lucide-phone" />
          </div>
        </div>
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 mt-12 pt-8 border-t border-gray-800 text-xs">
          &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
        </div>
      </footer>
    </div>
  </div>
</template>
