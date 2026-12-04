<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const business = {
  title: "Bitana's Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  phone: "+92 333 9950513",
  address: "Shop No 2, Bitana's Salon, Embassy Gardens Plaza, 2 Service Rd N, Sector C1 Bahria Enclave, Islamabad, 44000, Pakistan",
  complete_address: {
    street: "Shop No 2, Embassy Gardens Plaza, 2 Service Rd N",
    borough: "Sector C1 Bahria Enclave",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  latitude: 33.6819668,
  longtitude: 73.21906729999999,
  place_id: "ChIJBe-h6OXp3zgRmo4eEuMZE64",
  link: "https://www.google.com/maps/place/Bitana%27s+Salon/data=!4m7!3m6!1s0x38dfe9e5e8a1ef05:0xae1319e3121e8e9a!8m2!3d33.6819668!4d73.2190673!16s%2Fg%2F11tjhpf4hx!19sChIJBe-h6OXp3zgRmo4eEuMZE64?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  review_count: 457,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 13,
    "2": 0,
    "3": 6,
    "4": 32,
    "5": 406
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcmiYu44UKcl7qZdbLthkUyWxcGbZmQpszr1kYOAeymRg70Uc3kWo2koSvbq6oRyKxe6cYUIiyOVtSZKXpmi8qcSuqDsc6C8j02drnOg2JPeFv-24HApWZx9iUempKgtqK2AkfonHzJPzhl=w408-h544-k-no",
  timezone: "Asia/Karachi",
  open_hours: {
    "Friday": ["10:30 AM–7:30 PM"],
    "Monday": ["Closed"],
    "Saturday": ["10:30 AM–7:30 PM"],
    "Sunday": ["10:30 AM–7:30 PM"],
    "Thursday": ["10:30 AM–7:30 PM"],
    "Tuesday": ["10:30 AM–7:30 PM"],
    "Wednesday": ["10:30 AM–7:30 PM"]
  },
  user_reviews: [
    {
      Name: "MARIYA AHSAN",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXjCcpSckmBKVI10VYjDnX6RR8dd3HOgEephPd3Ca0wiWg1gIy4=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "One of the best salons I’ve visited in Islamabad! I went with my friends for a full-body massage, manicure, and pedicure, and we had an absolutely wonderful experience.\n\nWe were taken care of by Urba, Rafiah, and Arooj, who made our visit truly exceptional. The staff was extremely professional, respectful, and welcoming. What I appreciated the most was how they respected our personal space and privacy, unlike some other places where staff tend to get too involved in personal conversations when you’re talking to family or friends.\n\nHonestly, one of the best salon experiences I’ve ever had! I highly recommend this place and will definitely be visiting again on my next trip to Pakistan!",
      published_at: "2026-11-13T20:49:04.166215Z"
    },
    {
      Name: "Maryam Liaqat",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWmbUHCocWZnvJgGv680xGEbUF3_8k0KqZvHBvpI2qlWPe243K8=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a very pleasant experience. The service was professional, well organized, and carried out with great attention to detail. Uzma and Khadija were both courteous, welcoming, and professional throughout. The overall hygiene and quality of service were impressive. The soothing background music added a relaxing touch to the ambience, making the entire experience even more enjoyable. Truly satisfied with the experience and would definitely recommend it ❤️ Thankx Bitana",
      published_at: "2026-10-30T13:23:19.057823Z"
    },
    {
      Name: "asma majid",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLgb2eX4SrEF2-5IegFkIlBioFwD8MPPR8twEsMZvUHRcd_LgE=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Bitana’s Salon is amazing! The staff is extremely professional, welcoming, and attentive, and the service is done with great care. A special shoutout to Laila, who is absolutely wonderful at what she does and pays great attention to detail. The overall atmosphere is clean, comfortable, and relaxing. You can genuinely see the effort they put into making their clients feel comfortable and satisfied. Highly recommended!",
      published_at: "2026-11-14T15:23:27.345447Z"
    },
    {
      Name: "kamla babar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIcNsR5GhwJCR9AtTc-sBsECLVFzWPXYXkO3y3OYzE9VdOsFILg=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "Extremely disappointing experience. Despite being a returning customer who had previously recommended this salon to others, my recent visit was completely unsatisfactory.\nThe receptionist’s attitude was rude, the staff appeared irritated and rushed throughout my manicure and pedicure, and my professional whitening facial was completed in barely 20 minutes.\nThe worst experience was eyebrow shaping. Despite clearly explaining my requirements and repeatedly requesting extra care, the staff ignored my instructions and left both eyebrows uneven and completely different from what I had asked for. It took me almost five months to grow my eyebrows back, and the experience genuinely affected my confidence.\nI understand that staff may be tired or busy, but managing staff schedules and maintaining service standards is the management’s responsibility, not the customer’s.\nFor a premium salon in Bahria Enclave, Islamabad, I expected professionalism, courtesy and quality service, especially considering the prices charged. Unfortunately, I left extremely disappointed and regret having chosen this salon.\nI hope management takes customer complaints seriously and improves its staff training, supervision and service quality. Definitely not the experience I expected from Bitana’s Salon.",
      published_at: "2026-11-08T05:33:54.182385Z"
    },
    {
      Name: "Saiqa Ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLHU3u729H04XLnfCBAlGphQDnJicwTnaF8KE3ooGiMjJ-aMA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "had a wonderful, luxurious experience at the salon. The manicure and pedicure were carried out with great care and attention to detail by Maria and Khadija. The atmosphere was relaxing, the service was professional, and the whole experience felt like a real treat. My hands and feet felt beautifully pampered, and I was delighted with the results. Highly recommended for anyone looking for a little luxury and self-care!",
      published_at: "2026-10-20T06:39:02.48807Z"
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in ${business.complete_address.borough}, ${business.complete_address.city}`,
  description: `${business.title} is a ${business.category.toLowerCase()} located in ${business.complete_address.borough}, ${business.complete_address.city}. Rated ${business.review_rating} stars across ${business.review_count} Google reviews.`,
  ogTitle: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  ogDescription: `Visit ${business.title} in ${business.complete_address.borough}, ${business.complete_address.city}. Rated ${business.review_rating} ★ with ${business.review_count} customer reviews.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  twitterDescription: `${business.category} in ${business.complete_address.borough}, ${business.complete_address.city}. Rated ${business.review_rating} ★ across ${business.review_count} reviews.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

useSchemaOrg([
  defineBeautySalon({
    name: business.title,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.borough,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longtitude
    },
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

const brandStyles = {
  '--brand': '#be123c',
  '--brand-dark': '#9f1239',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#881337'
}

const isMobileMenuOpen = ref(false)
const currentWeekday = ref<string | null>(null)
const imageErrors = ref<Record<string, boolean>>({})
const expandedReviews = ref<Record<number, boolean>>({})

onMounted(() => {
  try {
    currentWeekday.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
  } catch {
    currentWeekday.value = null
  }
})

const handleKeydown = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    isMobileMenuOpen.value = false
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

const formattedPhoneLink = computed(() => {
  const digitsOnly = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digitsOnly}`
})

const fullAddressString = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
    'Pakistan'
  ].filter(Boolean)
  return parts.join(', ')
})

const googleMapsDirectionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longtitude}&destination_place_id=${business.place_id}`
})

const googleMapsEmbedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longtitude}&output=embed`
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const orderedHours = computed(() => {
  return daysOrder.map((day) => {
    const rawHours = business.open_hours[day as keyof typeof business.open_hours]
    const hoursText = Array.isArray(rawHours) ? rawHours.join(', ') : 'Closed'
    return {
      day,
      hours: hoursText.replace(/\s+/g, ' ').trim(),
      isToday: currentWeekday.value === day
    }
  })
})

const todayHoursSummary = computed(() => {
  if (!currentWeekday.value) return null
  const found = orderedHours.value.find((h) => h.day === currentWeekday.value)
  return found ? found.hours : null
})

const offeringsList = [
  {
    title: 'Manicure & Pedicure',
    description: 'Detailed nail grooming, care, and pampering treatments mentioned by salon guests.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Full-Body Massage',
    description: 'Relaxing massage services designed for comfort, privacy, and personal space.',
    icon: 'i-lucide-heart'
  },
  {
    title: 'Facials & Skin Care',
    description: 'Specialized facial treatments focused on refreshing skin hygiene and personal care.',
    icon: 'i-lucide-smile'
  },
  {
    title: 'Eyebrow Shaping & Beauty Care',
    description: 'Personalized aesthetic services and precision eyebrow shaping upon request.',
    icon: 'i-lucide-scissors'
  }
]

