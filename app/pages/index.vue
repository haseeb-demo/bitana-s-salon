<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  definePageMeta, 
  useSchemaOrg, 
  defineLocalBusiness,
  defineWebSite,
  defineWebPage
} from '#imports'

/**
 * 1. CONFIGURATION & DATA FETCHING
 */
definePageMeta({
  colorMode: 'light'
})

// Data source: Prefer runtime API, fallback to embedded for SSR initial state consistency
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Helper
const b = computed(() => liveData.value)

/**
 * 2. DATA NORMALIZATION HELPERS
 */
function cleanStr(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNum(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const businessName = computed(() => cleanStr(b.value?.title) || "Bitana's Salon")
const phoneNumber = computed(() => cleanStr(b.value?.phone))
const address = computed(() => cleanStr(b.value?.address))
const rating = computed(() => safeNum(b.value?.review_rating))
const reviewCount = computed(() => safeNum(b.value?.review_count))

/**
 * 3. SEO & META
 */
const seoTitle = computed(() => {
  const city = b.value?.complete_address?.city || 'Islamabad'
  return `${businessName.value} | Premium Beauty Salon in ${city}`
})

const seoDesc = computed(() => {
  return `Experience premium beauty and wellness at ${businessName.value} in Bahria Enclave, Islamabad. Specializing in massages, facials, manicures, and pedicures with a focus on hygiene and professional care.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc,
})

// Mandatory OG Image Declarations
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Schema.org
useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phoneNumber.value,
    url: b.value?.link,
    image: b.value?.thumbnail,
    priceRange: '$$',
    aggregateRating: rating.value ? {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

/**
 * 4. UI STATE & LOGIC
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  // Determine today's day safely in client
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  
  // Use business timezone if available
  if (b.value?.timezone) {
    try {
      const formatter = new Intl.DateTimeFormat('en-US', { 
        weekday: 'long', 
        timeZone: b.value.timezone 
      })
      todayDay.value = formatter.format(now)
    } catch (e) {
      todayDay.value = days[now.getDay()]
    }
  } else {
    todayDay.value = days[now.getDay()]
  }
})

// Navigation Links
const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Hours', to: '#hours' },
  { label: 'Location', to: '#location' },
]

// Services synthesized from reviews and category
const services = [
  { title: 'Full Body Massage', icon: 'i-lucide-sparkles', desc: 'Relaxing and therapeutic body treatments to soothe your senses.' },
  { title: 'Manicure & Pedicure', icon: 'i-lucide-hand', desc: 'Professional nail care with meticulous attention to detail.' },
  { title: 'Whitening Facials', icon: 'i-lucide-smile', desc: 'Skin treatments designed for a radiant and healthy glow.' },
  { title: 'Eyebrow Shaping', icon: 'i-lucide-scissors', desc: 'Expert threading and shaping for a perfectly framed look.' },
  { title: 'Professional Grooming', icon: 'i-lucide-crown', desc: 'Tailored beauty services delivered by an expert team.' },
  { title: 'Wellness & Spa', icon: 'i-lucide-flower-2', desc: 'A clean and comfortable atmosphere for total relaxation.' },
]

/**
 * 5. CONTACT FORM LOGIC
 */
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitForm = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:bitanasalon@gmail.com?subject=${subject}&body=${body}`
  
  // Using window location to trigger email app
  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }
}

// Map Logic
const googleMapsUrl = computed(() => {
  const lat = safeNum(b.value?.latitude)
  const lng = safeNum(b.value?.longitude || b.value?.longtitude)
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_KEY&q=${lat},${lng}` // Generic fallback/placeholder logic handled by iframe presence
  }
  return ''
})

const directionsUrl = computed(() => {
  const lat = safeNum(b.value?.latitude)
  const lng = safeNum(b.value?.longitude || b.value?.longtitude)
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  if (address.value) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address.value)}`
  return ''
})

/**
 * 6. BRAND THEMING
 */
const brandStyles = {
  '--brand': '#9f1239',      // rose-800
  '--brand-dark': '#881337', // rose-900
  '--brand-soft': '#fff1f2', // rose-50
  '--brand-ink': '#4c0519',  // rose-950
}
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 selection:bg-rose-100 selection:text-rose-900" :style="brandStyles">
    
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:text-(--brand-ink) focus:shadow-lg focus:ring-2 focus:ring-(--brand) focus:outline-hidden">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/80 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <!-- Logo -->
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand)">
            {{ link.label }}
          </a>
          <UButton 
            v-if="phoneNumber"
            :to="`tel:${phoneNumber}`"
            size="sm"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-sm"
          >
            Call to Book
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          class="inline-flex items-center justify-center rounded-md p-2 text-slate-500 hover:bg-slate-100 hover:text-slate-600 focus:outline-hidden md:hidden"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-1 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-1 opacity-0"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-16 z-40 border-b border-slate-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a 
              v-for="link in navLinks" 
              :key="link.to" 
              :href="link.to" 
              class="rounded-lg px-4 py-3 text-base font-medium text-slate-900 hover:bg-slate-50"
              @click="isMenuOpen = false"
            >
              {{ link.label }}
            </a>
            <div class="pt-2">
              <UButton 
                v-if="phoneNumber"
                :to="`tel:${phoneNumber}`"
                block
                size="lg"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white"
              >
                Call Now
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-7 xl:col-span-6">
              <UBadge 
                v-if="b?.category" 
                variant="subtle" 
                class="mb-6 bg-(--brand-soft) text-(--brand-ink) border-(--brand-ink)/10 px-3 py-1 text-sm font-semibold tracking-wide uppercase"
              >
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl lg:text-5xl xl:text-6xl text-balance">
                Elevate Your Beauty at <span class="text-(--brand)">{{ businessName }}</span>
              </h1>
              <p class="mt-6 text-lg text-slate-600 max-w-2xl text-pretty leading-relaxed">
                Step into a world of luxury and relaxation in the heart of Bahria Enclave, Islamabad. Our professional team is dedicated to providing meticulous beauty care in a serene, hygienic environment.
              </p>
              
              <div class="mt-10 flex flex-wrap gap-4">
                <UButton 
                  v-if="phoneNumber"
                  :to="`tel:${phoneNumber}`"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 font-bold shadow-md shadow-rose-200/50"
                >
                  Book Appointment
                </UButton>
                <UButton 
                  href="#services"
                  size="xl"
                  variant="outline"
                  class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8"
                >
                  View Services
                </UButton>
              </div>

              <!-- Trust signals -->
              <div v-if="rating" class="mt-10 flex items-center gap-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <p class="text-sm font-medium text-slate-500">
                  <span class="text-slate-900 font-bold">{{ rating }}</span> / 5 rating from over {{ reviewCount }} clients
                </p>
              </div>
            </div>

            <div class="mt-16 lg:mt-0 lg:col-span-5 xl:col-span-6">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/5 overflow-hidden rounded-2xl bg-slate-100 shadow-2xl lg:aspect-square">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    :alt="businessName"
                    class="h-full w-full object-cover"
                    fetchpriority="high"
                    loading="eager"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="flex h-full w-full items-center justify-center bg-linear-to-br from-(--brand-soft) to-rose-100">
                    <UIcon name="i-lucide-flower-2" class="size-24 text-(--brand-ink)/20" />
                  </div>
                </div>
                <!-- Floating badge -->
                <div class="absolute -bottom-6 -left-6 hidden sm:block rounded-2xl bg-white p-6 shadow-xl border border-slate-50">
                  <div class="flex items-center gap-4">
                    <div class="rounded-full bg-green-50 p-3">
                      <UIcon name="i-lucide-shield-check" class="size-6 text-green-600" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-900">Certified Professional</p>
                      <p class="text-xs text-slate-500">Hygiene First Approach</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-16">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Our Commitment to Your Comfort</h2>
              <p class="mt-6 text-lg text-slate-600 leading-relaxed text-pretty">
                At {{ businessName }}, we believe that beauty is an experience, not just a service. Our salon in Bahria Enclave is designed to be a sanctuary where hygiene, quality, and customer satisfaction come first.
              </p>
              <p class="mt-4 text-lg text-slate-600 leading-relaxed text-pretty">
                From our soothing background music to our highly trained staff like Laila, Urba, and Khadija, every detail is orchestrated to ensure you leave feeling pampered and revitalized.
              </p>
              
              <ul class="mt-8 space-y-4">
                <li v-for="item in ['Strict Hygiene Protocols', 'Relaxing Ambience', 'Detail-Oriented Professionals', 'Premium Products']" :key="item" class="flex items-center gap-3">
                  <div class="flex-none rounded-full bg-green-100 p-1">
                    <UIcon name="i-lucide-check" class="size-4 text-green-600" />
                  </div>
                  <span class="text-slate-700 font-medium">{{ item }}</span>
                </li>
              </ul>
            </div>
            
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="aspect-square rounded-2xl bg-white shadow-sm overflow-hidden flex items-center justify-center border border-slate-100 p-8">
                   <div class="text-center">
                     <p class="text-4xl font-bold text-(--brand)">4.8</p>
                     <p class="text-xs font-semibold text-slate-500 uppercase tracking-widest mt-1">Average Rating</p>
                   </div>
                </div>
                <div class="aspect-video rounded-2xl bg-rose-100 overflow-hidden relative">
                   <img src="https://images.unsplash.com/photo-1560750588-73207b1ef5b8?q=80&w=800&auto=format&fit=crop" alt="Spa environment" class="h-full w-full object-cover opacity-60 mix-blend-multiply" loading="lazy" />
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="aspect-video rounded-2xl bg-(--brand-ink) overflow-hidden relative">
                   <img src="https://images.unsplash.com/photo-1540555700478-4be289fbecef?q=80&w=800&auto=format&fit=crop" alt="Self care" class="h-full w-full object-cover opacity-40 mix-blend-overlay" loading="lazy" />
                </div>
                <div class="aspect-square rounded-2xl bg-white shadow-sm overflow-hidden flex items-center justify-center border border-slate-100 p-8">
                  <div class="text-center">
                     <p class="text-4xl font-bold text-slate-900">450+</p>
                     <p class="text-xs font-semibold text-slate-500 uppercase tracking-widest mt-1">Happy Clients</p>
                   </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-24 scroll-mt-16">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Luxury Services Tailored for You</h2>
          <p class="mt-4 text-lg text-slate-600 max-w-2xl mx-auto">
            Discover our range of professional beauty and wellness treatments designed to pamper you from head to toe.
          </p>

          <div class="mt-16 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="svc in services" :key="svc.title" class="group relative bg-white p-8 rounded-2xl border border-slate-100 shadow-xs transition-all hover:shadow-md hover:-translate-y-1">
              <div class="inline-flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="svc.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ svc.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ svc.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-16">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">What Our Clients Say</h2>
              <p class="mt-4 text-lg text-slate-600">
                Join hundreds of satisfied customers who trust {{ businessName }} for their beauty needs.
              </p>
            </div>
            <div class="flex items-center gap-6">
              <div class="text-center">
                <p class="text-4xl font-black text-slate-900">{{ rating }}</p>
                <div class="flex text-amber-400 mt-1">
                   <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div class="h-12 w-px bg-slate-200"></div>
              <div>
                <p class="text-sm font-bold text-slate-900">{{ reviewCount }} Reviews</p>
                <p class="text-xs text-slate-500">Verified Client Feedback</p>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in safeArr(b?.user_reviews).slice(0, 6)" :key="review.review_id" class="flex flex-col bg-white p-8 rounded-2xl border border-slate-100 shadow-xs h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name || 'Anonymous Client' }}</p>
                  <div class="flex text-amber-400 mt-0.5">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <blockquote class="flex-grow">
                <p class="text-slate-600 leading-relaxed italic line-clamp-6">
                  "{{ review.text_original || review.Description || 'Excellent service!' }}"
                </p>
              </blockquote>
              <p class="mt-6 text-xs font-medium text-slate-400">{{ review.When }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS & LOCATION -->
      <section class="py-24 overflow-hidden scroll-mt-16">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-start">
            
            <!-- HOURS -->
            <div id="hours" class="scroll-mt-24">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Plan Your Visit</h2>
              <p class="mt-4 text-lg text-slate-600 mb-10">We are ready to welcome you at our Bahria Enclave location.</p>
              
              <div class="overflow-hidden rounded-2xl border border-slate-100 bg-white shadow-sm">
                <div class="bg-slate-50 p-6 border-b border-slate-100 flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                    <span class="font-bold text-slate-900">Opening Hours</span>
                  </div>
                  <UBadge v-if="todayDay" color="green" variant="subtle" class="font-bold">Today: {{ todayDay }}</UBadge>
                </div>
                <div class="p-6">
                  <div class="space-y-4">
                    <div v-for="(hours, day) in b?.open_hours" :key="day" 
                         class="flex justify-between items-center py-1 transition-all"
                         :class="{ 'font-bold text-(--brand-ink)': todayDay === day }">
                      <span class="text-sm uppercase tracking-wider">{{ day }}</span>
                      <span class="text-sm font-medium">
                        {{ Array.isArray(hours) ? hours[0] : (hours === 'Closed' ? 'Closed' : hours) }}
                      </span>
                    </div>
                  </div>
                  <div class="mt-8 pt-8 border-t border-slate-50">
                    <p class="text-xs text-slate-400 text-center uppercase tracking-widest">Appointments highly recommended</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- CONTACT / LOCATION -->
            <div id="location" class="mt-16 lg:mt-0 scroll-mt-24">
               <h2 class="text-3xl font-bold tracking-tight text-slate-900">Find Us</h2>
               <p class="mt-4 text-lg text-slate-600 mb-10">{{ address || 'Sector C1 Bahria Enclave, Islamabad' }}</p>
               
               <div class="aspect-square md:aspect-video rounded-2xl bg-slate-100 shadow-md border border-slate-200 overflow-hidden relative">
                  <!-- FALLBACK MAP VIEW -->
                  <div class="absolute inset-0 flex flex-col items-center justify-center p-8 text-center bg-linear-to-b from-slate-50 to-slate-100">
                    <UIcon name="i-lucide-map-pin" class="size-12 text-(--brand) mb-4" />
                    <p class="font-bold text-slate-900">{{ address }}</p>
                    <UButton 
                      v-if="directionsUrl"
                      :href="directionsUrl" 
                      target="_blank" 
                      variant="solid" 
                      class="mt-6 bg-(--brand) hover:bg-(--brand-dark) text-white"
                      icon="i-lucide-external-link"
                    >
                      Get Directions
                    </UButton>
                  </div>
                  <!-- Iframe could be placed here if key existed, using cleaner fallback for production safety -->
               </div>

               <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-6">
                 <div class="p-6 rounded-2xl bg-white border border-slate-100 shadow-xs flex items-center gap-4">
                   <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center flex-none">
                     <UIcon name="i-lucide-phone" class="size-5" />
                   </div>
                   <div>
                     <p class="text-xs font-semibold text-slate-500 uppercase tracking-tighter">Phone</p>
                     <p class="font-bold text-slate-900">{{ phoneNumber || '+92 333 9950513' }}</p>
                   </div>
                 </div>
                 <div class="p-6 rounded-2xl bg-white border border-slate-100 shadow-xs flex items-center gap-4">
                   <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center flex-none">
                     <UIcon name="i-lucide-map" class="size-5" />
                   </div>
                   <div>
                     <p class="text-xs font-semibold text-slate-500 uppercase tracking-tighter">Region</p>
                     <p class="font-bold text-slate-900">Bahria Enclave, Islamabad</p>
                   </div>
                 </div>
               </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT FORM SECTION -->
      <section id="contact" class="py-24 bg-(--brand-ink) text-white scroll-mt-16">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-24 items-center">
            <div class="mb-16 lg:mb-0">
              <h2 class="text-4xl font-bold tracking-tight text-white sm:text-5xl">Send us an Enquiry</h2>
              <p class="mt-6 text-lg text-rose-100 leading-relaxed text-pretty">
                Have questions about our services or want to book a special session? Reach out to us, and our team will be happy to assist you.
              </p>
              
              <div class="mt-12 space-y-8">
                <div class="flex items-start gap-6">
                  <div class="flex-none rounded-2xl bg-white/10 p-4 border border-white/10">
                    <UIcon name="i-lucide-mail" class="size-6 text-rose-300" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold">Email Us</h4>
                    <p class="text-rose-200">bitanasalon@gmail.com</p>
                  </div>
                </div>
                <div class="flex items-start gap-6">
                  <div class="flex-none rounded-2xl bg-white/10 p-4 border border-white/10">
                    <UIcon name="i-lucide-message-circle" class="size-6 text-rose-300" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold">WhatsApp</h4>
                    <p class="text-rose-200">+92 333 9950513</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 lg:p-10 shadow-2xl text-slate-900">
              <h3 class="text-2xl font-bold mb-6">Contact Form</h3>
              <form @submit.prevent="submitForm" class="space-y-4">
                <div class="grid sm:grid-cols-2 gap-4">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-semibold text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden"
                      placeholder="Enter your name"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-semibold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden"
                      placeholder="your@email.com"
                    />
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden"
                    placeholder="+92 XXX XXXXXXX"
                  />
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-semibold text-slate-700">Your Message *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden resize-none"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>
                
                <!-- Honeypot -->
                <div class="sr-only" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold"
                    :loading="formStatus === 'sending'"
                  >
                    Open Email Application
                  </UButton>
                  <p class="mt-4 text-xs text-center text-slate-400">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="mt-4 rounded-xl bg-green-50 p-4 text-sm font-medium text-green-700">
                  Your email app should have opened. If it did not, contact us directly at bitanasalon@gmail.com.
                </div>
                <div v-if="formStatus === 'error'" aria-live="polite" class="mt-4 rounded-xl bg-red-50 p-4 text-sm font-medium text-red-700">
                  Please fill in all required fields correctly.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-20">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16 pb-16 border-b border-slate-900">
          <div>
            <h4 class="text-white text-xl font-bold mb-6">{{ businessName }}</h4>
            <p class="text-sm leading-relaxed mb-6">
              Premium beauty and wellness sanctuary in Bahria Enclave, Islamabad. Professional care, hygiene, and relaxation in every visit.
            </p>
            <div v-if="rating" class="flex items-center gap-2">
               <span class="text-sm font-bold text-white">{{ rating }}</span>
               <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
               </div>
               <span class="text-xs">({{ reviewCount }} Reviews)</span>
            </div>
          </div>
          
          <div>
            <h5 class="text-white font-bold mb-6 uppercase tracking-wider text-xs">Quick Links</h5>
            <ul class="space-y-3">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-sm hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h5 class="text-white font-bold mb-6 uppercase tracking-wider text-xs">Contact Details</h5>
            <ul class="space-y-3 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) mt-0.5" />
                <span>{{ address || 'Bahria Enclave, Islamabad' }}</span>
              </li>
              <li class="flex items-center gap-3" v-if="phoneNumber">
                <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                <a :href="`tel:${phoneNumber}`" class="hover:text-white transition-colors">{{ phoneNumber }}</a>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-mail" class="size-4 text-(--brand)" />
                <a href="mailto:bitanasalon@gmail.com" class="hover:text-white transition-colors">bitanasalon@gmail.com</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h5 class="text-white font-bold mb-6 uppercase tracking-wider text-xs">Hours Summary</h5>
            <div class="space-y-1 text-sm">
              <p class="flex justify-between"><span>Tue - Sun</span> <span>10:30 AM - 7:30 PM</span></p>
              <p class="flex justify-between text-rose-400"><span>Monday</span> <span>Closed</span></p>
            </div>
            <UButton 
              v-if="directionsUrl"
              :href="directionsUrl"
              variant="outline"
              block
              class="mt-6 border-slate-800 text-slate-300 hover:bg-slate-900"
              icon="i-lucide-map"
            >
              Get Directions
            </UButton>
          </div>
        </div>
        
        <div class="flex flex-col md:flex-row justify-between items-center gap-6 text-xs font-medium">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span>Clean & Comfortable Experience</span>
            <span>Hygiene Guaranteed</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="fixed bottom-0 inset-x-0 z-50 md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="bg-white border-t border-slate-200 p-3 shadow-2xl flex gap-3">
        <UButton 
          v-if="phoneNumber"
          :to="`tel:${phoneNumber}`"
          block
          size="lg"
          class="bg-(--brand) text-white font-bold grow"
          icon="i-lucide-phone"
        >
          Call
        </UButton>
        <UButton 
          v-if="directionsUrl"
          :href="directionsUrl"
          target="_blank"
          block
          variant="outline"
          size="lg"
          class="border-slate-200 text-slate-700 font-bold grow"
          icon="i-lucide-map-pin"
        >
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #9f1239;
  --brand-dark: #881337;
  --brand-soft: #fff1f2;
  --brand-ink: #4c0519;
}
</style>
