<script setup lang="ts">
import { computed, ref } from 'vue'

/**
 * BUSINESS DATA SOURCE
 * Source: Hair lounge isb JSON metadata
 */
const business = {
  title: "Hair lounge isb",
  category: "Beauty salon",
  categories: ["Beauty salon", "Barber shop"],
  rating: 4.9,
  reviewCount: 122,
  phone: "+92 342 6571614",
  address: "1st Floor Shop No.20, Hair lounge isb, Liberty Square Plaza, F-11 Markaz F 11 Markaz F-11, Islamabad, 44610, Pakistan",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe8lxn3oeNz5F0BnOv9lXgXyGvzMmWg_hL7JNAJ9Dtfx6IzjuE3T14ZCW6msSk4hDuFU35PcsWZ1HtREx33RUTIlGVAkA4qYq-o-3bHNcX65I2a0ZfW3nW3BfoZ8ecIawV3QB4oDlfQZm4=w408-h544-k-no",
  openHours: {
    "Monday": "10 AM–12 AM",
    "Tuesday": "10 AM–12 AM",
    "Wednesday": "10 AM–12 AM",
    "Thursday": "10 AM–12 AM",
    "Friday": "10 AM–12 AM",
    "Saturday": "10 AM–12 AM",
    "Sunday": "10 AM–12 AM"
  },
  location: {
    lat: 33.6839455,
    lng: 72.9865212
  },
  reviews: [
    {
      name: "Uswa Fatima",
      rating: 5,
      text: "Had a really lovely experience at this amazing place. The staff was so kind, humble, and welcoming. They treated me with great care and made sure I felt comfortable throughout.",
      date: "2 weeks ago",
      avatar: "https://lh3.googleusercontent.com/a/ACg8ocKFjWBDSpLy_NUlYQrAUsSRU2-ucNnnlrWn9tccHNAbkxJAAA=s120-c-rp-mo-br100"
    },
    {
      name: "Hassan Ali",
      rating: 5,
      text: "Absolutely amazing experience at Hair Lounge Special thanks to Hamza and the entire team for their patience, professionalism, and attention to detail.",
      date: "4 weeks ago",
      avatar: "https://lh3.googleusercontent.com/a/ACg8ocI0o_XTpzM4lJ94uz0O1CglJfyW0tjW69Wbgw_aWRym_T6gyAM=s120-c-rp-mo-br100"
    },
    {
      name: "Omar Sardar",
      rating: 5,
      text: "I have been coming to Salman Hair Lounge for more than a decade... Salman is exceptionally talented. Whether it's haircuts, beard grooming, hair coloring, or facials, he is truly a master of his craft.",
      date: "4 months ago",
      avatar: "https://lh3.googleusercontent.com/a-/ALV-UjX2q2rxOSstyb7eNPnTOvCYNtYq51M8ZBKAkplwMxR7sUqLOE6y=s120-c-rp-mo-br100"
    }
  ]
}

// Derived Data & Formatting
const displayDescription = "Islamabad's premier hair lounge in F-11 Markaz. With over a decade of excellence, we specialize in professional haircuts, beard grooming, hair coloring, and premium facials in a comfortable, modern environment."
const googleMapsUrl = `https://www.google.com/maps/dir/?api=1&destination=${business.location.lat},${business.location.lng}`
const today = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())

const services = [
  { title: 'Hair Styling & Cuts', description: 'Expert precision cuts tailored to your face shape and personal style.', icon: 'i-lucide-scissors' },
  { title: 'Beard Grooming', description: 'Professional beard trimming, shaping, and hot towel shaves.', icon: 'i-lucide-user' },
  { title: 'Hair Coloring', description: 'Premium color treatments from natural shades to modern trends.', icon: 'i-lucide-palette' },
  { title: 'Facial Treatments', description: 'Rejuvenating skin care and facials to keep you looking fresh.', icon: 'i-lucide-sparkles' }
]

const stats = [
  { label: 'Rating', value: business.rating, icon: 'i-lucide-star' },
  { label: 'Reviews', value: `${business.reviewCount}+`, icon: 'i-lucide-message-square' },
  { label: 'Experience', value: '10+ Yrs', icon: 'i-lucide-award' },
  { label: 'Open Late', value: 'Until 12 AM', icon: 'i-lucide-clock' }
]

