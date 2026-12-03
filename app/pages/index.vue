<script setup lang="ts">
const business = {
  name: "Hair lounge isb",
  category: "Beauty salon & Barber shop",
  address: "1st Floor Shop No.20, Liberty Square Plaza, F-11 Markaz, Islamabad, 44610, Pakistan",
  phone: "+92 342 6571614",
  rating: 4.9,
  review_count: 122,
  hours: {
    Friday: "10 AM–12 AM",
    Monday: "10 AM–12 AM",
    Saturday: "10 AM–12 AM",
    Sunday: "10 AM–12 AM",
    Thursday: "10 AM–12 AM",
    Tuesday: "10 AM–12 AM",
    Wednesday: "10 AM–12 AM",
  },
  reviews: [
    { name: "Uswa Fatima", rating: 5, text: "Had a really lovely experience at this amazing place. The staff was so kind, humble, and welcoming.", date: "2 weeks ago" },
    { name: "Hassan Ali", rating: 5, text: "Absolutely amazing experience at Hair Lounge. Special thanks to Hamza and the team for their patience and professionalism.", date: "4 weeks ago" },
    { name: "Omar Sardar", rating: 5, text: "I have been coming to Salman Hair Lounge for more than a decade. The experience has been nothing short of five stars every single time.", date: "4 months ago" },
  ],
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe8lxn3oeNz5F0BnOv9lXgXyGvzMmWg_hL7JNAJ9Dtfx6IzjuE3T14ZCW6msSk4hDuFU35PcsWZ1HtREx33RUTIlGVAkA4qYq-o-3bHNcX65I2a0ZfW3nW3BfoZ8ecIawV3QB4oDlfQZm4=w408-h544-k-no"
}

useSeoMeta({
  title: `${business.name} | ${business.category}`,
  description: `Premium beauty salon and barber shop in Islamabad. Experience top-quality grooming, haircuts, and facials at Hair lounge isb. Rated ${business.rating} stars.`,
  ogTitle: business.name,
  ogDescription: `Visit ${business.name} for professional grooming and salon services.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})

const scrollToContact = () => {
  document.getElementById('contact')?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900">
      <!-- Header -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-200">
        <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
          <div class="text-2xl font-bold tracking-tight text-gray-900">{{ business.name }}</div>
          <div class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-gray-900">About</a>
            <a href="#reviews" class="hover:text-gray-900">Reviews</a>
            <a href="#contact" class="hover:text-gray-900">Contact</a>
          </div>
          <UButton label="Book Now" @click="scrollToContact" color="black" variant="solid" />
        </nav>
      </header>

      <!-- Hero -->
      <main class="max-w-7xl mx-auto px-6 py-16 md:py-24">
        <section class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-gray-100 rounded-full text-xs font-semibold text-gray-700 mb-6">
              <UIcon name="i-heroicons-star-solid" class="text-yellow-500" />
              {{ business.rating }} Rating ({{ business.review_count }} Reviews)
            </div>
            <h1 class="text-5xl md:text-7xl font-extrabold tracking-tighter text-gray-900 mb-6">
              Expert Grooming in Islamabad
            </h1>
            <p class="text-lg text-gray-600 mb-10 leading-relaxed max-w-lg">
              Experience unparalleled service and professional care. From precision haircuts to rejuvenating facials, our team is dedicated to your look and comfort.
            </p>
            <div class="flex gap-4">
              <UButton label="Call Now" :to="`tel:${business.phone}`" color="black" variant="solid" size="lg" />
              <UButton label="Get Directions" to="https://maps.app.goo.gl/3w6Gg2a96rW2n1t57" color="white" variant="outline" size="lg" />
            </div>
          </div>
          <div class="relative">
            <img :src="business.thumbnail" alt="Hair Lounge Interior" class="rounded-2xl shadow-xl w-full h-[500px] object-cover" />
          </div>
        </section>

        <!-- About -->
        <section id="about" class="py-24 border-t border-gray-200 mt-24">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="bg-gray-50 p-8 rounded-2xl border border-gray-100">
              <h2 class="text-3xl font-bold mb-6">Your Personal Style Destination</h2>
              <p class="text-gray-600 mb-4">Located in the heart of Islamabad at F-11 Markaz, Hair Lounge is your go-to destination for elite grooming services. With over a decade of consistent service, we pride ourselves on perfection.</p>
              <p class="text-gray-600">Our team of experienced stylists provides personalized treatments including haircuts, beard grooming, coloring, and facials in a professional, relaxing environment.</p>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="bg-gray-900 text-white p-6 rounded-2xl">
                <UIcon name="i-heroicons-scissors" class="text-3xl mb-4" />
                <h3 class="font-bold mb-2">Expert Cuts</h3>
                <p class="text-sm opacity-80">Precision hair styling for every look.</p>
              </div>
              <div class="bg-gray-100 p-6 rounded-2xl">
                <UIcon name="i-heroicons-face-smile" class="text-3xl mb-4 text-gray-900" />
                <h3 class="font-bold mb-2">Skincare</h3>
                <p class="text-sm text-gray-600">Rejuvenating facials for men and women.</p>
              </div>
            </div>
          </div>
        </section>

        <!-- Reviews -->
        <section id="reviews" class="py-24 border-t border-gray-200">
          <h2 class="text-3xl font-bold text-center mb-16">Customer Voices</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="review in business.reviews" :key="review.name" class="p-8 bg-gray-50 rounded-2xl border border-gray-100">
              <div class="flex gap-1 mb-4">
                <UIcon name="i-heroicons-star-solid" v-for="i in 5" :key="i" class="text-yellow-500" />
              </div>
              <p class="text-gray-700 italic mb-6">"{{ review.text }}"</p>
              <div class="font-semibold text-gray-900">{{ review.name }}</div>
              <div class="text-xs text-gray-500">{{ review.date }}</div>
            </div>
          </div>
        </section>

        <!-- Contact/Footer -->
        <section id="contact" class="py-24 border-t border-gray-200 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-4xl font-bold mb-8">Visit Us</h2>
            <div class="space-y-4 text-gray-600">
              <p class="flex items-start gap-3">
                <UIcon name="i-heroicons-map-pin" class="text-xl mt-1" /> {{ business.address }}
              </p>
              <p class="flex items-center gap-3">
                <UIcon name="i-heroicons-phone" class="text-xl" /> <a :href="`tel:${business.phone}`" class="hover:text-black">{{ business.phone }}</a>
              </p>
            </div>
          </div>
          <div class="bg-gray-900 text-white p-8 rounded-2xl">
            <h3 class="text-xl font-bold mb-6">Opening Hours</h3>
            <div class="grid grid-cols-2 gap-x-4 gap-y-2 text-sm text-gray-300">
              <template v-for="(hours, day) in business.hours" :key="day">
                <span>{{ day }}</span>
                <span class="text-white">{{ hours }}</span>
              </template>
            </div>
          </div>
        </section>
      </main>

      <footer class="py-12 border-t border-gray-200 text-center text-sm text-gray-500">
        &copy; {{ new Date().getFullYear() }} {{ business.name }}. All rights reserved.
      </footer>
    </div>
  </UApp>
</template>
