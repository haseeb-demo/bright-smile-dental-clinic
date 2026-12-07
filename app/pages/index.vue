<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Single data source with default fallback
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'Bright Smile Dental Clinic',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  phone: '+92 345 6130148',
  address: 'Chand Bibi Rd, Karachi, Pakistan',
  complete_address: {
    street: 'Chand Bibi Rd',
    city: 'Karachi',
    country: 'PK',
    borough: 'Nanak Wara Adhumal Oodharam Quarter'
  },
  latitude: 24.857968399999997,
  longitude: 67.0066351,
  timezone: 'Asia/Karachi',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfyEd3ixYDVLk3W8G1PMoEhDUvxhJgHI0L-8qmqDDoLwOQZdN0W4ikLvnZLgHdGQG4L904R4ICDdP-Kx6iN4enCz1TbjLT90kFZ0T3c3e0qLV94HiCDroBjKkX8ef_oOiKQW_i7Wlo_MC6c=w408-h906-k-no',
  images: [],
  user_reviews: []
})

// Helpers for string and array cleaning
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

// SEO & Metadata
const titleStr = computed(() => {
  const name = cleanString(b.value?.title) || 'Bright Smile Dental Clinic'
  const city = cleanString(b.value?.complete_address?.city) || 'Karachi'
  const cat = cleanString(b.value?.category) || 'Dental clinic'
  return `${name} | ${cat} in ${city}`
})

const descriptionStr = computed(() => {
  return `Professional dental clinic located in ${cleanString(b.value?.complete_address?.city) || 'Karachi'}. Contact us at ${b.value?.phone || ''} for quality dental care services.`
})

useSeoMeta({
  title: titleStr,
  description: descriptionStr,
  ogTitle: titleStr,
  ogDescription: descriptionStr,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: titleStr,
  twitterDescription: descriptionStr
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Images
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'Bright Smile Dental Clinic',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressCountry: b.value?.complete_address?.country || ''
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.8579,
      longitude: b.value?.longitude || 67.0066
    }
  })
])

// Mobile menu state
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Contact Form State & Logic
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleFormSubmit() {
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your message has been prepared.'
    return
  }

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const message = cleanString(form.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  if (email.length > 254 || !email.includes('@')) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  const recipientEmail = safeArray(b.value?.emails)[0] || 'info@brightsmiledental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(form.value.phone) || 'Not provided'}\n\nMessage:\n${message}`
  )

  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${recipientEmail}.`

  window.location.href = `mailto:${recipientEmail}?subject=${subject}&body=${bodyText}`
}

// Current Year for Footer
const currentYear = new Date().getFullYear()

// Map URL construction
const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (typeof lat === 'number' && typeof lon === 'number' && !isNaN(lat) && !isNaN(lon)) {
    return `https://www.google.com/maps/embed/v1/place?key=&q=${lat},${lon}`
  }
  const addr = cleanString(b.value?.address)
  if (addr) {
    return `https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(addr)}`
  }
  return ''
})

const mapDirectionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (typeof lat === 'number' && typeof lon === 'number' && !isNaN(lat) && !isNaN(lon)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  }
  const addr = cleanString(b.value?.address)
  if (addr) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
  }
  return 'https://www.google.com/maps'
})
</script>