// Navigation
const isMenuOpen = ref(false)
const navLinks = [
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' }
]

// SEO Metadata
useSeoMeta({
  title: `${business.title} | Premium ${business.category} in Islamabad`,
  description: displayDescription,
  ogTitle: business.title,
  ogDescription: displayDescription,
  ogImage: business.thumbnail,
  twitterCard: 'summary_large_image',
})

// MANDATORY OG Image Calls
defineOgImage('BusinessInfo.takumi', {}, {
  key: 'og',
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800
})
</script>

<template>
  <div class="min-h-screen bg-white text-neutral-900 font-sans selection:bg-amber-100 selection:text-amber-900">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-20 items-center">
          <!-- Logo -->
          <div class="flex items-center gap-2">
            <div class="w-10 h-10 bg-neutral-900 rounded-lg flex items-center justify-center text-white">
              <UIcon name="i-lucide-scissors" class="w-6 h-6" />
            </div>
            <span class="text-xl font-bold tracking-tight text-neutral-900 uppercase">Hair Lounge <span class="text-amber-600">ISB</span></span>
          </div>

          <!-- Desktop Nav -->
          <div class="hidden md:flex items-center gap-8">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-neutral-600 hover:text-neutral-900 transition-colors">
              {{ link.name }}
            </a>
            <UButton
              :to="`tel:${business.phone}`"
              color="neutral"
              variant="solid"
              class="rounded-full px-6 font-semibold bg-neutral-900 hover:bg-neutral-800 text-white"
            >
              Book Now
            </UButton>
          </div>

          <!-- Mobile Toggle -->
          <div class="md:hidden">
            <UButton
              color="neutral"
              variant="ghost"
              icon="i-lucide-menu"
              @click="isMenuOpen = !isMenuOpen"
            />
          </div>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-neutral-100 absolute w-full shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a
              v-for="link in navLinks"
              :key="link.name"
              :href="link.href"
              class="block px-3 py-4 text-base font-medium text-neutral-600 border-b border-neutral-50"
              @click="isMenuOpen = false"
            >
              {{ link.name }}
            </a>
            <div class="pt-4 px-3">
              <UButton
                :to="`tel:${business.phone}`"
                block
                color="neutral"
                class="bg-neutral-900 text-white"
              >
                Call to Book
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-50 text-amber-700 text-xs font-bold uppercase tracking-wider mb-6">
                <span class="relative flex h-2 w-2">
                  <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-amber-400 opacity-75"></span>
                  <span class="relative inline-flex rounded-full h-2 w-2 bg-amber-500"></span>
                </span>
                Open until midnight
              </div>
              <h1 class="text-5xl lg:text-7xl font-black text-neutral-900 leading-[1.1] mb-6">
                Premium Grooming <br />
                <span class="text-neutral-400 font-light italic">In the Heart of Islamabad</span>
              </h1>
              <p class="text-lg text-neutral-600 mb-10 max-w-lg leading-relaxed">
                {{ displayDescription }}
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton
                  size="xl"
                  :to="`tel:${business.phone}`"
                  class="rounded-full px-8 bg-neutral-900 hover:bg-neutral-800 text-white shadow-lg shadow-neutral-200"
                >
                  Book Appointment
                </UButton>
                <UButton
                  size="xl"
                  variant="outline"
                  color="neutral"
                  :to="googleMapsUrl"
                  target="_blank"
                  class="rounded-full px-8 border-neutral-200 hover:bg-neutral-50"
                >
                  Find Us in F-11
                </UButton>
              </div>

              <!-- Trust Badges -->
              <div class="mt-12 flex items-center gap-6">
                <div class="flex -space-x-3">
                  <img v-for="review in business.reviews" :key="review.name" :src="review.avatar" class="w-10 h-10 rounded-full border-2 border-white bg-neutral-100" :alt="review.name" />
                </div>
                <div>
                  <div class="flex items-center gap-1 text-amber-500 mb-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <p class="text-sm font-medium text-neutral-900">{{ business.rating }} Rating from {{ business.reviewCount }} Customers</p>
                </div>
              </div>
            </div>

            <div class="relative">
              <div class="absolute -top-10 -right-10 w-64 h-64 bg-amber-50 rounded-full blur-3xl opacity-50 -z-10"></div>
              <div class="absolute -bottom-10 -left-10 w-64 h-64 bg-neutral-100 rounded-full blur-3xl opacity-50 -z-10"></div>
              <div class="aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl border-8 border-white">
                <img
                  :src="business.thumbnail"
                  class="w-full h-full object-cover transform hover:scale-105 transition-transform duration-700"
                  alt="Hair lounge isb Interior"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-neutral-50 py-12 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="stat in stats" :key="stat.label" class="text-center">
              <div class="inline-flex items-center justify-center w-12 h-12 rounded-xl bg-white shadow-sm mb-4 text-amber-600">
                <UIcon :name="stat.icon" class="w-6 h-6" />
              </div>
              <p class="text-2xl font-bold text-neutral-900 mb-1">{{ stat.value }}</p>
              <p class="text-xs font-bold uppercase tracking-widest text-neutral-400">{{ stat.label }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-sm font-black uppercase tracking-[0.3em] text-amber-600 mb-4">Our Expertise</h2>
          <h3 class="text-4xl lg:text-5xl font-bold text-neutral-900 tracking-tight">Tailored Grooming Services</h3>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div
              v-for="service in services"
              :key="service.title"
              class="group p-8 bg-white border border-neutral-100 rounded-3xl hover:border-amber-200 hover:shadow-xl hover:shadow-amber-50/50 transition-all duration-300"
            >
              <div class="w-14 h-14 bg-neutral-50 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-amber-600 group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="w-8 h-8" />
              </div>
              <h4 class="text-xl font-bold text-neutral-900 mb-4">{{ service.title }}</h4>
              <p class="text-neutral-500 leading-relaxed text-sm">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-neutral-900 text-white overflow-hidden relative">
        <div class="absolute top-0 right-0 w-1/3 h-full bg-white/5 skew-x-12 transform translate-x-1/2"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <div class="aspect-square rounded-2xl overflow-hidden bg-neutral-800">
                    <img :src="business.thumbnail" class="w-full h-full object-cover opacity-80" alt="Detail 1" />
                  </div>
                  <div class="p-6 bg-amber-600 rounded-2xl text-center">
                    <p class="text-4xl font-black mb-1">10+</p>
                    <p class="text-xs uppercase font-bold tracking-widest text-amber-100">Years Experience</p>
                  </div>
                </div>
                <div class="space-y-4">
                  <div class="p-6 bg-neutral-800 rounded-2xl text-center border border-white/10">
                    <p class="text-3xl font-black mb-1 text-white">4.9/5</p>
                    <p class="text-xs uppercase font-bold tracking-widest text-neutral-400">Google Rating</p>
                  </div>
                  <div class="aspect-[3/4] rounded-2xl overflow-hidden bg-neutral-800">
                    <img :src="business.thumbnail" class="w-full h-full object-cover opacity-80" alt="Detail 2" />
                  </div>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-sm font-black uppercase tracking-[0.3em] text-amber-500 mb-6">About Hair Lounge</h2>
              <h3 class="text-4xl lg:text-5xl font-bold mb-8 leading-tight">Masters of the Craft <br />Since a Decade.</h3>
              <div class="space-y-6 text-neutral-400 text-lg leading-relaxed">
                <p>
                  Hair lounge isb is more than just a salon; it's a destination for men and women who value precision, style, and care. Our team, led by master hairstylists like Salman, brings years of international-standard expertise to Islamabad.
                </p>
                <p>
                  From the moment you walk through our doors in F-11 Markaz, we treat you with the care and professionalism you deserve. We take pride in our attention to detail, ensuring every cut, shave, and treatment is finished to perfection.
                </p>
              </div>
              <div class="mt-10 pt-10 border-t border-white/10 grid grid-cols-2 gap-8">
                <div>
                  <h5 class="text-white font-bold mb-2">Our Location</h5>
                  <p class="text-sm text-neutral-400">F-11 Markaz, Liberty Square Plaza</p>
                </div>
                <div>
                  <h5 class="text-white font-bold mb-2">Late Hours</h5>
                  <p class="text-sm text-neutral-400">Open 10 AM to 12 AM Daily</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 lg:py-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-sm font-black uppercase tracking-[0.3em] text-amber-600 mb-4">Client Feedback</h2>
          <h3 class="text-4xl lg:text-5xl font-bold text-neutral-900 tracking-tight">What Our Clients Say</h3>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-3 gap-8">
            <div
              v-for="review in business.reviews"
              :key="review.name"
              class="p-8 bg-neutral-50 rounded-3xl border border-neutral-100 flex flex-col h-full"
            >
              <div class="flex items-center gap-4 mb-6">
                <img :src="review.avatar" class="w-12 h-12 rounded-full border border-white" :alt="review.name" />
                <div>
                  <h4 class="font-bold text-neutral-900">{{ review.name }}</h4>
                  <p class="text-xs text-neutral-400 font-medium">{{ review.date }}</p>
                </div>
              </div>
              <div class="flex text-amber-500 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
              </div>
              <p class="text-neutral-600 italic leading-relaxed">"{{ review.text }}"</p>
              <div class="mt-auto pt-6 flex items-center gap-2 text-xs font-bold text-neutral-400 uppercase tracking-widest">
                <UIcon name="i-lucide-check-circle" class="w-4 h-4 text-green-500" />
                Verified Customer
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours Section -->
      <section id="location" class="py-24 lg:py-32 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[2.5rem] shadow-xl overflow-hidden border border-neutral-200">
            <div class="grid lg:grid-cols-5">
              <div class="lg:col-span-2 p-10 lg:p-16">
                <h3 class="text-3xl font-bold text-neutral-900 mb-8">Visit Us</h3>

                <div class="space-y-8">
                  <div class="flex gap-4">
                    <div class="w-10 h-10 rounded-full bg-amber-50 flex items-center justify-center text-amber-600 flex-shrink-0">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <div>
                      <p class="font-bold text-neutral-900 mb-1">Location</p>
                      <p class="text-sm text-neutral-600 leading-relaxed">{{ business.address }}</p>
                      <a :href="googleMapsUrl" target="_blank" class="text-amber-600 text-sm font-bold mt-2 inline-block hover:underline">Get Directions</a>
                    </div>
                  </div>

                  <div class="flex gap-4">
                    <div class="w-10 h-10 rounded-full bg-amber-50 flex items-center justify-center text-amber-600 flex-shrink-0">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <p class="font-bold text-neutral-900 mb-1">Phone</p>
                      <p class="text-sm text-neutral-600">{{ business.phone }}</p>
                      <p class="text-xs text-neutral-400 mt-1 italic">Best to call before coming</p>
                    </div>
                  </div>

                  <div class="pt-6">
                    <h4 class="font-bold text-neutral-900 mb-4 flex items-center gap-2">
                      <UIcon name="i-lucide-clock" class="w-5 h-5 text-amber-600" />
                      Opening Hours
                    </h4>
                    <div class="space-y-3">
                      <div
                        v-for="(hours, day) in business.openHours"
                        :key="day"
                        class="flex justify-between text-sm py-1 border-b border-neutral-50"
                        :class="day === today ? 'font-bold text-neutral-900' : 'text-neutral-500'"
                      >
                        <span>{{ day }}</span>
                        <span class="flex items-center gap-2">
                          {{ hours }}
                          <span v-if="day === today" class="w-1.5 h-1.5 bg-green-500 rounded-full"></span>
                        </span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Visual -->
              <div class="lg:col-span-3 bg-neutral-200 h-96 lg:h-full relative group">
                <a :href="googleMapsUrl" target="_blank" class="block w-full h-full">
                  <div class="absolute inset-0 bg-neutral-900/10 group-hover:bg-neutral-900/0 transition-colors z-10"></div>
                  <img
                    src="https://images.unsplash.com/photo-1524666643752-b381eb00effb?auto=format&fit=crop&q=80&w=1200&h=800"
                    class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-500"
                    alt="Map Preview"
                  />
                  <div class="absolute inset-0 flex items-center justify-center z-20">
                    <div class="bg-white p-4 rounded-2xl shadow-2xl flex items-center gap-4 transform group-hover:scale-110 transition-transform">
                      <div class="w-10 h-10 bg-neutral-900 rounded-xl flex items-center justify-center text-white">
                        <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                      </div>
                      <div class="pr-4">
                        <p class="font-black text-neutral-900 text-sm">Hair Lounge ISB</p>
                        <p class="text-xs text-neutral-500 uppercase tracking-widest font-bold">Open in Google Maps</p>
                      </div>
                    </div>
                  </div>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Section -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-amber-600 rounded-[3rem] p-12 lg:p-20 text-center text-white relative overflow-hidden shadow-2xl shadow-amber-200">
            <div class="absolute top-0 left-0 w-64 h-64 bg-white/10 rounded-full -translate-x-1/2 -translate-y-1/2 blur-3xl"></div>
            <div class="relative z-10">
              <h2 class="text-4xl lg:text-6xl font-black mb-8 leading-tight">Ready for a New Look?</h2>
              <p class="text-amber-100 text-xl mb-12 max-w-2xl mx-auto font-medium">
                Book your appointment now and experience the finest grooming in Islamabad. We are open until midnight for your convenience.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center">
                <UButton
                  size="xl"
                  :to="`tel:${business.phone}`"
                  class="rounded-full px-12 bg-white text-amber-600 hover:bg-neutral-50 font-black text-lg h-16 shadow-lg"
                >
                  Call {{ business.phone }}
                </UButton>
                <UButton
                  size="xl"
                  variant="outline"
                  class="rounded-full px-12 border-amber-400 text-white hover:bg-amber-500 font-bold h-16"
                >
                  View Services
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-neutral-100 pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="w-8 h-8 bg-neutral-900 rounded-lg flex items-center justify-center text-white">
                <UIcon name="i-lucide-scissors" class="w-5 h-5" />
              </div>
              <span class="text-lg font-bold tracking-tight text-neutral-900 uppercase">Hair Lounge <span class="text-amber-600">ISB</span></span>
            </div>
            <p class="text-neutral-500 max-w-sm mb-8 leading-relaxed">
              Serving Islamabad since 2014 with premium grooming, hair styling, and skin care services. Your satisfaction is our masterpiece.
            </p>
            <div class="flex gap-4">
              <UButton v-for="i in 4" :key="i" color="neutral" variant="ghost" class="text-neutral-400 hover:text-amber-600 p-0" />
            </div>
          </div>

          <div>
            <h4 class="font-black text-neutral-900 uppercase tracking-widest text-xs mb-8">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="text-sm text-neutral-500 hover:text-neutral-900 transition-colors">{{ link.name }}</a>
              </li>
              <li><a href="#" class="text-sm text-neutral-500 hover:text-neutral-900 transition-colors">Book Online</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-black text-neutral-900 uppercase tracking-widest text-xs mb-8">Contact Info</h4>
            <ul class="space-y-4 text-sm text-neutral-500">
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-amber-600 flex-shrink-0" />
                {{ business.address }}
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-phone" class="w-5 h-5 text-amber-600 flex-shrink-0" />
                {{ business.phone }}
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-clock" class="w-5 h-5 text-amber-600 flex-shrink-0" />
                10:00 AM — 12:00 AM (Daily)
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-100 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-xs text-neutral-400 font-medium">
            &copy; {{ new Date().getFullYear() }} Hair lounge isb. All rights reserved.
          </p>
          <div class="flex gap-6 text-xs text-neutral-400 font-medium">
            <a href="#" class="hover:text-neutral-900">Privacy Policy</a>
            <a href="#" class="hover:text-neutral-900">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom rounded corner values to ensure modern aesthetics */
.rounded-3xl {
  border-radius: 1.5rem;
}

.rounded-\[2\.5rem\] {
  border-radius: 2.5rem;
}

.rounded-\[3rem\] {
  border-radius: 3rem;
}
</style>
