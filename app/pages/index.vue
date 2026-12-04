<script setup lang="ts">
import { ref } from 'vue'

const business = {
  title: "Bitana's Salon",
  category: "Beauty Salon",
  description: "A premier beauty salon in Bahria Enclave, Islamabad, offering luxurious spa treatments, expert massages, professional manicures, pedicures, facials, and personalized beauty care in a relaxing and hygienic ambiance.",
  phone: "+92 333 9950513",
  address: "Shop No 2, Embassy Gardens Plaza, 2 Service Rd N, Sector C1 Bahria Enclave, Islamabad, 44000, Pakistan",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcmiYu44UKcl7qZdbLthkUyWxcGbZmQpszr1kYOAeymRg70Uc3kWo2koSvbq6oRyKxe6cYUIiyOVtSZKXpmi8qcSuqDsc6C8j02drnOg2JPeFv-24HApWZx9iUempKgtqK2AkfonHzJPzhl=w408-h544-k-no",
  review_count: 457,
  review_rating: 4.8,
  google_maps_link: "https://www.google.com/maps/place/Bitana%27s+Salon/data=!4m7!3m6!1s0x38dfe9e5e8a1ef05:0xae1319e3121e8e9a!8m2!3d33.6819668!4d73.2190673!16s%2Fg%2F11tjhpf4hx!19sChIJBe-h6OXp3zgRmo4eEuMZE64?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  open_hours: {
    Monday: "Closed",
    Tuesday: "10:30 AM–7:30 PM",
    Wednesday: "10:30 AM–7:30 PM",
    Thursday: "10:30 AM–7:30 PM",
    Friday: "10:30 AM–7:30 PM",
    Saturday: "10:30 AM–7:30 PM",
    Sunday: "10:30 AM–7:30 PM"
  },
  services: [
    {
      name: "Full-Body Massage",
      description: "Luxurious, deeply relaxing massages performed in a soothing ambiance with expert care.",
      icon: "i-lucide-sparkles"
    },
    {
      name: "Manicure & Pedicure",
      description: "Immaculate nail care, cuticle treatments, and pampering hand and foot therapy.",
      icon: "i-lucide-hand"
    },
    {
      name: "Professional Facials",
      description: "Advanced skin treatments and whitening facials tailored to restore natural radiance.",
      icon: "i-lucide-flower-2"
    },
    {
      name: "Precision Eyebrow Shaping",
      description: "Meticulous eyebrow grooming and shaping tailored precisely to your facial symmetry.",
      icon: "i-lucide-eye"
    }
  ],
  reviews: [
    {
      Name: "MARIYA AHSAN",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXjCcpSckmBKVI10VYjDnX6RR8dd3HOgEephPd3Ca0wiWg1gIy4=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "One of the best salons I’ve visited in Islamabad! I went with my friends for a full-body massage, manicure, and pedicure, and we had an absolutely wonderful experience. The staff was extremely professional, respectful, and welcoming.",
      When: "2 weeks ago"
    },
    {
      Name: "Maryam Liaqat",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWmbUHCocWZnvJgGv680xGEbUF3_8k0KqZvHBvpI2qlWPe243K8=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a very pleasant experience. The service was professional, well organized, and carried out with great attention to detail. The soothing background music added a relaxing touch to the ambience.",
      When: "1 month ago"
    },
    {
      Name: "asma majid",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLgb2eX4SrEF2-5IegFkIlBioFwD8MPPR8twEsMZvUHRcd_LgE=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Bitana’s Salon is amazing! The staff is extremely professional, welcoming, and attentive. The overall atmosphere is clean, comfortable, and relaxing.",
      When: "2 weeks ago"
    },
    {
      Name: "Saiqa Ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLHU3u729H04XLnfCBAlGphQDnJicwTnaF8KE3ooGiMjJ-aMA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Had a wonderful, luxurious experience at the salon. The manicure and pedicure were carried out with great care. Highly recommended for anyone looking for a little luxury and self-care!",
      When: "1 month ago"
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: business.description,
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: business.description,
  ogImage: business.thumbnail
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

const mobileMenuOpen = ref(false)
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
      <!-- Navigation Header -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <span class="text-2xl font-serif font-bold tracking-tight text-gray-900">
              {{ business.title }}
            </span>
            <span class="hidden sm:inline-block px-2.5 py-0.5 text-xs font-medium bg-rose-50 text-rose-700 rounded-full border border-rose-100">
              {{ business.category }}
            </span>
          </div>

          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-rose-600 transition-colors">About</a>
            <a href="#services" class="hover:text-rose-600 transition-colors">Services</a>
            <a href="#highlights" class="hover:text-rose-600 transition-colors">Why Us</a>
            <a href="#reviews" class="hover:text-rose-600 transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-rose-600 transition-colors">Hours & Location</a>
          </nav>

          <div class="hidden md:flex items-center gap-4">
            <UButton
              :to="`tel:${business.phone}`"
              color="black"
              variant="solid"
              icon="i-lucide-phone"
              size="md"
              class="rounded-full px-5 font-medium shadow-sm hover:bg-gray-800 transition-all"
            >
              Call Now
            </UButton>
          </div>

          <!-- Mobile menu button -->
          <div class="flex md:hidden">
            <UButton
              variant="ghost"
              color="gray"
              :icon="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'"
              aria-label="Toggle Menu"
              @click="mobileMenuOpen = !mobileMenuOpen"
            />
          </div>
        </div>

        <!-- Mobile Navigation Drawer -->
        <div v-if="mobileMenuOpen" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
          <a
            href="#about"
            class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600"
            @click="mobileMenuOpen = false"
          >
            About
          </a>
          <a
            href="#services"
            class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600"
            @click="mobileMenuOpen = false"
          >
            Services
          </a>
          <a
            href="#highlights"
            class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600"
            @click="mobileMenuOpen = false"
          >
            Why Us
          </a>
          <a
            href="#reviews"
            class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600"
            @click="mobileMenuOpen = false"
          >
            Reviews
          </a>
          <a
            href="#hours"
            class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600"
            @click="mobileMenuOpen = false"
          >
            Hours & Location
          </a>
          <div class="pt-2">
            <UButton
              :to="`tel:${business.phone}`"
              color="black"
              block
              icon="i-lucide-phone"
              size="lg"
              class="rounded-xl"
            >
              Call {{ business.phone }}
            </UButton>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-rose-50/50 via-white to-white py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-100/70 text-rose-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-amber-500" />
                <span>{{ business.review_rating }} Rating ({{ business.review_count }}+ Google Reviews)</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-gray-900 tracking-tight leading-[1.15]">
                Elevate Your Beauty & <span class="text-rose-700 italic">Wellbeing</span>
              </h1>
              
              <p class="text-lg sm:text-xl text-gray-600 font-normal max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                {{ business.description }}
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton
                  :to="`tel:${business.phone}`"
                  color="black"
                  size="xl"
                  icon="i-lucide-phone-call"
                  class="w-full sm:w-auto px-8 py-4 rounded-full font-medium shadow-md hover:bg-gray-800 transition-all"
                >
                  Book Appointment Now
                </UButton>
                <UButton
                  :to="business.google_maps_link"
                  target="_blank"
                  color="white"
                  variant="outline"
                  size="xl"
                  icon="i-lucide-map-pin"
                  class="w-full sm:w-auto px-8 py-4 rounded-full font-medium border-gray-300 text-gray-700 hover:bg-gray-50 transition-all"
                >
                  Get Directions
                </UButton>
              </div>

              <div class="pt-4 border-t border-gray-100 flex items-center justify-center lg:justify-start gap-8 text-sm text-gray-500 font-medium">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-shield-check" class="w-5 h-5 text-rose-600" />
                  <span>Professional Staff</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-heart" class="w-5 h-5 text-rose-600" />
                  <span>Relaxing Ambiance</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-tr from-rose-200 to-amber-100 rounded-3xl blur-xl opacity-50 -z-10"></div>
                <img
                  :src="business.thumbnail"
                  :alt="business.title"
                  class="w-full h-[460px] sm:h-[520px] object-cover rounded-2xl shadow-2xl border border-white/80"
                  loading="eager"
                />
                <div class="absolute -bottom-6 -left-6 bg-white/95 backdrop-blur-md p-4 rounded-2xl shadow-xl border border-gray-100 hidden sm:flex items-center gap-4">
                  <div class="w-12 h-12 rounded-full bg-rose-50 flex items-center justify-center text-rose-600 font-bold text-lg">
                    4.8
                  </div>
                  <div>
                    <div class="flex items-center gap-1 text-amber-500">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                    </div>
                    <p class="text-xs text-gray-500 mt-0.5">Based on {{ business.review_count }} trusted reviews</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section id="highlights" class="py-12 bg-gray-50 border-y border-gray-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
                <UIcon name="i-lucide-star" class="w-5 h-5" />
              </div>
              <div class="text-2xl font-bold text-gray-900">{{ business.review_rating }} / 5.0</div>
              <p class="text-xs text-gray-500 mt-1">Google Rating Score</p>
            </div>
            <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
                <UIcon name="i-lucide-users" class="w-5 h-5" />
              </div>
              <div class="text-2xl font-bold text-gray-900">{{ business.review_count }}+</div>
              <p class="text-xs text-gray-500 mt-1">Satisfied Clients</p>
            </div>
            <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
                <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
              </div>
              <div class="text-2xl font-bold text-gray-900">Premium</div>
              <p class="text-xs text-gray-500 mt-1">Beauty Care Products</p>
            </div>
            <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
              </div>
              <div class="text-2xl font-bold text-gray-900">Islamabad</div>
              <p class="text-xs text-gray-500 mt-1">Bahria Enclave Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-rose-600">About Our Salon</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
                Your Sanctuary for Luxury & Self-Care in Islamabad
              </h2>
              <p class="text-gray-600 leading-relaxed">
                Located in Embassy Gardens Plaza, Sector C1 Bahria Enclave, {{ business.title }} is dedicated to providing an exceptional beauty and wellness experience. We pride ourselves on maintaining the highest standards of hygiene, professional care, and personal privacy.
              </p>
              <p class="text-gray-600 leading-relaxed">
                Whether you are looking to unwind with a full-body massage, refresh your look with precision eyebrow shaping, or pamper yourself with a professional manicure and pedicure, our expert team ensures every visit is truly memorable and rejuvenating.
              </p>
              <div class="pt-2 flex items-center gap-6">
                <div>
                  <h4 class="font-bold text-gray-900 text-lg">Hygienic & Clean</h4>
                  <p class="text-sm text-gray-500">Immaculate environment for your peace of mind.</p>
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-lg">Expert Care</h4>
                  <p class="text-sm text-gray-500">Trained professionals attentive to your needs.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="bg-rose-50 rounded-2xl p-6 text-center border border-rose-100 flex flex-col items-center justify-center h-64">
                    <UIcon name="i-lucide-flower-2" class="w-10 h-10 text-rose-600 mb-3" />
                    <h3 class="font-serif font-bold text-gray-900 text-lg">Relaxing Ambience</h3>
                    <p class="text-xs text-gray-500 mt-2">Soothing music and calm atmosphere.</p>
                  </div>
                  <div class="bg-gray-50 rounded-2xl p-6 text-center border border-gray-100 flex flex-col items-center justify-center h-48">
                    <UIcon name="i-lucide-sparkles" class="w-8 h-8 text-rose-600 mb-2" />
                    <h4 class="font-bold text-gray-900">Personal Privacy</h4>
                    <p class="text-xs text-gray-500 mt-1">Respectful space for you and friends.</p>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="bg-gray-50 rounded-2xl p-6 text-center border border-gray-100 flex flex-col items-center justify-center h-48">
                    <UIcon name="i-lucide-hand" class="w-8 h-8 text-rose-600 mb-2" />
                    <h4 class="font-bold text-gray-900">Nail Therapy</h4>
                    <p class="text-xs text-gray-500 mt-1">Immaculate manicures & pedicures.</p>
                  </div>
                  <div class="bg-rose-900 text-white rounded-2xl p-6 text-center flex flex-col items-center justify-center h-64 shadow-lg">
                    <UIcon name="i-lucide-heart" class="w-10 h-10 text-rose-300 mb-3" />
                    <h3 class="font-serif font-bold text-white text-lg">Client Focused</h3>
                    <p class="text-xs text-rose-200 mt-2">Dedicated attention to detail and satisfaction.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold uppercase tracking-wider text-rose-600">Our Services</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
              Curated Treatments for Your Beauty & Relaxation
            </h2>
            <p class="text-gray-600">
              Discover our signature offerings designed to rejuvenate your senses and enhance your natural glow.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="service in business.services"
              :key="service.name"
              class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md hover:border-rose-200 transition-all flex flex-col justify-between group"
            >
              <div>
                <div class="w-12 h-12 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600 mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors">
                  <UIcon :name="service.icon" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-serif font-bold text-gray-900 mb-3">
                  {{ service.name }}
                </h3>
                <p class="text-gray-600 text-sm leading-relaxed">
                  {{ service.description }}
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-gray-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-rose-700 uppercase tracking-wide">Available Daily</span>
                <UButton
                  :to="`tel:${business.phone}`"
                  color="gray"
                  variant="ghost"
                  size="xs"
                  icon="i-lucide-arrow-right"
                  class="text-gray-900 hover:text-rose-600"
                >
                  Book
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews / Testimonials -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4 max-w-xl">
              <span class="text-xs font-semibold uppercase tracking-wider text-rose-600">Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
                Loved by Our Clients
              </h2>
              <p class="text-gray-600">
                Read authentic experiences shared by clients who visited our salon in Islamabad.
              </p>
            </div>
            <div class="flex items-center gap-4 bg-gray-50 px-6 py-4 rounded-2xl border border-gray-100">
              <div class="text-3xl font-serif font-bold text-gray-900">4.8</div>
              <div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                </div>
                <p class="text-xs text-gray-500 mt-0.5">Overall rating from {{ business.review_count }} reviews</p>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="review in business.reviews"
              :key="review.Name"
              class="bg-gray-50 rounded-2xl p-8 border border-gray-100 flex flex-col justify-between shadow-sm"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      :src="review.ProfilePicture"
                      :alt="review.Name"
                      class="w-12 h-12 rounded-full object-cover border border-gray-200"
                      loading="lazy"
                    />
                    <div>
                      <h4 class="font-bold text-gray-900">{{ review.Name }}</h4>
                      <p class="text-xs text-gray-500">{{ review.When }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500 bg-white px-3 py-1 rounded-full shadow-xs border border-gray-100">
                    <UIcon name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                    <span class="text-xs font-bold text-gray-900">{{ review.Rating }}.0</span>
                  </div>
                </div>
                <p class="text-gray-700 text-sm leading-relaxed italic">
                  "{{ review.Description }}"
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-gray-200/60 flex items-center justify-between text-xs text-gray-400">
                <span>Verified Google Review</span>
                <span class="font-medium text-rose-600">Bitana's Salon</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold uppercase tracking-wider text-rose-600">Visit Us</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
              Hours & Location
            </h2>
            <p class="text-gray-600">
              Plan your visit to our salon in Bahria Enclave, Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <!-- Opening Hours Card -->
            <div class="lg:col-span-6 bg-white rounded-2xl p-8 border border-gray-100 shadow-sm flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-3 mb-6">
                  <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <h3 class="text-xl font-serif font-bold text-gray-900">Opening Hours</h3>
                </div>

                <div class="space-y-3">
                  <div
                    v-for="(hours, day) in business.open_hours"
                    :key="day"
                    class="flex items-center justify-between py-2.5 border-b border-gray-100 text-sm"
                  >
                    <span class="font-medium text-gray-900">{{ day }}</span>
                    <span :class="hours === 'Closed' ? 'text-rose-600 font-medium' : 'text-gray-600'">
                      {{ hours }}
                    </span>
                  </div>
                </div>
              </div>

              <div class="pt-6 mt-6 border-t border-gray-100">
                <p class="text-xs text-gray-500">Timezone: Asia/Karachi (Local Islamabad Time)</p>
              </div>
            </div>

            <!-- Location & Contact Card -->
            <div class="lg:col-span-6 bg-white rounded-2xl p-8 border border-gray-100 shadow-sm flex flex-col justify-between">
              <div class="space-y-6">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <h3 class="text-xl font-serif font-bold text-gray-900">Our Location</h3>
                </div>

                <div class="space-y-4 text-sm text-gray-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-navigation" class="w-5 h-5 text-rose-600 shrink-0 mt-0.5" />
                    <p class="leading-relaxed font-medium text-gray-900">
                      {{ business.address }}
                    </p>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="w-5 h-5 text-rose-600 shrink-0" />
                    <a :href="`tel:${business.phone}`" class="text-gray-900 font-bold hover:text-rose-600 transition-colors">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="p-4 bg-rose-50/60 rounded-xl border border-rose-100 space-y-2">
                  <h4 class="font-bold text-rose-900 text-sm">Planning a visit?</h4>
                  <p class="text-xs text-rose-700 leading-relaxed">
                    We recommend booking your appointment in advance to secure your preferred time with our expert stylists and therapists.
                  </p>
                </div>
              </div>

              <div class="pt-6 mt-6 border-t border-gray-100 flex flex-col sm:flex-row gap-4">
                <UButton
                  :to="business.google_maps_link"
                  target="_blank"
                  color="black"
                  block
                  icon="i-lucide-map"
                  size="lg"
                  class="rounded-xl font-medium"
                >
                  Get Directions
                </UButton>
                <UButton
                  :to="`tel:${business.phone}`"
                  color="white"
                  variant="outline"
                  block
                  icon="i-lucide-phone-call"
                  size="lg"
                  class="rounded-xl font-medium border-gray-300 text-gray-700 hover:bg-gray-50"
                >
                  Call Salon
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-gray-900 text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
            <div class="space-y-4">
              <h3 class="text-xl font-serif font-bold text-white tracking-wide">{{ business.title }}</h3>
              <p class="text-gray-400 text-sm leading-relaxed">
                {{ business.description }}
              </p>
            </div>

            <div class="space-y-4">
              <h4 class="font-bold text-white text-sm uppercase tracking-wider">Quick Links</h4>
              <ul class="space-y-2.5 text-sm text-gray-400">
                <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
                <li><a href="#highlights" class="hover:text-white transition-colors">Why Choose Us</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
                <li><a href="#hours" class="hover:text-white transition-colors">Hours & Location</a></li>
              </ul>
            </div>

            <div class="space-y-4">
              <h4 class="font-bold text-white text-sm uppercase tracking-wider">Contact Info</h4>
              <div class="space-y-2.5 text-sm text-gray-400">
                <p>{{ business.address }}</p>
                <p>
                  <a :href="`tel:${business.phone}`" class="hover:text-white transition-colors font-semibold text-white">
                    {{ business.phone }}
                  </a>
                </p>
              </div>
            </div>

            <div class="space-y-4">
              <h4 class="font-bold text-white text-sm uppercase tracking-wider">Book Your Visit</h4>
              <p class="text-gray-400 text-sm">Experience luxurious beauty care today.</p>
              <UButton
                :to="`tel:${business.phone}`"
                color="white"
                size="md"
                icon="i-lucide-phone-call"
                class="rounded-full px-6 text-gray-900 font-medium hover:bg-gray-100"
              >
                Call Now
              </UButton>
            </div>
          </div>

          <div class="pt-8 border-t border-gray-800 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
            <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
            <p>Powered by Nuxt & Tailwind CSS</p>
          </div>
        </div>
      </footer>
    </div>
  </UApp>
</template>
