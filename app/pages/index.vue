<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

const name = b.value?.title || 'Bitana\'s Salon'
const category = b.value?.category || 'Beauty Salon'
const address = b.value?.complete_address
const city = address?.city || 'Islamabad'
const description = `Visit ${name} in ${city} for professional beauty and salon services.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${name} | ${category} in ${city}`
})

useSeoMeta({
  title: `${name} | ${category} in ${city}`,
  description,
  ogTitle: `${name} | ${category} in ${city}`,
  ogDescription: description,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (s.toLowerCase() === 'n/a' || !s) ? '' : s
}

const reviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  const extended = Array.isArray(b.value?.user_reviews_extended) ? b.value.user_reviews_extended : []
  return [...list, ...extended]
    .filter((r, i, self) => self.findIndex(s => s.review_id === r.review_id) === i)
    .filter(r => cleanString(r.Description || r.text_original))
    .slice(0, 6)
})

const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '',
  status: 'idle' as 'idle' | 'sending' | 'success' | 'error'
})

function submitForm() {
  if (contactForm.website) return
  contactForm.status = 'sending'
  const body = `Name: ${contactForm.name}%0D%0AEmail: ${contactForm.email}%0D%0APhone: ${contactForm.phone}%0D%0A%0D%0A${contactForm.message}`
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@bitanassalon.com'}?subject=${encodeURIComponent('Enquiry from ' + contactForm.name)}&body=${body}`
  contactForm.status = 'success'
}
</script>

<template>
  <div class="bg-white text-gray-900 min-h-dvh [--brand:#d946ef] [--brand-dark:#c026d3] [--brand-soft:#fdf4ff] [--brand-ink:#86198f]">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-xs border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="text-xl font-bold text-(--brand-ink)">{{ name }}</span>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${b?.phone}`" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
      </nav>
    </header>

    <main id="skip" class="max-w-7xl mx-auto px-4 py-8 md:py-16">
      <section class="grid md:grid-cols-2 gap-12 items-center mb-24">
        <div>
          <h1 class="text-5xl md:text-6xl font-extrabold mb-6 leading-tight">Elevate Your Beauty at <span class="text-(--brand)">{{ name }}</span></h1>
          <p class="text-xl text-gray-600 mb-8">{{ category }} in {{ city }}. Experience professional care and relaxation.</p>
          <div class="flex gap-4">
            <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) px-8 py-3">Book Appointment</UButton>
            <UButton to="#location" variant="outline" class="border-(--brand) text-(--brand)">Get Directions</UButton>
          </div>
        </div>
        <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="name" class="rounded-2xl shadow-xl w-full aspect-square object-cover" fetchpriority="high">
      </section>

      <section id="reviews" class="mb-24" v-if="reviews.length">
        <h2 class="text-3xl font-bold mb-8">Selected Reviews</h2>
        <div class="grid md:grid-cols-3 gap-6">
          <div v-for="r in reviews" :key="r.review_id" class="p-6 bg-(--brand-soft) rounded-xl">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="r.ProfilePicture" :alt="r.Name" size="sm" />
              <div class="text-sm font-semibold">{{ r.Name }}</div>
            </div>
            <p class="text-sm text-gray-700 line-clamp-4">{{ r.Description || r.text_original }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="grid md:grid-cols-2 gap-12 bg-gray-50 p-8 md:p-12 rounded-3xl">
        <div>
          <h2 class="text-3xl font-bold mb-4">Get in Touch</h2>
          <p class="mb-6">We'd love to hear from you. Reach out for appointments or enquiries.</p>
          <div class="space-y-4">
            <p v-if="b?.phone" class="flex items-center gap-3"><i class="i-lucide-phone text-(--brand)" /> {{ b.phone }}</p>
            <p v-if="address" class="flex items-center gap-3"><i class="i-lucide-map-pin text-(--brand)" /> {{ address.street }}, {{ city }}</p>
          </div>
        </div>
        <form @submit.prevent="submitForm" class="space-y-4">
          <input type="hidden" name="website" tabindex="-1" v-model="contactForm.website" aria-hidden="true">
          <div>
            <label class="block text-sm font-medium mb-1">Name</label>
            <input v-model="contactForm.name" required class="w-full p-2 border border-gray-200 rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Email</label>
            <input v-model="contactForm.email" type="email" required class="w-full p-2 border border-gray-200 rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="contactForm.message" required class="w-full p-2 border border-gray-200 rounded-md h-32"></textarea>
          </div>
          <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
          <UButton type="submit" class="w-full bg-(--brand) py-3">Send Enquiry</UButton>
          <div v-if="contactForm.status === 'success'" class="text-green-600 text-sm">Your email app should have opened.</div>
        </form>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-300 py-12 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ name }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 w-full p-4 bg-white border-t border-gray-200 pb-[env(safe-area-inset-bottom)] flex gap-4">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand)">Call</UButton>
      <UButton to="#contact" class="flex-1" variant="outline">Message</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