const whyChooseUsPoints = [
  {
    title: 'Client-Centered Privacy & Respect',
    description: 'Reviewers highlight staff who maintain a professional, respectful environment while honoring personal space.',
    quote: 'What I appreciated the most was how they respected our personal space and privacy.'
  },
  {
    title: 'Relaxing & Hygienic Ambience',
    description: 'Guests frequently praise the clean environment, comforting atmosphere, and soothing background music.',
    quote: 'The soothing background music added a relaxing touch to the ambience.'
  },
  {
    title: 'High Community Satisfaction',
    description: 'Over 400 five-star reviews on Google reflect consistent client appreciation for attentive personal care.',
    quote: 'The service was professional, well organized, and carried out with great attention to detail.'
  }
]

const ratingDistribution = computed(() => {
  const total = business.review_count || 1
  return [5, 4, 3, 2, 1].map((star) => {
    const count = Number(business.reviews_per_rating[star.toString() as keyof typeof business.reviews_per_rating] || 0)
    const percentage = Math.round((count / total) * 100)
    return { star, count, percentage }
  })
})

const formatDate = (isoString: string) => {
  if (!isoString) return ''
  try {
    const date = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

const toggleReviewExpand = (index: number) => {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

const getInitials = (name: string) => {
  if (!name) return '?'
  return name
    .split(' ')
    .filter(Boolean)
    .map((part) => part[0])
    .join('')
    .substring(0, 2)
    .toUpperCase()
}

const handleImgError = (key: string) => {
  imageErrors.value[key] = true
}
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-gray-50 text-gray-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to main content link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-sm shadow-sm"
    >
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-gray-100 shadow-xs">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="group flex items-center gap-3 outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-sm">
          <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) font-serif font-bold text-xl group-hover:bg-(--brand) group-hover:text-white transition-colors duration-200">
            B
          </div>
          <div class="flex flex-col">
            <span class="font-serif font-bold text-lg leading-tight text-gray-900 group-hover:text-(--brand-ink) transition-colors duration-200">
              {{ business.title }}
            </span>
            <span class="text-xs text-gray-500 font-medium">{{ business.complete_address.borough }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav aria-label="Main Navigation" class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs py-1">About</a>
          <a href="#offerings" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs py-1">Services</a>
          <a href="#why-us" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs py-1">Why Us</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs py-1">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs py-1">Hours</a>
          <a href="#location" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs py-1">Location</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a
            :href="formattedPhoneLink"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-gray-600 hover:text-gray-900 hover:bg-gray-100 outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-gray-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <nav aria-label="Mobile Navigation" class="flex flex-col space-y-2">
          <a
            href="#about"
            class="px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="isMobileMenuOpen = false"
          >About</a>
          <a
            href="#offerings"
            class="px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="isMobileMenuOpen = false"
          >Services</a>
          <a
            href="#why-us"
            class="px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="isMobileMenuOpen = false"
          >Why Us</a>
          <a
            href="#reviews"
            class="px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="isMobileMenuOpen = false"
          >Reviews</a>
          <a
            href="#hours"
            class="px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="isMobileMenuOpen = false"
          >Hours</a>
          <a
            href="#location"
            class="px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="isMobileMenuOpen = false"
          >Location</a>
        </nav>
        <div class="pt-2 border-t border-gray-100 flex flex-col gap-2">
          <a
            :href="formattedPhoneLink"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) text-center shadow-xs"
            @click="isMobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
          <a
            :href="googleMapsDirectionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-semibold text-gray-700 bg-gray-100 hover:bg-gray-200 text-center"
            @click="isMobileMenuOpen = false"
          >
            <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative bg-white pt-12 pb-16 md:pt-20 md:pb-24 border-b border-gray-100 overflow-hidden scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-semibold border border-rose-100">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" aria-hidden="true" />
                <span>{{ business.review_rating }} Rating ({{ business.review_count }} Google Reviews)</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-gray-900 tracking-tight leading-tight text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-gray-600 font-normal leading-relaxed text-pretty">
                A premier beauty salon in {{ business.complete_address.borough }}, {{ business.complete_address.city }}. Dedicated to professional nail care, relaxing massages, facials, and personalized beauty services in a welcoming, comfortable environment.
              </p>

              <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a
                  :href="formattedPhoneLink"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm text-base outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
                >
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call {{ business.phone }}</span>
                </a>

                <a
                  :href="googleMapsDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-gray-800 bg-gray-100 hover:bg-gray-200 transition-colors text-base outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-gray-400"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-gray-600 shrink-0" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Quick Info Badges -->
              <div class="pt-6 border-t border-gray-100 grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs sm:text-sm text-gray-600">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span class="truncate">{{ business.complete_address.borough }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-sparkles" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span>Verified Guest Care</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1" v-if="todayHoursSummary">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span>Today: {{ todayHoursSummary }}</span>
                </div>
              </div>
            </div>

            <!-- Hero Image Showcase -->
            <div class="lg:col-span-5 relative flex justify-center">
              <div class="relative w-full max-w-md bg-white p-3 rounded-2xl shadow-xl ring-1 ring-gray-200/80">
                <div class="relative aspect-3/4 rounded-xl overflow-hidden bg-gray-100">
                  <img
                    v-if="!imageErrors['hero'] && business.thumbnail"
                    :src="business.thumbnail"
                    :alt="`${business.title} – ${business.category}`"
                    width="408"
                    height="544"
                    fetchpriority="high"
                    loading="eager"
                    decoding="async"
                    class="w-full h-full object-cover"
                    @error="handleImgError('hero')"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 bg-(--brand-soft) text-center text-(--brand-ink)">
                    <UIcon name="i-lucide-sparkles" class="size-12 mb-3" />
                    <span class="font-serif font-bold text-xl">{{ business.title }}</span>
                    <span class="text-xs text-gray-600 mt-1">{{ business.category }}</span>
                  </div>
                </div>

                <!-- Floating Overlay Badge -->
                <div class="absolute -bottom-4 -left-4 bg-white p-4 rounded-xl shadow-md border border-gray-100 flex items-center gap-3">
                  <div class="size-10 rounded-full bg-amber-50 flex items-center justify-center text-amber-600">
                    <UIcon name="i-lucide-star" class="size-6 fill-amber-400 text-amber-500" aria-hidden="true" />
                  </div>
                  <div>
                    <div class="font-bold text-gray-900 text-base leading-tight">{{ business.review_rating }} / 5.0</div>
                    <div class="text-xs text-gray-500 font-medium">400+ 5-Star Reviews</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip Section -->
      <section class="bg-(--brand-soft) py-8 border-b border-rose-100">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-rose-200/60">
            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-(--brand-ink)">{{ business.review_rating }} ★</div>
              <div class="text-xs sm:text-sm text-gray-700 font-medium mt-1">457 Verified Reviews</div>
            </div>
            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-(--brand-ink)">Bahria Enclave</div>
              <div class="text-xs sm:text-sm text-gray-700 font-medium mt-1">Sector C1, Islamabad</div>
            </div>
            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-(--brand-ink)">Beauty & Care</div>
              <div class="text-xs sm:text-sm text-gray-700 font-medium mt-1">Manicures, Pedicures, Massage</div>
            </div>
            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-(--brand-ink)" v-if="todayHoursSummary">
                {{ todayHoursSummary === 'Closed' ? 'Closed Today' : 'Open Today' }}
              </div>
              <div class="text-2xl sm:text-3xl font-serif font-bold text-(--brand-ink)" v-else>
                Tue–Sun
              </div>
              <div class="text-xs sm:text-sm text-gray-700 font-medium mt-1" v-if="todayHoursSummary">
                {{ todayHoursSummary }}
              </div>
              <div class="text-xs sm:text-sm text-gray-700 font-medium mt-1" v-else>
                10:30 AM – 7:30 PM
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 md:py-24 bg-white border-b border-gray-100 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div>
                <span class="text-xs font-bold tracking-wider text-(--brand-ink) uppercase">About Our Salon</span>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 mt-2">
                  Dedicated to Comfort, Hygiene &amp; Personal Care
                </h2>
              </div>
              <p class="text-gray-600 text-base sm:text-lg leading-relaxed">
                Located in Shop No 2, Embassy Gardens Plaza in Sector C1 Bahria Enclave, {{ business.title }} offers a serene setting for beauty and wellness services. Guests frequently commend our respectful staff, relaxing music, and meticulous attention to detail during treatments.
              </p>
              <p class="text-gray-600 text-base sm:text-lg leading-relaxed">
                Whether visiting with friends for a relaxing full-body massage, pampering manicures and pedicures, or targeted skin care, client comfort and hygiene remain our top priorities.
              </p>

              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="p-4 rounded-xl bg-gray-50 border border-gray-100 flex items-start gap-3">
                  <UIcon name="i-lucide-sparkles" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-gray-900 text-sm">Professional Staff</h3>
                    <p class="text-xs text-gray-600 mt-0.5">Experienced specialists carrying out treatments with care.</p>
                  </div>
                </div>
                <div class="p-4 rounded-xl bg-gray-50 border border-gray-100 flex items-start gap-3">
                  <UIcon name="i-lucide-heart" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-gray-900 text-sm">Respectful Environment</h3>
                    <p class="text-xs text-gray-600 mt-0.5">Focused on guest comfort, personal space, and relaxation.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-gray-50 p-6 sm:p-8 rounded-2xl border border-gray-100 space-y-6">
                <h3 class="text-xl font-serif font-bold text-gray-900">Salon Details</h3>
                <dl class="divide-y divide-gray-200 text-sm">
                  <div class="py-3 flex justify-between">
                    <dt class="text-gray-500 font-medium">Category</dt>
                    <dd class="text-gray-900 font-semibold">{{ business.category }}</dd>
                  </div>
                  <div class="py-3 flex justify-between">
                    <dt class="text-gray-500 font-medium">Location</dt>
                    <dd class="text-gray-900 font-semibold text-right">Embassy Gardens Plaza, Bahria Enclave</dd>
                  </div>
                  <div class="py-3 flex justify-between">
                    <dt class="text-gray-500 font-medium">City</dt>
                    <dd class="text-gray-900 font-semibold">{{ business.complete_address.city }}</dd>
                  </div>
                  <div class="py-3 flex justify-between">
                    <dt class="text-gray-500 font-medium">Google Rating</dt>
                    <dd class="text-gray-900 font-semibold flex items-center gap-1">
                      <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                      <span>{{ business.review_rating }} / 5.0 ({{ business.review_count }} reviews)</span>
                    </dd>
                  </div>
                  <div class="py-3 flex justify-between">
                    <dt class="text-gray-500 font-medium">Direct Contact</dt>
                    <dd class="text-gray-900 font-semibold">
                      <a :href="formattedPhoneLink" class="text-(--brand-ink) hover:underline">{{ business.phone }}</a>
                    </dd>
                  </div>
                </dl>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Offerings / Services Section -->
      <section id="offerings" class="py-16 md:py-24 bg-gray-50 border-b border-gray-100 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <span class="text-xs font-bold tracking-wider text-(--brand-ink) uppercase">Salon Services</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
              Services Highlighted by Guests
            </h2>
            <p class="text-gray-600 text-sm sm:text-base">
              Client reviews highlight a variety of beauty and self-care treatments available at Bitana's Salon.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div
              v-for="item in offeringsList"
              :key="item.title"
              class="bg-white p-8 rounded-2xl border border-gray-100 shadow-xs hover:shadow-md transition-shadow flex items-start gap-5"
            >
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon :name="item.icon" class="size-6" aria-hidden="true" />
              </div>
              <div class="space-y-2">
                <h3 class="text-xl font-serif font-bold text-gray-900">{{ item.title }}</h3>
                <p class="text-gray-600 text-sm leading-relaxed">{{ item.description }}</p>
              </div>
            </div>
          </div>

          <div class="mt-12 text-center">
            <a
              :href="formattedPhoneLink"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
            >
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>Inquire About Services &amp; Appointments: {{ business.phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section id="why-us" class="py-16 md:py-24 bg-white border-b border-gray-100 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <span class="text-xs font-bold tracking-wider text-(--brand-ink) uppercase">Why Clients Visit</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
              What Guests Value About Bitana's Salon
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div
              v-for="point in whyChooseUsPoints"
              :key="point.title"
              class="bg-gray-50 p-8 rounded-2xl border border-gray-100 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                  ✓
                </div>
                <h3 class="text-lg font-serif font-bold text-gray-900">{{ point.title }}</h3>
                <p class="text-gray-600 text-sm leading-relaxed">{{ point.description }}</p>
              </div>

              <blockquote class="mt-6 pt-4 border-t border-gray-200/80 italic text-xs text-gray-700">
                "{{ point.quote }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-16 md:py-24 bg-gray-50 border-b border-gray-100 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <span class="text-xs font-bold tracking-wider text-(--brand-ink) uppercase">Guest Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
              Selected Google Reviews
            </h2>
            <p class="text-gray-600 text-sm sm:text-base">
              Real feedback shared by clients visiting our salon in Islamabad.
            </p>
          </div>

          <!-- Overall Rating Header & Distribution -->
          <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-xs mb-12 max-w-3xl mx-auto grid grid-cols-1 sm:grid-cols-12 gap-8 items-center">
            <div class="sm:col-span-5 text-center sm:text-left space-y-2">
              <div class="text-5xl font-serif font-bold text-gray-900">{{ business.review_rating }}</div>
              <div class="flex items-center justify-center sm:justify-start gap-1 text-amber-400">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400/80" />
              </div>
              <div class="text-sm font-medium text-gray-500">Based on {{ business.review_count }} Google reviews</div>
            </div>

            <div class="sm:col-span-7 space-y-2">
              <div v-for="item in ratingDistribution" :key="item.star" class="flex items-center gap-3 text-xs">
                <span class="w-8 text-gray-600 font-semibold">{{ item.star }} ★</span>
                <div class="grow h-2.5 bg-gray-100 rounded-full overflow-hidden">
                  <div
                    class="h-full bg-amber-400 rounded-full"
                    :style="{ width: `${item.percentage}%` }"
                  ></div>
                </div>
                <span class="w-10 text-right text-gray-500">{{ item.count }}</span>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div
              v-for="(review, index) in business.user_reviews"
              :key="review.Name + index"
              class="bg-white p-6 rounded-2xl border border-gray-100 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-gray-100 overflow-hidden shrink-0 flex items-center justify-center text-gray-600 font-bold text-sm">
                      <img
                        v-if="review.ProfilePicture && !imageErrors[`review-${index}`]"
                        :src="review.ProfilePicture"
                        :alt="review.Name"
                        width="40"
                        height="40"
                        loading="lazy"
                        decoding="async"
                        class="w-full h-full object-cover"
                        @error="handleImgError(`review-${index}`)"
                      />
                      <span v-else>{{ getInitials(review.Name) }}</span>
                    </div>
                    <div>
                      <h3 class="font-bold text-gray-900 text-sm">{{ review.Name }}</h3>
                      <div class="text-xs text-gray-400">{{ formatDate(review.published_at) }}</div>
                    </div>
                  </div>

                  <div class="flex items-center gap-0.5 text-amber-400">
                    <UIcon
                      v-for="s in 5"
                      :key="s"
                      name="i-lucide-star"
                      class="size-4"
                      :class="s <= review.Rating ? 'fill-amber-400 text-amber-400' : 'text-gray-200'"
                    />
                  </div>
                </div>

                <p
                  class="text-gray-700 text-sm leading-relaxed whitespace-pre-line"
                  :class="{ 'line-clamp-4': !expandedReviews[index] && review.Description.length > 220 }"
                >
                  {{ review.Description }}
                </p>

                <button
                  v-if="review.Description.length > 220"
                  type="button"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline focus:outline-hidden"
                  @click="toggleReviewExpand(index)"
                >
                  {{ expandedReviews[index] ? 'Show less' : 'Read full review' }}
                </button>
              </div>

              <div class="pt-3 border-t border-gray-100 text-xs text-gray-400 flex items-center justify-between">
                <span>Verified Google Review</span>
                <span class="capitalize">{{ review.Rating }} / 5 Stars</span>
              </div>
            </div>
          </div>

          <div class="mt-12 text-center">
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-gray-800 bg-white border border-gray-200 hover:bg-gray-50 transition-colors shadow-xs"
            >
              <span>Read All {{ business.review_count }} Reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Hours Section -->
      <section id="hours" class="py-16 md:py-24 bg-white border-b border-gray-100 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-xl mx-auto mb-12 space-y-3">
            <span class="text-xs font-bold tracking-wider text-(--brand-ink) uppercase">Business Hours</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
              Opening Schedule
            </h2>
            <p class="text-gray-600 text-sm">Timezone: Pakistan Standard Time (Asia/Karachi)</p>
          </div>

          <div class="bg-gray-50 rounded-2xl border border-gray-100 p-6 sm:p-8 shadow-xs">
            <ul class="divide-y divide-gray-200">
              <li
                v-for="row in orderedHours"
                :key="row.day"
                class="py-3.5 px-4 rounded-lg flex items-center justify-between transition-colors text-sm sm:text-base"
                :class="row.isToday ? 'bg-(--brand-soft) font-bold text-(--brand-ink)' : 'text-gray-700'"
              >
                <div class="flex items-center gap-3">
                  <span class="w-28 sm:w-36 font-semibold">{{ row.day }}</span>
                  <UBadge v-if="row.isToday" color="neutral" variant="subtle" size="xs">Today</UBadge>
                </div>
                <span :class="row.hours === 'Closed' ? 'text-rose-600 font-semibold' : 'font-medium'">
                  {{ row.hours }}
                </span>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location Section -->
      <section id="location" class="py-16 md:py-24 bg-gray-50 border-b border-gray-100 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div>
                <span class="text-xs font-bold tracking-wider text-(--brand-ink) uppercase">Visit Bitana's Salon</span>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 mt-2">
                  Location &amp; Directions
                </h2>
              </div>

              <div class="space-y-4 text-gray-600 text-sm sm:text-base">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-1" />
                  <div>
                    <strong class="text-gray-900 block font-semibold">Address</strong>
                    <span>{{ fullAddressString }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-1" />
                  <div>
                    <strong class="text-gray-900 block font-semibold">Phone</strong>
                    <a :href="formattedPhoneLink" class="text-(--brand-ink) hover:underline">{{ business.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0 mt-1" />
                  <div>
                    <strong class="text-gray-900 block font-semibold">Weekly Schedule</strong>
                    <span>Tuesday – Sunday: 10:30 AM – 7:30 PM (Monday Closed)</span>
                  </div>
                </div>
              </div>

              <div class="pt-2 flex flex-col sm:flex-row gap-4">
                <a
                  :href="googleMapsDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  <span>Get Directions</span>
                </a>
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-gray-700 bg-white border border-gray-200 hover:bg-gray-50 transition-colors"
                >
                  <span>View on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-3 rounded-2xl border border-gray-200 shadow-md">
                <iframe
                  :src="googleMapsEmbedUrl"
                  width="100%"
                  height="380"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title} in ${business.complete_address.city}`"
                  class="rounded-xl w-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Banner -->
      <section class="py-16 md:py-20 bg-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
            Ready to Visit {{ business.title }}?
          </h2>
          <p class="text-gray-600 text-base max-w-xl mx-auto">
            Call us directly to inquire about service availability, timings, or directions in Sector C1 Bahria Enclave, Islamabad.
          </p>
          <div class="pt-4 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a
              :href="formattedPhoneLink"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors text-lg shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a
              :href="googleMapsDirectionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl font-semibold text-gray-800 bg-gray-100 hover:bg-gray-200 transition-colors text-lg"
            >
              <UIcon name="i-lucide-map-pin" class="size-5 text-gray-600" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-12 border-t border-gray-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-8 border-b border-gray-800">
          <div class="md:col-span-5 space-y-3">
            <h3 class="text-white font-serif font-bold text-xl">{{ business.title }}</h3>
            <p class="text-sm text-gray-400 leading-relaxed">
              Beauty salon located in Embassy Gardens Plaza, Sector C1 Bahria Enclave, Islamabad.
            </p>
            <div class="text-xs text-gray-400 flex items-center gap-1.5 pt-1">
              <UIcon name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
              <span>Rated {{ business.review_rating }} / 5.0 across {{ business.review_count }} Google reviews</span>
            </div>
          </div>

          <div class="md:col-span-3 space-y-3 text-sm">
            <h4 class="text-white font-semibold">Quick Navigation</h4>
            <ul class="space-y-2">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#offerings" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#why-us" class="hover:text-white transition-colors">Why Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-3 text-sm">
            <h4 class="text-white font-semibold">Contact Info</h4>
            <p class="text-gray-400">{{ business.complete_address.street }}, {{ business.complete_address.borough }}, {{ business.complete_address.city }}</p>
            <p>
              Phone:
              <a :href="formattedPhoneLink" class="text-white hover:underline">{{ business.phone }}</a>
            </p>
            <p>
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-rose-400 hover:underline inline-flex items-center gap-1">
                <span>View on Google Maps</span>
                <UIcon name="i-lucide-external-link" class="size-3" />
              </a>
            </p>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-gray-400 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Sector C1 Bahria Enclave, Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>
