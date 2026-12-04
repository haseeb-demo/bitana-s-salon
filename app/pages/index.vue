<script setup lang="ts">
import { ref } from 'vue'

const business = {
  title: "Bitana's Salon",
  category: "Beauty salon",
  address: "Shop No 2, Bitana's Salon, Embassy Gardens Plaza, 2 Service Rd N, Sector C1 Bahria Enclave, Islamabad, 44000, Pakistan",
  phone: "+92 333 9950513",
  review_count: 457,
  review_rating: 4.8,
  reviews_per_rating: { "1": 13, "2": 0, "3": 6, "4": 32, "5": 406 },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcmiYu44UKcl7qZdbLthkUyWxcGbZmQpszr1kYOAeymRg70Uc3kWo2koSvbq6oRyKxe6cYUIiyOVtSZKXpmi8qcSuqDsc6C8j02drnOg2JPeFv-24HApWZx9iUempKgtqK2AkfonHzJPzhl=w408-h544-k-no",
  open_hours: {
    "Monday": ["Closed"],
    "Tuesday": ["10:30 AM–7:30 PM"],
    "Wednesday": ["10:30 AM–7:30 PM"],
    "Thursday": ["10:30 AM–7:30 PM"],
    "Friday": ["10:30 AM–7:30 PM"],
    "Saturday": ["10:30 AM–7:30 PM"],
    "Sunday": ["10:30 AM–7:30 PM"]
  },
  map_link: "https://www.google.com/maps/place/Bitana%27s+Salon/data=!4m7!3m6!1s0x38dfe9e5e8a1ef05:0xae1319e3121e8e9a!8m2!3d33.6819668!4d73.2190673!16s%2Fg%2F11tjhpf4hx!19sChIJBe-h6OXp3zgRmo4eEuMZE64?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  user_reviews: [
    {
      Name: "MARIYA AHSAN",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXjCcpSckmBKVI10VYjDnX6RR8dd3HOgEephPd3Ca0wiWg1gIy4=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "One of the best salons I’ve visited in Islamabad! I went with my friends for a full-body massage, manicure, and pedicure, and we had an absolutely wonderful experience.",
      When: "2 weeks ago"
    },
    {
      Name: "Maryam Liaqat",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWmbUHCocWZnvJgGv680xGEbUF3_8k0KqZvHBvpI2qlWPe243K8=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a very pleasant experience. The service was professional, well organized, and carried out with great attention to detail. Uzma and Khadija were both courteous, welcoming, and professional throughout.",
      When: "a month ago"
    },
    {
      Name: "asma majid",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLgb2eX4SrEF2-5IegFkIlBioFwD8MPPR8twEsMZvUHRcd_LgE=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Bitana’s Salon is amazing! The staff is extremely professional, welcoming, and attentive, and the service is done with great care. A special shoutout to Laila, who is absolutely wonderful at what she does.",
      When: "2 weeks ago"
    },
    {
      Name: "Saiqa Ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLHU3u729H04XLnfCBAlGphQDnJicwTnaF8KE3ooGiMjJ-aMA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Had a wonderful, luxurious experience at the salon. The manicure and pedicure were carried out with great care and attention to detail by Maria and Khadija. Highly recommended!",
      When: "a month ago"
    }
  ],
  services: [
    { name: "Full-Body Massage", desc: "Soothing and relaxing full-body treatments to melt away stress and tension.", icon: "i-lucide-sparkles" },
    { name: "Manicure & Pedicure", desc: "Expert hand and foot care with meticulous attention to detail, hygiene, and pampering.", icon: "i-lucide-heart" },
    { name: "Professional Facials", desc: "Revitalizing and whitening facials tailored to nourish and restore your skin's natural glow.", icon: "i-lucide-flower-2" },
    { name: "Eyebrow Shaping & Grooming", desc: "Precise shaping and styling delivered by experienced professionals to frame your face.", icon: "i-lucide-smile" }
  ]
}

