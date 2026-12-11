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

// Defensive helper functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function formatPhoneForTel(phoneStr: string): string {
  return phoneStr.replace(/[^\d+]/g, '')
}

// Data fetching with fallback
const embeddedData = {
  longitude: 67.0066351,
  input_id: '06f41761-8c0e-4c16-99cc-bd9b4455dcb0',
  link: 'https://www.google.com/maps/place/Bright+Smile+Dental+Clinic/data=!4m7!3m6!1s0x3eb33f007511d5dd:0x97a61d14b7b2cf3a!8m2!3d24.8579684!4d67.0066351!16s%2Fg%2F11p30hs7fw!19sChIJ3dURdQA_sz4ROs-ytxQdppc?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  cid: '10927453520679587642',
  title: 'Bright Smile Dental Clinic',
  categories: ['Dental clinic'],
  category: 'Dental clinic',
  address: 'V254+6M3 Bright Smile Dental Clinic, Chand Bibi Rd, Nanak Wara Adhumal Oodharam Quarter, Karachi, Pakistan',
  open_hours: {},
  popular_times: {},
  web_site: '',
  phone: '+92 345 6130148',
  plus_code: '',
  review_count: 0,
  review_rating: 0,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 0, '5': 0 },
  latitude: 24.857968399999997,
  longtitude: 67.0066351,
  status: '',
  description: '',
  reviews_link: '',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfyEd3ixYDVLk3W8G1PMoEhDUvxhJgHI0L-8qmqDDoLwOQZdN0W4ikLvnZLgHdGQG4L904R4ICDdP-Kx6iN4enCz1TbjLT90kFZ0T3c3e0qLV94HiCDroBjKkX8ef_oOiKQW_i7Wlo_MC6c=w408-h906-k-no',
  timezone: 'Asia/Karachi',
  price_range: '',
  data_id: '0x3eb33f007511d5dd:0x97a61d14b7b2cf3a',
  street_view_url: '',
  place_id: 'ChIJ3dURdQA_sz4ROs-ytxQdppc',
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: '', source: '' },
  owner: { id: '', name: 'Bright Smile Dental Clinic (Owner)', link: '' },
  complete_address: {
    borough: 'Nanak Wara Adhumal Oodharam Quarter',
    street: 'V254+6M3, Chand Bibi Rd',
    city: 'Karachi',
    postal_code: '',
    state: '',
    country: 'PK'
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [],
  user_reviews_extended: null,
  emails: null
}

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || embeddedData)

// Normalized Business Properties
const title = computed(() => cleanString(b.value?.title) || 'Bright Smile Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const phone = computed(() => cleanString(b.value?.phone) || '+92 345 6130148')
const telHref = computed(() => `tel:${formatPhoneForTel(phone.value)}`)
const rawAddress = computed(() => cleanString(b.value?.address))

const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Nanak Wara Adhumal Oodharam Quarter')
const street = computed(() => cleanString(b.value?.complete_address?.street) || 'Chand Bibi Rd')
const country = computed(() => cleanString(b.value?.complete_address?.country) || 'PK')

const displayAddress = computed(() => {
  const parts = [street.value, borough.value, city.value, country.value].filter(Boolean)
  return parts.length > 0 ? parts.join(', ') : rawAddress.value || 'Chand Bibi Rd, Karachi, Pakistan'
})

const mapsUrl = computed(() => {
  const url = cleanString(b.value?.link)
  if (url && (url.startsWith('http://') || url.startsWith('https://'))) return url
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(displayAddress.value)}`
})

const mapIframeUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(displayAddress.value)}&z=15&output=embed`
})

const thumbnailImg = computed(() => {
  const url = cleanString(b.value?.thumbnail)
  if (url && (url.startsWith('http://') || url.startsWith('https://'))) return url
  return ''
})

const emailsList = computed(() => safeArray<string>(b.value?.emails).map(cleanString).filter(Boolean))
const primaryEmail = computed(() => emailsList.value[0] || '')

