<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// SEO & Metadata
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// OG Image declarations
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

// Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

const businessName = computed(() => cleanString(b.value?.title) || 'Karachi Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const category = computed(() => b.value?.category || 'Dental Clinic')

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Professional dental care services in ${city.value}. Providing comfortable, professional, and hygienic dental treatments. Book your visit to ${businessName.value} today.`,
  ogTitle: `${businessName.value} | ${category.value}`,
  ogDescription: `Professional dental care services in ${city.value}. Providing comfortable, professional, and hygienic dental treatments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value}`,
  twitterDescription: `Professional dental care services in ${city.value}.`
})

// Mobile Menu
const isMenuOpen = ref(false)
const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

// Form Logic
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleSubmit() {
  const { name, email, message } = form.value
  if (!name.trim() || !email.trim() || !message.trim()) return
  
  const mailto = `mailto:${encodeURIComponent('dentalclinic@example.com')}?subject=${encodeURIComponent(`Enquiry from ${name}`)}&body=${encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone}\n\nMessage:\n${message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 [--brand:#0891b2] [--brand-dark:#0e7490] [--brand-soft:#e0f2f7] [--brand-ink:#155e75]">
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 bg-white">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-stone-950">{{ businessName }}</a>
        
        <div class="hidden md:flex items-center gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#location" class="hover:text-(--brand)">Location</a>
          <a href="#contact" class="bg-(--brand) text-white px-5 py-2.5 rounded-full hover:bg-(--brand-dark) transition">Contact Us</a>
        </div>

        <button @click="toggleMenu" class="md:hidden p-2" aria-expanded="false" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <section class="py-20 lg:py-32 px-4 text-center">
        <h1 class="text-5xl lg:text-7xl font-extrabold tracking-tighter text-stone-950 mb-6">{{ businessName }}</h1>
        <p class="text-xl text-stone-600 max-w-2xl mx-auto mb-10 text-balance">Professional dental care in the heart of {{ city }}. Committed to your oral health with a gentle, professional touch.</p>
        <div class="flex gap-4 justify-center">
          <a href="#contact" class="bg-(--brand) text-white px-8 py-4 rounded-full font-semibold hover:bg-(--brand-dark) transition">Book an Appointment</a>
        </div>
        <div class="mt-8 flex items-center justify-center gap-2 text-(--brand-ink)">
          <UIcon name="i-lucide-star" class="size-5 fill-current" />
          <span class="font-bold">{{ b?.review_rating || 0 }} Rating</span>
          <span class="text-stone-400">|</span>
          <span>{{ b?.review_count || 0 }} reviews</span>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-6">About Our Clinic</h2>
          <p class="text-lg text-stone-700 leading-relaxed">Located near St Patrick's school, our clinic offers comprehensive dental services. Our team is dedicated to providing painless treatments in a hygienic and professional environment.</p>
        </div>
      </section>

      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12">Selected reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="review in (b?.user_reviews || []).slice(0, 3)" :key="review.review_id" class="p-6 border border-stone-200 rounded-2xl bg-white shadow-sm">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-semibold">{{ review.Name }}</p>
                <div class="flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'text-amber-400' : 'text-stone-300'" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-stone-600 line-clamp-4">{{ review.text_original || review.Description }}</p>
          </div>
        </div>
      </section>

      <section id="location" class="py-20 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Visit Us</h2>
            <p class="text-stone-600 mb-4">{{ b?.complete_address?.street }}, {{ city }}</p>
            <p class="text-2xl font-bold text-(--brand-ink) mb-6">{{ b?.phone }}</p>
            <a :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || '')}`" target="_blank" class="text-(--brand) font-semibold hover:underline">Get Directions</a>
          </div>
          <div class="h-80 bg-stone-200 rounded-2xl overflow-hidden">
            <iframe width="100%" height="100%" frameborder="0" style="border:0" :src="`https://www.google.com/maps/embed/v1/place?key=YOUR_API_KEY&q=${encodeURIComponent(b?.address || '')}`" allowfullscreen loading="lazy"></iframe>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-3xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">Send an Enquiry</h2>
        <form @submit.prevent="handleSubmit" class="grid gap-6">
          <input type="text" name="website" tabindex="-1" class="hidden" aria-hidden="true" autocomplete="off">
          
          <div>
            <label class="block mb-2 font-medium">Name</label>
            <input v-model="form.name" required class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-(--brand)" autocomplete="name">
          </div>
          
          <div class="grid md:grid-cols-2 gap-6">
            <div>
              <label class="block mb-2 font-medium">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-3 border rounded-lg" autocomplete="email">
            </div>
            <div>
              <label class="block mb-2 font-medium">Phone</label>
              <input v-model="form.phone" type="tel" class="w-full p-3 border rounded-lg" autocomplete="tel">
            </div>
          </div>
          
          <div>
            <label class="block mb-2 font-medium">Message</label>
            <textarea v-model="form.message" required rows="5" class="w-full p-3 border rounded-lg"></textarea>
          </div>
          
          <button type="submit" class="bg-(--brand) text-white font-semibold py-4 rounded-lg hover:bg-(--brand-dark) transition">Prepare Email</button>
          <p class="text-sm text-stone-500 text-center" aria-live="polite" v-if="status === 'success'">This form opens your email app with your message ready to send. If it did not, contact us directly at dentalclinic@example.com.</p>
        </form>
      </section>
    </main>

    <footer class="py-12 border-t border-stone-200 text-center">
      <p class="font-bold text-lg mb-2">{{ businessName }}</p>
      <p class="text-stone-500 text-sm">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <div class="fixed bottom-0 left-0 right-0 p-4 bg-white border-t md:hidden flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 bg-(--brand-soft) text-(--brand-ink) font-bold py-3 rounded-lg text-center">Call Now</a>
      <a href="#contact" class="flex-1 bg-(--brand) text-white font-bold py-3 rounded-lg text-center">Book Online</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