useSeoMeta({
  title: `${business.title} | Premier ${business.category} in Islamabad`,
  description: `Experience luxury, relaxation, and professional care at Bitana's Salon located in Bahria Enclave, Islamabad. Rated 4.8 stars by 450+ clients.`,
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: `Professional beauty services, manicures, pedicures, facials, and massages in Bahria Enclave, Islamabad.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800
})

const mobileMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 selection:bg-rose-100 selection:text-rose-900 font-sans">
    
    <!-- Navigation / Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-full bg-rose-50 flex items-center justify-center text-rose-600 font-semibold text-lg border border-rose-100 group-hover:bg-rose-100 transition">
            B
          </div>
          <div>
            <span class="text-xl font-bold tracking-tight text-gray-900 block leading-none">Bitana's Salon</span>
            <span class="text-xs text-rose-600 font-medium tracking-widest uppercase mt-1 block">Bahria Enclave, Islamabad</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-rose-600 transition">About</a>
          <a href="#services" class="hover:text-rose-600 transition">Services</a>
          <a href="#reviews" class="hover:text-rose-600 transition">Reviews</a>
          <a href="#hours" class="hover:text-rose-600 transition">Hours</a>
          <a href="#contact" class="hover:text-rose-600 transition">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <UButton 
            :to="`tel:${business.phone}`" 
            color="rose" 
            variant="solid" 
            icon="i-lucide-phone"
            size="lg"
            class="rounded-full px-5 font-medium shadow-sm hover:shadow transition"
          >
            Call Now
          </UButton>
        </div>

        <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden p-2 text-gray-600 hover:text-gray-900 focus:outline-none">
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-gray-700 font-medium hover:text-rose-600">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-gray-700 font-medium hover:text-rose-600">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-gray-700 font-medium hover:text-rose-600">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-gray-700 font-medium hover:text-rose-600">Hours</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-gray-700 font-medium hover:text-rose-600">Contact</a>
        <div class="pt-2">
          <UButton :to="`tel:${business.phone}`" color="rose" block icon="i-lucide-phone" size="lg">
            Call Now
          </UButton>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-gradient-to-b from-rose-50/50 via-white to-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
          
          <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-100/80 text-rose-800 text-xs font-semibold tracking-wide uppercase border border-rose-200">
              <UIcon name="i-lucide-award" class="w-4 h-4 text-rose-600" />
              Top Rated Beauty Salon in Islamabad
            </div>
            
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-gray-900 leading-[1.1]">
              Elevate Your Natural Beauty & <span class="text-rose-600">Relax Your Soul</span>
            </h1>

            <p class="text-lg text-gray-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
              Welcome to Bitana's Salon in Bahria Enclave, Islamabad. Experience professional manicures, pedicures, revitalizing facials, and luxurious full-body massages in a clean, welcoming, and peaceful environment.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
              <UButton 
                :to="`tel:${business.phone}`" 
                color="rose" 
                size="xl" 
                icon="i-lucide-calendar"
                class="w-full sm:w-auto px-8 py-4 font-medium rounded-full shadow-md hover:shadow-lg transition"
              >
                Book Your Appointment
              </UButton>
              <UButton 
                :to="business.map_link" 
                target="_blank" 
                color="neutral" 
                variant="outline" 
                size="xl" 
                icon="i-lucide-map-pin"
                class="w-full sm:w-auto px-8 py-4 font-medium rounded-full border-gray-300 hover:bg-gray-50 transition"
              >
                Get Directions
              </UButton>
            </div>

            <!-- Highlights / Trust bar -->
            <div class="pt-6 border-t border-gray-100 flex flex-wrap items-center justify-center lg:justify-start gap-6 text-sm text-gray-600">
              <div class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <span class="font-bold text-gray-900">{{ business.review_rating }}</span>
                <span class="text-gray-500">({{ business.review_count }}+ Google Reviews)</span>
              </div>
              <div class="hidden sm:block text-gray-300">|</div>
              <div class="flex items-center gap-1.5 text-gray-700">
                <UIcon name="i-lucide-shield-check" class="w-4 h-4 text-rose-600" />
                <span>Professional & Hygienic Experience</span>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5 relative">
            <div class="relative mx-auto max-w-md lg:max-w-none">
              <div class="absolute -inset-4 bg-gradient-to-tr from-rose-100 to-amber-50 rounded-3xl -z-10 transform rotate-1"></div>
              <img 
                :src="business.thumbnail" 
                alt="Bitana's Salon Interior & Services" 
                class="rounded-2xl shadow-xl w-full object-cover aspect-[4/5] border border-gray-100"
              />
              <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-lg border border-gray-100 hidden sm:flex items-center gap-3">
                <div class="w-12 h-12 rounded-full bg-rose-50 flex items-center justify-center text-rose-600 font-bold text-lg">
                  4.8
                </div>
                <div>
                  <p class="text-xs text-gray-500 font-medium">Customer Satisfaction</p>
                  <p class="text-sm font-bold text-gray-900">400+ 5-Star Reviews</p>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Trust / Highlights Section -->
    <section class="py-12 bg-gray-50 border-y border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div class="p-6 bg-white rounded-2xl shadow-xs border border-gray-100">
            <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
              <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
            </div>
            <div class="text-2xl font-bold text-gray-900">4.8 / 5.0</div>
            <div class="text-sm text-gray-500 mt-1">Overall Rating</div>
          </div>
          <div class="p-6 bg-white rounded-2xl shadow-xs border border-gray-100">
            <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
              <UIcon name="i-lucide-message-square" class="w-5 h-5" />
            </div>
            <div class="text-2xl font-bold text-gray-900">457+</div>
            <div class="text-sm text-gray-500 mt-1">Verified Reviews</div>
          </div>
          <div class="p-6 bg-white rounded-2xl shadow-xs border border-gray-100">
            <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
              <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
            </div>
            <div class="text-2xl font-bold text-gray-900">Expert</div>
            <div class="text-sm text-gray-500 mt-1">Professional Staff</div>
          </div>
          <div class="p-6 bg-white rounded-2xl shadow-xs border border-gray-100">
            <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
              <UIcon name="i-lucide-shield" class="w-5 h-5" />
            </div>
            <div class="text-2xl font-bold text-gray-900">Hygienic</div>
            <div class="text-sm text-gray-500 mt-1">Clean & Relaxing Ambience</div>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 lg:py-28">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          
          <div class="lg:col-span-6 space-y-6">
            <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase block">About Bitana's Salon</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Your Sanctuary for Beauty, Care & Relaxation in Islamabad
            </h2>
            <p class="text-gray-600 leading-relaxed">
              Located in Embassy Gardens Plaza, Bahria Enclave, Bitana's Salon is dedicated to offering an exceptional pampering experience. Whether you are looking for a soothing full-body massage, meticulous manicures and pedicures, or a refreshing facial, our trained and professional team ensures your visit is nothing short of wonderful.
            </p>
            <p class="text-gray-600 leading-relaxed">
              We take pride in maintaining high standards of hygiene, respecting your personal space and privacy, and creating a calming atmosphere complete with soothing background music. Come experience the dedication and care that keeps our clients coming back.
            </p>

            <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center text-rose-600 shrink-0 mt-0.5">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <div>
                  <h4 class="font-semibold text-gray-900 text-sm">Professional Staff</h4>
                  <p class="text-xs text-gray-500 mt-0.5">Skilled and courteous specialists</p>
                </div>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center text-rose-600 shrink-0 mt-0.5">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <div>
                  <h4 class="font-semibold text-gray-900 text-sm">Strict Hygiene</h4>
                  <p class="text-xs text-gray-500 mt-0.5">Impeccable cleanliness standards</p>
                </div>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center text-rose-600 shrink-0 mt-0.5">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <div>
                  <h4 class="font-semibold text-gray-900 text-sm">Relaxing Ambience</h4>
                  <p class="text-xs text-gray-500 mt-0.5">Soothing music and peaceful vibe</p>
                </div>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center text-rose-600 shrink-0 mt-0.5">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <div>
                  <h4 class="font-semibold text-gray-900 text-sm">Privacy Respected</h4>
                  <p class="text-xs text-gray-500 mt-0.5">Comfortable private space for you</p>
                </div>
              </div>
            </div>
          </div>

          <div class="lg:col-span-6">
            <div class="bg-rose-50/50 p-3 sm:p-4 rounded-3xl border border-rose-100">
              <img 
                :src="business.thumbnail" 
                alt="Bitana's Salon Interior" 
                class="rounded-2xl shadow-md w-full object-cover aspect-[4/3]"
              />
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Services / Offerings Section -->
    <section id="services" class="py-20 bg-gray-50 border-y border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
          <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase block">Our Offerings</span>
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
            Designed for Your Pampering & Care
          </h2>
          <p class="text-gray-600">
            Explore our signature beauty treatments delivered with care, precision, and top-tier products.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          <div v-for="(service, index) in business.services" :key="index" class="bg-white p-8 rounded-2xl shadow-xs border border-gray-100 hover:shadow-md transition group">
            <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition">
              <UIcon :name="service.icon" class="w-6 h-6" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-2">{{ service.name }}</h3>
            <p class="text-gray-600 text-sm leading-relaxed mb-6">{{ service.desc }}</p>
            <a :href="`tel:${business.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-rose-600 hover:text-rose-700">
              Book Service <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us -->
    <section class="py-20 lg:py-28">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <div class="lg:col-span-5 order-2 lg:order-1">
            <div class="relative">
              <div class="absolute -inset-4 bg-gradient-to-tr from-rose-100 to-amber-50 rounded-3xl -z-10 transform -rotate-1"></div>
              <img 
                :src="business.thumbnail" 
                alt="Salon experience at Bitana's" 
                class="rounded-2xl shadow-xl w-full object-cover aspect-[4/5] border border-gray-100"
              />
            </div>
          </div>

          <div class="lg:col-span-7 order-1 lg:order-2 space-y-6">
            <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase block">Why Clients Choose Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              An Exceptional Experience Every Single Time
            </h2>
            <p class="text-gray-600 leading-relaxed">
              With over 450+ verified reviews and an impressive 4.8-star rating, Bitana's Salon has built a loyal clientele across Islamabad. Here is what makes us stand out:
            </p>

            <div class="space-y-4 pt-2">
              <div class="flex gap-4 p-4 rounded-xl bg-gray-50 border border-gray-100">
                <div class="w-8 h-8 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 font-bold">1</div>
                <div>
                  <h4 class="font-bold text-gray-900">Attentive & Professional Specialists</h4>
                  <p class="text-sm text-gray-600 mt-1">Our staff listens carefully to your requirements to ensure you get exactly the look and pampering you desire.</p>
                </div>
              </div>

              <div class="flex gap-4 p-4 rounded-xl bg-gray-50 border border-gray-100">
                <div class="w-8 h-8 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 font-bold">2</div>
                <div>
                  <h4 class="font-bold text-gray-900">Peaceful & Respectful Atmosphere</h4>
                  <p class="text-sm text-gray-600 mt-1">Enjoy complete privacy and personal space with gentle background music designed for ultimate relaxation.</p>
                </div>
              </div>

              <div class="flex gap-4 p-4 rounded-xl bg-gray-50 border border-gray-100">
                <div class="w-8 h-8 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 font-bold">3</div>
                <div>
                  <h4 class="font-bold text-gray-900">Prime & Accessible Location</h4>
                  <p class="text-sm text-gray-600 mt-1">Conveniently located at Embassy Gardens Plaza, Sector C1 Bahria Enclave, Islamabad with easy access.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Customer Reviews / Testimonials -->
    <section id="reviews" class="py-20 bg-gray-50 border-y border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
          <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase block">Testimonials</span>
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
            Loved by Our Clients
          </h2>
          <div class="flex items-center justify-center gap-2">
            <div class="flex text-amber-400">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
            </div>
            <span class="font-bold text-gray-900 text-lg">4.8 / 5.0</span>
            <span class="text-gray-500">({{ business.review_count }} reviews)</span>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          <div v-for="(review, index) in business.user_reviews" :key="index" class="bg-white p-6 rounded-2xl shadow-xs border border-gray-100 flex flex-col justify-between">
            <div class="space-y-4">
              <div class="flex items-center justify-between">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <span class="text-xs text-gray-400">{{ review.When }}</span>
              </div>
              <p class="text-gray-600 text-sm leading-relaxed italic">"{{ review.Description }}"</p>
            </div>
            <div class="flex items-center gap-3 pt-6 mt-6 border-t border-gray-100">
              <img :src="review.ProfilePicture" :alt="review.Name" class="w-10 h-10 rounded-full object-cover border border-gray-200" />
              <div>
                <h4 class="font-bold text-gray-900 text-sm">{{ review.Name }}</h4>
                <p class="text-xs text-rose-600 font-medium">Verified Google Review</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Opening Hours -->
    <section id="hours" class="py-20">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
          <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase block">Schedule</span>
          <h2 class="text-3xl font-bold tracking-tight text-gray-900">Opening Hours</h2>
          <p class="text-gray-600 text-sm">We are open 6 days a week to serve you.</p>
        </div>

        <div class="bg-white rounded-2xl shadow-xs border border-gray-100 overflow-hidden">
          <div class="divide-y divide-gray-100">
            <div v-for="(hours, day) in business.open_hours" :key="day" class="flex items-center justify-between px-6 py-4 text-sm">
              <span class="font-medium text-gray-900">{{ day }}</span>
              <span :class="hours[0] === 'Closed' ? 'text-rose-600 font-semibold' : 'text-gray-600 font-medium'">
                {{ hours[0] }}
              </span>
            </div>
          </div>
          <div class="bg-rose-50/50 p-4 text-center border-t border-gray-100">
            <p class="text-xs text-gray-600">
              Appointments recommended. Call <a :href="`tel:${business.phone}`" class="text-rose-600 font-bold underline">{{ business.phone }}</a> to schedule your visit.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Location & Contact / CTA Section -->
    <section id="contact" class="py-20 bg-gray-50 border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          
          <div class="lg:col-span-6 space-y-6">
            <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase block">Visit Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Come Experience Luxury Today
            </h2>
            <p class="text-gray-600 leading-relaxed">
              We are conveniently located in Bahria Enclave. Drop by or give us a call to book your appointment for a rejuvenating salon experience.
            </p>

            <div class="space-y-4 pt-2">
              <div class="flex items-start gap-4 p-4 bg-white rounded-xl border border-gray-100 shadow-xs">
                <div class="w-10 h-10 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-sm">Address</h4>
                  <p class="text-gray-600 text-sm mt-1 leading-relaxed">{{ business.address }}</p>
                </div>
              </div>

              <div class="flex items-start gap-4 p-4 bg-white rounded-xl border border-gray-100 shadow-xs">
                <div class="w-10 h-10 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-sm">Phone Number</h4>
                  <a :href="`tel:${business.phone}`" class="text-rose-600 hover:text-rose-700 font-semibold text-sm mt-1 block">
                    {{ business.phone }}
                  </a>
                </div>
              </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row gap-4">
              <UButton 
                :to="`tel:${business.phone}`" 
                color="rose" 
                size="lg" 
                icon="i-lucide-phone"
                class="px-6 py-3 font-medium rounded-full shadow-sm"
              >
                Call to Book
              </UButton>
              <UButton 
                :to="business.map_link" 
                target="_blank" 
                color="neutral" 
                variant="outline" 
                size="lg" 
                icon="i-lucide-map"
                class="px-6 py-3 font-medium rounded-full border-gray-300 hover:bg-gray-50"
              >
                Open Google Maps
              </UButton>
            </div>
          </div>

          <div class="lg:col-span-6">
            <div class="bg-white p-6 sm:p-8 rounded-3xl shadow-sm border border-gray-100 space-y-6">
              <h3 class="text-2xl font-bold text-gray-900">Get in Touch</h3>
              <p class="text-gray-600 text-sm">
                Have questions about our services or want to check availability? Give us a call directly or visit our salon in Bahria Enclave, Islamabad.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="p-4 rounded-2xl bg-rose-50/50 border border-rose-100 flex items-center gap-4">
                  <div class="w-12 h-12 rounded-full bg-rose-600 text-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-headphones" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-900">Ready to Book?</h4>
                    <p class="text-xs text-gray-500 mt-0.5">Call us now for immediate assistance</p>
                  </div>
                </div>

                <UButton 
                  :to="`tel:${business.phone}`" 
                  color="rose" 
                  block 
                  size="xl" 
                  icon="i-lucide-phone-call"
                  class="rounded-full py-4 font-semibold shadow-md"
                >
                  {{ business.phone }}
                </UButton>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-gray-800">
          
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-full bg-rose-600 flex items-center justify-center text-white font-semibold text-lg">
                B
              </div>
              <span class="text-xl font-bold tracking-tight text-white">Bitana's Salon</span>
            </div>
            <p class="text-gray-400 text-sm leading-relaxed max-w-sm">
              Your premier beauty salon in Sector C1 Bahria Enclave, Islamabad. Dedicated to providing professional, hygienic, and relaxing beauty and wellness services.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold tracking-wider uppercase text-gray-300">Quick Links</h4>
            <ul class="space-y-2 text-sm text-gray-400">
              <li><a href="#about" class="hover:text-white transition">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition">Services & Offerings</a></li>
              <li><a href="#reviews" class="hover:text-white transition">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition">Contact & Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold tracking-wider uppercase text-gray-300">Contact Info</h4>
            <p class="text-sm text-gray-400 leading-relaxed">{{ business.address }}</p>
            <p class="text-sm text-gray-400">Phone: <a :href="`tel:${business.phone}`" class="text-rose-400 hover:underline">{{ business.phone }}</a></p>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500">
          <p>&copy; {{ new Date().getFullYear() }} Bitana's Salon. All rights reserved.</p>
          <p class="mt-4 sm:mt-0">Sector C1 Bahria Enclave, Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>

  </div>
</template>