// Images List
const imageSources = computed(() => {
  const list: string[] = []
  if (thumbnailImg.value) list.push(thumbnailImg.value)
  const imgs = safeArray<string>(b.value?.images)
  for (const item of imgs) {
    const s = cleanString(item)
    if (s && !list.includes(s) && (s.startsWith('http://') || s.startsWith('https://'))) {
      list.push(s)
    }
  }
  return list
})

const imageLoadError = ref<Record<string, boolean>>({})
function handleImageError(src: string) {
  imageLoadError.value[src] = true
}

// SEO Setup
useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional dental clinic offering comprehensive oral healthcare on ${street.value}, ${borough.value}, ${city.value}. Contact us at ${phone.value} for appointments.`,
  ogTitle: `${title.value} | ${category.value} in ${city.value}`,
  ogDescription: `Comprehensive dental care, preventive checkups, and hygiene services at ${title.value} in ${city.value}. Call ${phone.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value} in ${city.value}`,
  twitterDescription: `Comprehensive dental care and oral health consultations at ${title.value} in ${city.value}.`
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
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: street.value,
      addressLocality: city.value,
      addressRegion: borough.value,
      addressCountry: country.value
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: safeNumber(b.value?.latitude) ?? undefined,
      longitude: (safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude)) ?? undefined
    },
    url: mapsUrl.value
  })
])

// Mobile Menu State
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Contact Form Reactive State
const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const submitStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''
  let isValid = true

  const trimmedName = cleanString(formState.name)
  if (!trimmedName) {
    formErrors.name = 'Please enter your full name.'
    isValid = false
  } else if (trimmedName.length > 100) {
    formErrors.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const trimmedEmail = cleanString(formState.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.email = 'Please enter a valid email address.'
    isValid = false
  } else if (!emailRegex.test(trimmedEmail) || trimmedEmail.length > 254) {
    formErrors.email = 'Please enter a valid email address.'
    isValid = false
  }

  const trimmedMessage = formState.message.trim()
  if (!trimmedMessage) {
    formErrors.message = 'Please write your enquiry or message.'
    isValid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  // Silent bot rejection for honeypot
  if (formState.website) {
    submitStatus.value = 'success'
    formFeedbackMessage.value = 'Thank you! Your message preparation is ready.'
    return
  }

  if (!validateForm()) {
    submitStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the errors above before submitting.'
    return
  }

  submitStatus.value = 'sending'

  const senderName = cleanString(formState.name)
  const senderEmail = cleanString(formState.email)
  const senderPhone = cleanString(formState.phone)
  const senderMsg = formState.message.trim()

  const recipient = primaryEmail.value || 'clinic-enquiries@brightsmile.local'
  const subject = `Enquiry from ${senderName} via Website`
  const bodyText = `Name: ${senderName}\nEmail: ${senderEmail}${senderPhone ? `\nPhone: ${senderPhone}` : ''}\n\nMessage:\n${senderMsg}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    submitStatus.value = 'success'
    if (primaryEmail.value) {
      formFeedbackMessage.value = `Your email application has been launched to send this message to ${primaryEmail.value}. If it did not open automatically, please contact us directly by phone at ${phone.value}.`
    } else {
      formFeedbackMessage.value = `Your email client has been opened with your enquiry prefilled. You can also call us directly at ${phone.value} for immediate scheduling.`
    }
  } catch (err) {
    submitStatus.value = 'error'
    formFeedbackMessage.value = `Unable to launch your default email client. Please call us directly at ${phone.value}.`
  }
}