<template>
  <div class="min-h-screen bg-white text-stone-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-bold tracking-tight text-stone-900">
          <UIcon name="i-lucide-activity" class="size-6 text-(--brand)" />
          <span>{{ b?.title || 'Bright Smile Dental Clinic' }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 hover:bg-stone-200 px-4 py-2 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center font-medium text-sm text-white bg-(--brand) hover:bg-(--brand-dark) px-4 py-2 rounded-xl shadow-xs transition-colors">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 text-stone-700 hover:text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-lg"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Services</a>
        <a href="#location" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 w-full py-3 bg-stone-100 rounded-xl font-medium text-stone-900">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="flex items-center justify-center w-full py-3 bg-(--brand) text-white rounded-xl font-medium shadow-xs">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-(--brand-soft)/50 border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Professional Dental Care</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-stone-900 text-balance">
                {{ b?.title || 'Bright Smile Dental Clinic' }}
              </h1>
              <p class="text-lg text-stone-600 max-w-2xl text-pretty">
                Dedicated dental clinic providing professional dental services in {{ cleanString(b?.complete_address?.city) || 'Karachi' }}. Your dental health and comfort are our highest priority.
              </p>
              
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-sm transition-colors">
                  Book an Appointment
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-stone-700 bg-white hover:bg-stone-50 border border-stone-300 rounded-xl transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>

              <div class="pt-6 border-t border-stone-200 flex items-center gap-6 text-sm text-stone-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ cleanString(b?.complete_address?.borough) || cleanString(b?.complete_address?.city) || 'Karachi' }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>Verified Clinic</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl bg-stone-100 border border-stone-200">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    :alt="b?.title || 'Clinic Image'"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center text-stone-400 p-8">
                    <UIcon name="i-lucide-image" class="size-16 mb-2 stroke-1" />
                    <span class="text-sm font-medium">Dental Clinic</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="flex items-center gap-4 p-6 rounded-2xl bg-stone-50 border border-stone-100">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-stone-500">Category</div>
                <div class="text-base font-bold text-stone-900">{{ cleanString(b?.category) || 'Dental Clinic' }}</div>
              </div>
            </div>

            <div class="flex items-center gap-4 p-6 rounded-2xl bg-stone-50 border border-stone-100">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-stone-500">Location</div>
                <div class="text-base font-bold text-stone-900 truncate max-w-[200px]">{{ cleanString(b?.complete_address?.city) || 'Karachi' }}</div>
              </div>
            </div>

            <div class="flex items-center gap-4 p-6 rounded-2xl bg-stone-50 border border-stone-100">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-phone-call" class="size-6" />
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-stone-500">Direct Line</div>
                <div class="text-base font-bold text-stone-900">{{ b?.phone || 'Available' }}</div>
              </div>
            </div>

            <div class="flex items-center gap-4 p-6 rounded-2xl bg-stone-50 border border-stone-100">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-stone-500">Consultation</div>
                <div class="text-base font-bold text-stone-900">Appointments Open</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold tracking-widest uppercase text-(--brand)">About the Practice</h2>
            <p class="text-3xl font-extrabold tracking-tight text-stone-900 sm:text-4xl">
              Committed to Your Oral Health and Comfort
            </p>
            <p class="text-lg text-stone-600">
              {{ cleanString(b?.title) || 'Bright Smile Dental Clinic' }} is a dedicated dental healthcare provider located in {{ cleanString(b?.complete_address?.city) || 'Karachi' }}. We provide patient-focused dental care in a welcoming and professional clinical setting.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Patient-Centric Care</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Every patient receives personalized attention and thorough consultation tailored to their specific dental requirements.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Professional Standards</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Maintained with high standards of clinical cleanliness, safety protocols, and modern dental practices.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Convenient Location</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Situated at {{ cleanString(b?.complete_address?.street) || 'Chand Bibi Rd' }}, {{ cleanString(b?.complete_address?.city) || 'Karachi' }} for easy accessibility.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold tracking-widest uppercase text-(--brand)">Our Offerings</h2>
            <p class="text-3xl font-extrabold tracking-tight text-stone-900 sm:text-4xl">
              Professional Dental Services
            </p>
            <p class="text-lg text-stone-600">
              Offering dedicated care and clinical procedures for your dental well-being.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="size-12 rounded-xl bg-white text-(--brand) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">General Dentistry</h3>
              <p class="text-stone-600 text-sm">
                Routine check-ups, cleanings, and preventative oral care to keep your smile healthy and strong.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="size-12 rounded-xl bg-white text-(--brand) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Restorative Care</h3>
              <p class="text-stone-600 text-sm">
                Treatments designed to restore dental function, repair damaged teeth, and improve oral health.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="size-12 rounded-xl bg-white text-(--brand) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-heart" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Consultation & Advice</h3>
              <p class="text-stone-600 text-sm">
                Expert professional guidance on daily oral hygiene routines and specialized dental procedures.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                <span>Find Us</span>
              </div>
              <h2 class="text-3xl font-extrabold tracking-tight text-stone-900 sm:text-4xl">
                Clinic Location & Directions
              </h2>
              <p class="text-stone-600">
                Visit our clinic located conveniently in {{ cleanString(b?.complete_address?.borough) || cleanString(b?.complete_address?.city) || 'Karachi' }}.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <div class="font-semibold text-stone-900">Address</div>
                    <div class="text-stone-600 text-sm">{{ cleanString(b?.address) || 'Chand Bibi Rd, Karachi, Pakistan' }}</div>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <div class="font-semibold text-stone-900">Phone</div>
                    <a :href="`tel:${b.phone}`" class="text-stone-600 text-sm hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a :href="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors">
                  <span>Get Directions</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden shadow-lg border border-stone-200 bg-white">
                <iframe 
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="false" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-stone-400">
                  <span>Map view unavailable</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold tracking-widest uppercase text-(--brand)">Questions & Answers</h2>
            <p class="text-3xl font-extrabold tracking-tight text-stone-900 sm:text-4xl">
              Frequently Asked Questions
            </p>
            <p class="text-lg text-stone-600">
              Find answers to common questions about our dental clinic.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white transition-all">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can easily book an appointment by calling us directly at {{ b?.phone || 'our listed phone number' }} or by using our online contact form on this page.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white transition-all">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                Our clinic is located at {{ cleanString(b?.address) || 'Chand Bibi Rd, Karachi, Pakistan' }}. You can check the map section for exact directions.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white transition-all">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>What services do you provide?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We provide professional dental clinic services including general dentistry, preventative care, and patient consultations.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white transition-all">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>How can I contact the clinic in case of queries?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can reach us by phone at {{ b?.phone || 'our contact number' }} or submit an enquiry using the contact form below.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-mail" class="size-4" />
                <span>Get in Touch</span>
              </div>
              <h2 class="text-3xl font-extrabold tracking-tight text-stone-900 sm:text-4xl">
                Contact Our Clinic
              </h2>
              <p class="text-stone-600">
                Have questions or want to schedule an appointment? Reach out to us directly or send a message through the form.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-stone-500 uppercase">Phone</div>
                    <a v-if="b?.phone" :href="`tel:${b.phone}`" class="font-bold text-stone-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-stone-500 uppercase">Address</div>
                    <div class="font-bold text-stone-900 text-sm">{{ cleanString(b?.address) || 'Chand Bibi Rd, Karachi, Pakistan' }}</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-sm">
                <form @submit.prevent="handleFormSubmit" class="space-y-6">
                  
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-stone-900">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        placeholder="John Doe"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-stone-900">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="form.email" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-stone-900">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="form.phone" 
                      maxlength="30"
                      placeholder="+92 300 1234567"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-stone-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      maxlength="2000"
                      rows="4"
                      placeholder="Please write your enquiry or appointment request here..."
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    ></textarea>
                  </div>

                  <div v-if="formMessage" aria-live="polite" :class="['p-4 rounded-xl text-sm font-medium', formStatus === 'error' ? 'bg-red-50 text-red-700' : 'bg-emerald-50 text-emerald-700']">
                    {{ formMessage }}
                  </div>

                  <div class="space-y-3">
                    <button 
                      type="submit" 
                      class="w-full py-3.5 px-6 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm transition-colors text-base"
                    >
                      Send Message via Email App
                    </button>
                    <p class="text-xs text-stone-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                </form>
              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-stone-800">
          <div class="space-y-4">
            <div class="flex items-center gap-2 text-white font-bold text-lg">
              <UIcon name="i-lucide-activity" class="size-6 text-(--brand)" />
              <span>{{ b?.title || 'Bright Smile Dental Clinic' }}</span>
            </div>
            <p class="text-sm text-stone-400">
              Professional dental care and patient consultation services in {{ cleanString(b?.complete_address?.city) || 'Karachi' }}.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-white font-semibold text-sm">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-white font-semibold text-sm">Contact Information</div>
            <p class="text-sm">{{ cleanString(b?.address) || 'Chand Bibi Rd, Karachi, Pakistan' }}</p>
            <p v-if="b?.phone" class="text-sm">Phone: <a :href="`tel:${b.phone}`" class="text-white hover:underline">{{ b.phone }}</a></p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <div>&copy; {{ currentYear }} {{ b?.title || 'Bright Smile Dental Clinic' }}. All rights reserved.</div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 py-3 bg-stone-100 hover:bg-stone-200 rounded-xl font-semibold text-stone-900 text-sm transition-colors">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 bg-(--brand) hover:bg-(--brand-dark) rounded-xl font-semibold text-white text-sm shadow-xs transition-colors">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Appointment</span>
      </a>
    </div>

  </div>
</template>