// Services Data (Truthful to Dental Clinic Category)
const dentalServices = [
  {
    icon: 'i-lucide-stethoscope',
    title: 'Dental Consultations & Diagnostics',
    description: 'Comprehensive oral health assessments, professional examinations, and personalized treatment planning for optimal dental care.'
  },
  {
    icon: 'i-lucide-sparkles',
    title: 'Preventive & Oral Hygiene Care',
    description: 'Routine dental prophylaxis, plaque removal, fluoride treatments, and patient education to maintain strong teeth and gums.'
  },
  {
    icon: 'i-lucide-shield-check',
    title: 'Restorative Dental Treatments',
    description: 'Effective treatments for tooth decay, cavity restoration, structural repairs, and protection of natural tooth anatomy.'
  },
  {
    icon: 'i-lucide-smile',
    title: 'General Oral Healthcare',
    description: 'Dedicated patient-focused care aimed at resolving dental discomfort, maintaining oral hygiene, and creating healthy smiles.'
  }
]

// FAQ Items
const faqList = [
  {
    question: `Where is ${title.value} located?`,
    answer: `${title.value} is situated on ${street.value}, located within ${borough.value}, ${city.value}, ${country.value}. You can easily reach us via Chand Bibi Road.`
  },
  {
    question: 'How do I schedule a dental consultation?',
    answer: `You can call us directly at ${phone.value} to arrange a consultation or inquiry about current clinic schedules.`
  },
  {
    question: 'What types of dental services are available at the clinic?',
    answer: `As a specialized ${category.value}, we offer general dentistry consultations, preventive care, routine oral hygiene guidance, and diagnostic examinations.`
  },
  {
    question: 'How can I get directions to the clinic?',
    answer: 'You can use the interactive map or the Google Maps link on this page to get step-by-step navigation directly to our address in Karachi.'
  }
]
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    :style="{
      '--brand': '#0e7490',
      '--brand-dark': '#155e75',
      '--brand-soft': '#ecfeff',
      '--brand-ink': '#0e7490'
    }"
  >
    <!-- Skip to Content Link for Accessibility -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:font-semibold focus:rounded-lg focus:shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand Name -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 font-bold border border-(--brand)/20 group-hover:bg-(--brand) group-hover:text-white transition-colors">
            <UIcon name="i-lucide-smile" class="size-6" />
          </div>
          <div>
            <span class="text-xl font-bold tracking-tight text-slate-900 block leading-tight">{{ title }}</span>
            <span class="text-xs font-medium text-slate-500 block">{{ category }} • {{ city }}</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2 text-sm font-medium text-slate-700">
          <a href="#about" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand)">About Us</a>
          <a href="#services" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand)">Services</a>
          <a href="#highlights" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand)">Clinic Care</a>
          <a href="#location" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand)">Location</a>
          <a href="#faq" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand)">FAQ</a>
          <a href="#contact" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand)">Contact</a>
        </nav>

        <!-- Desktop Call CTA Button -->
        <div class="hidden md:flex items-center gap-3">
          <a
            :href="telHref"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs hover:bg-(--brand-dark) transition-all active:scale-95 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-xl text-slate-700 hover:text-(--brand-ink) hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-2 shadow-lg"
      >
        <a
          href="#about"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-colors"
          @click="closeMobileMenu"
        >
          About Us
        </a>
        <a
          href="#services"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-colors"
          @click="closeMobileMenu"
        >
          Services & Specialties
        </a>
        <a
          href="#highlights"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-colors"
          @click="closeMobileMenu"
        >
          Clinic Care Highlights
        </a>
        <a
          href="#location"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-colors"
          @click="closeMobileMenu"
        >
          Location & Directions
        </a>
        <a
          href="#faq"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-colors"
          @click="closeMobileMenu"
        >
          Frequently Asked Questions
        </a>
        <a
          href="#contact"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-colors"
          @click="closeMobileMenu"
        >
          Contact & Bookings
        </a>
        <div class="pt-2">
          <a
            :href="telHref"
            class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-(--brand) text-white font-semibold text-base shadow-xs hover:bg-(--brand-dark) transition-colors"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call Clinic Now</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Area -->
    <main id="main-content">
      <!-- 2. Hero Section -->
      <section id="hero" class="relative overflow-hidden bg-gradient-to-b from-cyan-50/70 via-slate-50 to-slate-50 pt-12 pb-16 md:pt-20 md:pb-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Hero Left Column: Headline & Action -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) border border-(--brand)/20 text-(--brand-ink) text-xs sm:text-sm font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4 shrink-0" />
                <span>{{ category }} • {{ city }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight sm:leading-tight">
                {{ title }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Providing dedicated dental consultations, preventive oral healthcare, and patient-centered treatment on Chand Bibi Road in Karachi.
              </p>

              <!-- Address & Phone Quick Bar -->
              <div class="flex flex-col sm:flex-row sm:items-center gap-4 text-sm text-slate-700 bg-white/80 backdrop-blur-xs p-4 rounded-2xl border border-slate-200/80 shadow-xs max-w-xl">
                <div class="flex items-start gap-2.5">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <span class="leading-snug">{{ displayAddress }}</span>
                </div>
                <div class="hidden sm:block h-8 w-px bg-slate-200 shrink-0"></div>
                <div class="flex items-center gap-2 shrink-0">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0" />
                  <a :href="telHref" class="font-semibold text-slate-900 hover:text-(--brand-ink) transition-colors">{{ phone }}</a>
                </div>
              </div>

              <!-- Action Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  :href="telHref"
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-4 rounded-xl bg-(--brand) text-white font-bold text-base shadow-md hover:bg-(--brand-dark) transition-all active:scale-98 text-center"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call to Schedule Visit</span>
                </a>
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-4 rounded-xl bg-white text-slate-800 font-semibold text-base border border-slate-300 shadow-xs hover:bg-slate-100 hover:border-slate-400 transition-all text-center"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 text-(--brand-ink)" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero Right Column: Graphic Card / Visual Feature -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Decorative background blur -->
                <div class="absolute -inset-2 bg-gradient-to-r from-teal-400 to-cyan-600 rounded-3xl blur-xl opacity-20 transform -rotate-1"></div>

                <div class="relative bg-white rounded-3xl p-6 sm:p-8 shadow-xl border border-slate-100 space-y-6">
                  <!-- Thumbnail Image or Visual Fallback -->
                  <div class="relative aspect-4/3 rounded-2xl overflow-hidden bg-slate-100 border border-slate-200/60">
                    <img
                      v-if="thumbnailImg && !imageLoadError[thumbnailImg]"
                      :src="thumbnailImg"
                      :alt="`${title} facility in ${city}`"
                      width="600"
                      height="450"
                      decoding="async"
                      loading="eager"
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                      class="w-full h-full object-cover"
                      @error="handleImageError(thumbnailImg)"
                    />
                    <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 bg-gradient-to-br from-cyan-50 to-teal-100 text-teal-800">
                      <UIcon name="i-lucide-smile" class="size-16 text-(--brand-ink) mb-3" />
                      <span class="font-bold text-xl text-center text-slate-900">{{ title }}</span>
                      <span class="text-sm text-slate-600 mt-1 text-center">{{ category }} • {{ borough }}</span>
                    </div>
                  </div>

                  <!-- Quick Stats / Highlights Card -->
                  <div class="grid grid-cols-2 gap-4">
                    <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                      <div class="flex items-center gap-2 text-(--brand-ink) mb-1 font-bold text-sm">
                        <UIcon name="i-lucide-check-circle" class="size-4" />
                        <span>Direct Booking</span>
                      </div>
                      <p class="text-xs text-slate-600">Immediate telephone assistance for consultations.</p>
                    </div>
                    <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                      <div class="flex items-center gap-2 text-(--brand-ink) mb-1 font-bold text-sm">
                        <UIcon name="i-lucide-map-pin" class="size-4" />
                        <span>Karachi Location</span>
                      </div>
                      <p class="text-xs text-slate-600">Conveniently situated in Nanak Wara Quarter.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Business Highlights Section -->
      <section id="highlights" class="py-12 bg-white border-y border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50/80 border border-slate-100">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <div>
                <h3 class="text-base font-bold text-slate-900">Professional Dental Care</h3>
                <p class="text-sm text-slate-600 mt-1">Focused on oral hygiene, routine dental checkups, and diagnostic consultations.</p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50/80 border border-slate-100">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map" class="size-6" />
              </div>
              <div>
                <h3 class="text-base font-bold text-slate-900">Accessible Location</h3>
                <p class="text-sm text-slate-600 mt-1">Located on Chand Bibi Road in Nanak Wara Adhumal Oodharam Quarter, Karachi.</p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50/80 border border-slate-100">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-phone" class="size-6" />
              </div>
              <div>
                <h3 class="text-base font-bold text-slate-900">Direct Telephone Scheduling</h3>
                <p class="text-sm text-slate-600 mt-1">Speak directly with clinic staff to confirm operating hours and schedule your visit.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. About Section -->
      <section id="about" class="py-16 md:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-100 text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                About The Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Dedicated Dental Care for Patients in Karachi
              </h2>
              <div class="space-y-4 text-slate-600 text-base leading-relaxed text-pretty">
                <p>
                  <strong class="text-slate-900">{{ title }}</strong> is a dedicated oral healthcare facility situated in Karachi, Pakistan. Our clinic prioritizes patient comfort, comprehensive oral health evaluations, and effective dental treatments tailored to maintain your smile.
                </p>
                <p>
                  Conveniently positioned in Nanak Wara Adhumal Oodharam Quarter on Chand Bibi Road, we provide an accessible location for local residents seeking routine examinations, preventative dental guidance, and general oral healthcare services.
                </p>
              </div>
              <div class="pt-2 flex flex-wrap gap-4">
                <div class="flex items-center gap-2 text-sm font-semibold text-slate-800">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink)" />
                  <span>Oral Examinations</span>
                </div>
                <div class="flex items-center gap-2 text-sm font-semibold text-slate-800">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink)" />
                  <span>Preventive Healthcare</span>
                </div>
                <div class="flex items-center gap-2 text-sm font-semibold text-slate-800">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink)" />
                  <span>Patient Consultations</span>
                </div>
              </div>
            </div>

            <!-- About Decorative Box / Card -->
            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200/80 space-y-6">
                <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-info" class="size-5 text-(--brand-ink)" />
                  <span>Clinic Overview & Information</span>
                </h3>

                <dl class="divide-y divide-slate-100 text-sm">
                  <div class="py-3.5 grid grid-cols-3 gap-4">
                    <dt class="font-medium text-slate-500">Clinic Name</dt>
                    <dd class="col-span-2 font-semibold text-slate-900">{{ title }}</dd>
                  </div>
                  <div class="py-3.5 grid grid-cols-3 gap-4">
                    <dt class="font-medium text-slate-500">Category</dt>
                    <dd class="col-span-2 font-semibold text-slate-900">{{ category }}</dd>
                  </div>
                  <div class="py-3.5 grid grid-cols-3 gap-4">
                    <dt class="font-medium text-slate-500">City & Region</dt>
                    <dd class="col-span-2 font-semibold text-slate-900">{{ city }}, Pakistan</dd>
                  </div>
                  <div class="py-3.5 grid grid-cols-3 gap-4">
                    <dt class="font-medium text-slate-500">Neighborhood</dt>
                    <dd class="col-span-2 text-slate-800">{{ borough }}</dd>
                  </div>
                  <div class="py-3.5 grid grid-cols-3 gap-4">
                    <dt class="font-medium text-slate-500">Address</dt>
                    <dd class="col-span-2 text-slate-800">{{ displayAddress }}</dd>
                  </div>
                  <div class="py-3.5 grid grid-cols-3 gap-4">
                    <dt class="font-medium text-slate-500">Phone</dt>
                    <dd class="col-span-2 font-semibold text-(--brand-ink)">
                      <a :href="telHref" class="hover:underline">{{ phone }}</a>
                    </dd>
                  </div>
                </dl>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Services / Offerings Section -->
      <section id="services" class="py-16 md:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Dental Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
              Oral Health Solutions & Dental Consultations
            </h2>
            <p class="text-slate-600 text-base leading-relaxed text-pretty">
              We offer essential dental care services designed to protect your teeth, diagnose oral health concerns, and promote long-term dental wellness.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="(service, idx) in dentalServices"
              :key="idx"
              class="p-8 rounded-3xl bg-slate-50 border border-slate-200/80 hover:border-(--brand)/40 hover:shadow-md transition-all space-y-4"
            >
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Gallery Section (If Available) -->
      <section v-if="imageSources.length > 0" id="gallery" class="py-16 md:py-24 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-2xl mx-auto space-y-3">
            <h2 class="text-3xl font-extrabold text-slate-900">Clinic Imagery</h2>
            <p class="text-slate-600 text-sm">Visual preview of {{ title }} in Karachi.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(imgSrc, idx) in imageSources.slice(0, 6)"
              :key="idx"
              class="relative aspect-4/3 rounded-2xl overflow-hidden bg-slate-200 border border-slate-300/80 shadow-xs"
            >
              <img
                v-if="!imageLoadError[imgSrc]"
                :src="imgSrc"
                :alt="`${title} photo ${idx + 1}`"
                width="400"
                height="300"
                decoding="async"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                @error="handleImageError(imgSrc)"
              />
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-4 bg-slate-100 text-slate-400">
                <UIcon name="i-lucide-image" class="size-10 mb-2" />
                <span class="text-xs">Photo unavailable</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 7. Why Choose Us Section -->
      <section class="py-16 md:py-24 bg-white border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                Why Visit Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Patient-Centered Approach & Accessible Dental Care
              </h2>
              <p class="text-slate-600 text-base leading-relaxed text-pretty">
                We believe in straightforward, reliable dental care that helps you maintain healthy teeth and gums in a supportive clinical environment.
              </p>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-base">Karachi Neighborhood Location</h3>
                <p class="text-slate-600 text-xs sm:text-sm leading-relaxed">Situated in Nanak Wara Adhumal Oodharam Quarter for local patient convenience.</p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-base">Direct Phone Access</h3>
                <p class="text-slate-600 text-xs sm:text-sm leading-relaxed">Call our direct telephone line at {{ phone }} to ask questions or arrange appointments.</p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-shield-check" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-base">Comprehensive Oral Health</h3>
                <p class="text-slate-600 text-xs sm:text-sm leading-relaxed">Focusing on diagnostic checkups, tooth preservation, and preventive care guidance.</p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-base">Patient Guidance</h3>
                <p class="text-slate-600 text-xs sm:text-sm leading-relaxed">Clear instructions and consultations regarding oral hygiene routines and dental wellness.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 8. Mid-Page Call to Action Band -->
      <section class="py-16 bg-gradient-to-r from-cyan-900 to-teal-900 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-balance">
            Need a Dental Consultation in Karachi?
          </h2>
          <p class="text-cyan-100 text-base sm:text-lg max-w-2xl mx-auto text-pretty">
            Contact {{ title }} today at {{ phone }} to confirm appointment availability and speak with clinic staff.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-4">
            <a
              :href="telHref"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-white text-slate-900 font-bold text-base shadow-lg hover:bg-cyan-50 transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
              <span>Call {{ phone }}</span>
            </a>
            <a
              :href="mapsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-cyan-800/80 text-white font-semibold text-base border border-cyan-700/80 hover:bg-cyan-800 transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5" />
              <span>View Map & Address</span>
            </a>
          </div>
        </div>
      </section>

      <!-- 10. Operating Schedule Section -->
      <section id="hours" class="py-16 md:py-24 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-3xl p-8 sm:p-10 shadow-sm border border-slate-200/80 space-y-6">
            <div class="text-center space-y-2">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mx-auto mb-3">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900">Clinic Schedule & Hours</h2>
              <p class="text-slate-600 text-sm max-w-md mx-auto">
                Operating hours may vary based on practitioner availability. Please call prior to visiting.
              </p>
            </div>

            <div class="p-4 rounded-2xl bg-cyan-50/80 border border-cyan-100 text-center space-y-2">
              <p class="text-sm font-semibold text-slate-800">
                To confirm current daily opening hours or schedule an appointment:
              </p>
              <a :href="telHref" class="inline-flex items-center gap-2 font-bold text-base text-(--brand-ink) hover:underline">
                <UIcon name="i-lucide-phone" class="size-4" />
                <span>Call {{ phone }}</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- 11. Location & Map Section -->
      <section id="location" class="py-16 md:py-24 bg-white border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-2xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Find Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">Clinic Location & Directions</h2>
            <p class="text-slate-600 text-sm sm:text-base">Visit {{ title }} on Chand Bibi Road in Karachi.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Address & Directions Panel -->
            <div class="lg:col-span-5 bg-slate-50 p-8 rounded-3xl border border-slate-200/80 space-y-6">
              <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                <span>Address Details</span>
              </h3>

              <div class="space-y-4 text-slate-700 text-sm">
                <div>
                  <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">Clinic Address</span>
                  <p class="font-medium leading-relaxed">{{ displayAddress }}</p>
                </div>

                <div>
                  <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">Quarter / Area</span>
                  <p class="font-medium text-slate-900">{{ borough }}</p>
                </div>

                <div>
                  <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">Telephone</span>
                  <a :href="telHref" class="font-semibold text-(--brand-ink) hover:underline text-base">{{ phone }}</a>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-200">
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-slate-100 rounded-3xl overflow-hidden border border-slate-200/80 shadow-xs h-96 lg:h-[420px] relative">
              <iframe
                :src="mapIframeUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen="false"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map location of ${title}`"
                class="w-full h-full"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- 12. FAQ Section -->
      <section id="faq" class="py-16 md:py-24 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Questions & Answers
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">Frequently Asked Questions</h2>
            <p class="text-slate-600 text-sm">Common questions regarding visits and clinic information.</p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base sm:text-lg focus:outline-hidden">
                <span>{{ item.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform shrink-0 ml-4" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-4">
                {{ item.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- 13. Contact Section -->
      <section id="contact" class="py-16 md:py-24 bg-white border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-2xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Get In Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">Contact {{ title }}</h2>
            <p class="text-slate-600 text-sm sm:text-base">Reach out directly via phone or send an inquiry through the form below.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Left Column: Direct Contact Info Cards -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-slate-50 p-6 rounded-3xl border border-slate-200/80 space-y-6">
                <h3 class="text-lg font-bold text-slate-900">Direct Communication</h3>

                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-1">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs font-medium text-slate-500">Phone Contact</span>
                      <a :href="telHref" class="text-base font-bold text-slate-900 hover:text-(--brand-ink) transition-colors">{{ phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-1">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs font-medium text-slate-500">Clinic Address</span>
                      <p class="text-sm font-semibold text-slate-900 leading-snug">{{ displayAddress }}</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Column: Contact Form -->
            <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200/80">
              <form @submit.prevent="handleFormSubmit" class="space-y-5" aria-labelledby="form-heading" novalidate>
                <div>
                  <h3 id="form-heading" class="text-xl font-bold text-slate-900">Send an Enquiry</h3>
                  <p class="text-xs text-slate-500 mt-1">Fill in your details to prepare an inquiry message for the clinic.</p>
                </div>

                <!-- Honeypot Input -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-honeypot">Website</label>
                  <input
                    id="website-honeypot"
                    v-model="formState.website"
                    type="text"
                    name="website"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <!-- Name Input -->
                <div>
                  <label for="contact-name" class="block text-sm font-semibold text-slate-700 mb-1">
                    Your Name <span class="text-red-500">*</span>
                  </label>
                  <input
                    id="contact-name"
                    v-model="formState.name"
                    type="text"
                    name="name"
                    autocomplete="name"
                    required
                    maxlength="100"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1">{{ formErrors.name }}</p>
                </div>

                <!-- Email Input -->
                <div>
                  <label for="contact-email" class="block text-sm font-semibold text-slate-700 mb-1">
                    Your Email <span class="text-red-500">*</span>
                  </label>
                  <input
                    id="contact-email"
                    v-model="formState.email"
                    type="email"
                    name="email"
                    autocomplete="email"
                    required
                    maxlength="254"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    :aria-invalid="!!formErrors.email"
                    :aria-describedby="formErrors.email ? 'email-error' : undefined"
                  />
                  <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1">{{ formErrors.email }}</p>
                </div>

                <!-- Phone Input (Optional) -->
                <div>
                  <label for="contact-phone" class="block text-sm font-semibold text-slate-700 mb-1">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input
                    id="contact-phone"
                    v-model="formState.phone"
                    type="tel"
                    name="tel"
                    autocomplete="tel"
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                  />
                </div>

                <!-- Message Input -->
                <div>
                  <label for="contact-message" class="block text-sm font-semibold text-slate-700 mb-1">
                    Message <span class="text-red-500">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    v-model="formState.message"
                    name="message"
                    rows="4"
                    required
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 mt-1">{{ formErrors.message }}</p>
                </div>

                <p class="text-xs text-slate-500">
                  This form opens your email app with your message ready to send.
                </p>

                <!-- Feedback Message -->
                <div
                  v-if="formFeedbackMessage"
                  class="p-4 rounded-xl text-xs sm:text-sm"
                  :class="submitStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'"
                  aria-live="polite"
                >
                  {{ formFeedbackMessage }}
                </div>

                <!-- Submit Button -->
                <button
                  type="submit"
                  :disabled="submitStatus === 'sending'"
                  class="w-full h-12 inline-flex items-center justify-center gap-2 px-6 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-xs hover:bg-(--brand-dark) disabled:opacity-50 transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                >
                  <UIcon name="i-lucide-send" class="size-4" />
                  <span>Prepare Email Message</span>
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- 14. Footer -->
    <footer class="bg-slate-900 text-slate-300 pt-16 pb-24 md:pb-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8">
          <!-- Col 1: Brand -->
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-smile" class="size-5" />
              </div>
              <span class="text-xl font-bold text-white tracking-tight">{{ title }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-sm leading-relaxed">
              Specialized dental clinic providing oral consultations and preventive care on Chand Bibi Road in Karachi, Pakistan.
            </p>
          </div>

          <!-- Col 2: Navigation Links -->
          <div class="md:col-span-3 space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-400">Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Services</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Care Highlights</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <!-- Col 3: Contact Info -->
          <div class="md:col-span-4 space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-400">Contact Details</h4>
            <div class="space-y-2 text-sm text-slate-300">
              <p><strong class="text-slate-400">Phone:</strong> <a :href="telHref" class="hover:underline text-white">{{ phone }}</a></p>
              <p><strong class="text-slate-400">Address:</strong> {{ displayAddress }}</p>
              <p><strong class="text-slate-400">City:</strong> {{ city }}, {{ country }}</p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 text-center md:text-left flex flex-col md:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Dental Clinic in {{ city }}, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- 15. Mobile Sticky Bottom Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a
          :href="telHref"
          class="inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-xs active:scale-95 transition-transform"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Clinic</span>
        </a>
        <a
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-100 text-slate-900 font-bold text-sm border border-slate-300 active:scale-95 transition-transform"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink)" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
