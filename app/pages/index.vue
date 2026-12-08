<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  longitude: 67.0011364,
  input_id: "446601e5-aa63-4d9b-8bf1-4a90b184042b",
  link: "https://www.google.com/maps/place/Noor+Khan+dental+clinic/data=!4m7!3m6!1s0x3eb341004e17897d:0xb7529bb1576d8062!8m2!3d24.8607343!4d67.0011364!16s%2Fg%2F11xp4ckyf2!19sChIJfYkXTgBBsz4RYoBtV7GbUrc?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "13209791843009396834",
  title: "Noor Khan dental clinic",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "Plot #46, Noor Khan dental clinic, opp. fire bregad office, Napier Quarter, Karachi, Pakistan",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 345 2793790",
  plus_code: "V262+7F Napier Quarter, Karachi, Pakistan",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
  latitude: 24.860734299999997,
  longtitude: 67.0011364,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeJLNHYDuEYwN7lpsfayzbHQSr6FuREhOpqblnNq26Y97cOweWB_wUHafBSOomt3hd9XxRLTFGLCcItav7xG7FX6vXc5s-ys5syRC1_zzqgUNVt2r_U1Gs8qWE98v7YvOnVmTIzMVD2z4GY=w408-h306-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x3eb341004e17897d:0xb7529bb1576d8062",
  street_view_url: "",
  place_id: "ChIJfYkXTgBBsz4RYoBtV7GbUrc",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: { id: "106258120418075548228", name: "Noor Khan dental clinic (Owner)", link: "https://www.google.com/maps/contrib/106258120418075548228" },
  complete_address: { borough: "Napier Quarter", street: "Plot #46, opp. fire bregad office", city: "Karachi", postal_code: "", state: "", country: "PK" },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "Hameed Iqbal",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocISdW9dUC0vDR7gPgJWuxcsUpkhC9ruIKaSd1MOpUPflOkPAg=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Very experienced and professional person\nHaving good moral and dental",
      Images: null,
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xSMWVIVm1PSEZtUzJwV1gwcGZVVFpWZVVoaFpFRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/117341341397804435880/reviews?hl=en-US",
      posted_at_unix_micros: 1753814317068320,
      updated_at_unix_micros: 1753814317068320,
      language: "en",
      translated_lang: "",
      text_original: "Very experienced and professional person\nHaving good moral and dental",
      text_translated: "",
      published_at: "2025-07-29T18:38:37.06832Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

const b = computed(() => liveData.value || fallbackData)

const cleanString = (value: unknown): string => {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

const safeArray = <T = unknown>(value: unknown): T[] => {
  return Array.isArray(value) ? value as T[] : []
}

const safeNumber = (value: unknown): number | null => {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const titleStr = computed(() => cleanString(b.value?.title) || 'Noor Khan Dental Clinic')
const categoryStr = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const cityStr = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const boroughStr = computed(() => cleanString(b.value?.complete_address?.borough) || '')
const addressStr = computed(() => cleanString(b.value?.address) || '')
const phoneStr = computed(() => cleanString(b.value?.phone) || '')
const ratingNum = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCountNum = computed(() => safeNumber(b.value?.review_count) || 1)
const thumbnailStr = computed(() => cleanString(b.value?.thumbnail) || '')

const pageTitle = computed(() => `${titleStr.value} | ${categoryStr.value} in ${cityStr.value}`)
const pageDesc = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc
  return `${titleStr.value} is a professional ${categoryStr.value.toLowerCase()} located in ${boroughStr.value ? boroughStr.value + ', ' : ''}${cityStr.value}. Providing dedicated dental care with professional expertise.`
})

useSeoMeta({
  title: pageTitle.value,
  description: pageDesc.value,
  ogTitle: pageTitle.value,
  ogDescription: pageDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle.value,
  twitterDescription: pageDesc.value
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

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

const mobileMenuOpen = ref(false)

const handleNavClick = () => {
  mobileMenuOpen.value = false
}

const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContactSubmit = () => {
  if (formState.value.website) {
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${phoneStr.value}.`
    return
  }

  const name = cleanString(formState.value.name)
  const email = cleanString(formState.value.email)
  const message = cleanString(formState.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please complete all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = cleanString(b.value?.emails?.[0]) || 'info@noorkhandental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(formState.value.phone) || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl

  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened with your message ready to send. If it did not, call us at ${phoneStr.value || 'our listed number'}.`
}

const currentWeekday = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = cleanString(b.value?.timezone) || undefined
    const today = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz }).format(new Date())
    currentWeekday.value = today
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentWeekday.value = days[new Date().getDay()]
  }
})

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return null
  return oh as Record<string, string[]>
})

const allReviews = computed(() => {
  const revs = safeArray(b.value?.user_reviews)
  const ext = safeArray(b.value?.user_reviews_extended)
  const combined = [...revs, ...ext]
  const map = new Map()
  for (const r of combined) {
    if (r && typeof r === 'object' && 'review_id' in r) {
      const id = (r as any).review_id || (r as any).Name
      if (id && !map.has(id)) {
        const text = cleanString((r as any).text_original) || cleanString((r as any).text_translated) || cleanString((r as any).Description)
        if (text) {
          map.set(id, { ...r, _cleanText: text })
        }
      }
    }
  }
  return Array.from(map.values()).slice(0, 6)
})

const lat = computed(() => safeNumber(b.value?.latitude))
const lon = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapEmbedUrl = computed(() => {
  if (lat.value !== null && lon.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lon.value}&z=15&output=embed`
  }
  if (addressStr.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addressStr.value)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (lat.value !== null && lon.value !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat.value},${lon.value}`
  }
  if (addressStr.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addressStr.value)}`
  }
  return ''
})
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-800 antialiased selection:bg-teal-100 selection:text-teal-900 font-sans" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 shadow-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="flex items-center gap-3 text-stone-900 font-bold text-xl tracking-tight focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
          <span class="flex items-center justify-center size-10 rounded-xl bg-(--brand-soft) text-(--brand)">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </span>
          <span class="truncate max-w-xs sm:max-w-md">{{ titleStr }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav aria-label="Main Navigation" class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phoneStr" :href="`tel:${phoneStr}`" class="inline-flex items-center gap-2 text-stone-900 font-semibold text-sm hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phoneStr }}</span>
          </a>
          <UButton v-if="phoneStr" :to="`tel:${phoneStr}`" color="neutral" variant="solid" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl shadow-xs">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2.5 text-stone-600 hover:text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-stone-200 px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="handleNavClick">About</a>
        <a href="#services" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="handleNavClick">Services</a>
        <a href="#reviews" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="handleNavClick">Reviews</a>
        <a href="#hours" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="handleNavClick">Hours</a>
        <a href="#location" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="handleNavClick">Location</a>
        <a href="#faq" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="handleNavClick">FAQ</a>
        <a href="#contact" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="handleNavClick">Contact</a>
        <div v-if="phoneStr" class="pt-3 border-t border-stone-100 flex flex-col gap-2">
          <a :href="`tel:${phoneStr}`" class="flex items-center gap-2 text-stone-900 font-semibold py-2">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            <span>{{ phoneStr }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative pt-16 pb-24 md:pt-24 md:pb-32 overflow-hidden bg-gradient-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-teal-100/80 text-teal-900 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4 text-(--brand)" />
                <span>Professional {{ categoryStr }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance leading-[1.1]">
                {{ titleStr }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 text-pretty max-w-2xl leading-relaxed">
                {{ pageDesc }}
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <UButton
                  v-if="phoneStr"
                  :to="`tel:${phoneStr}`"
                  color="neutral"
                  variant="solid"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-md transition-all hover:scale-[1.02]"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 mr-2" />
                  Call {{ phoneStr }}
                </UButton>
                
                <UButton
                  to="#contact"
                  color="neutral"
                  variant="outline"
                  size="xl"
                  class="border-stone-300 text-stone-700 hover:bg-stone-50 font-semibold px-8 py-4 rounded-xl"
                >
                  Send Enquiry
                </UButton>
              </div>

              <div class="pt-6 border-t border-stone-200/80 flex flex-wrap items-center gap-6 text-sm text-stone-600">
                <div v-if="ratingNum" class="flex items-center gap-2">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="font-bold text-stone-900">{{ ratingNum }}</span>
                  <span v-if="reviewCountNum" class="text-stone-500">({{ reviewCountNum }} verified review{{ reviewCountNum === 1 ? '' : 's' }})</span>
                </div>
                
                <div v-if="cityStr" class="flex items-center gap-1.5 text-stone-600">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ boroughStr ? boroughStr + ', ' : '' }}{{ cityStr }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl bg-stone-100 border border-stone-200/60">
                  <img
                    v-if="thumbnailStr"
                    :src="thumbnailStr"
                    :alt="titleStr"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-stethoscope" class="size-20 mb-4 opacity-80" />
                    <span class="font-bold text-lg text-center">{{ titleStr }}</span>
                  </div>
                </div>
                <!-- Floating badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-stone-100 hidden sm:flex items-center gap-3">
                  <div class="size-12 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Availability</p>
                    <p class="text-sm font-bold text-stone-900">Open 24 Hours</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-stone-900 text-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-stone-400 font-medium">Category</p>
              <p class="text-lg font-bold text-stone-100">{{ categoryStr }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-stone-400 font-medium">Rating</p>
              <p class="text-lg font-bold text-stone-100 flex items-center justify-center gap-1">
                <span>{{ ratingNum }}</span>
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
              </p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-stone-400 font-medium">Location</p>
              <p class="text-lg font-bold text-stone-100 truncate px-2">{{ boroughStr || cityStr }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-stone-400 font-medium">Support</p>
              <p class="text-lg font-bold text-stone-100">Professional Care</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-stone-600 text-lg leading-relaxed">
                Located in {{ boroughStr ? boroughStr + ', ' : '' }}{{ cityStr }}, {{ titleStr }} provides professional {{ categoryStr.toLowerCase() }} services tailored to your individual dental needs. We maintain high standards of professional care and patient comfort.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 flex items-center justify-center text-(--brand) shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-stone-700 font-medium">Experienced and professional dental care</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 flex items-center justify-center text-(--brand) shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-stone-700 font-medium">Conveniently located in {{ cityStr }}</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 flex items-center justify-center text-(--brand) shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-stone-700 font-medium">Responsive patient support and availability</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-stone-50 border border-stone-200/80 p-8 rounded-3xl space-y-6 shadow-sm">
                <h3 class="text-xl font-bold text-stone-900 flex items-center gap-2">
                  <UIcon name="i-lucide-info" class="size-5 text-(--brand)" />
                  Practice Overview
                </h3>
                <dl class="space-y-4 text-sm">
                  <div class="flex justify-between py-2 border-b border-stone-200/60">
                    <dt class="text-stone-500 font-medium">Primary Service</dt>
                    <dd class="text-stone-900 font-semibold text-right">{{ categoryStr }}</dd>
                  </div>
                  <div class="flex justify-between py-2 border-b border-stone-200/60">
                    <dt class="text-stone-500 font-medium">City / Area</dt>
                    <dd class="text-stone-900 font-semibold text-right">{{ boroughStr ? boroughStr + ', ' : '' }}{{ cityStr }}</dd>
                  </div>
                  <div class="flex justify-between py-2 border-b border-stone-200/60">
                    <dt class="text-stone-500 font-medium">Contact Number</dt>
                    <dd class="text-stone-900 font-semibold text-right">{{ phoneStr || 'Available on request' }}</dd>
                  </div>
                  <div class="flex justify-between py-2">
                    <dt class="text-stone-500 font-medium">Overall Rating</dt>
                    <dd class="text-stone-900 font-semibold text-right flex items-center gap-1">
                      <span>{{ ratingNum }} / 5</span>
                      <UIcon name="i-lucide-star" class="size-3.5 fill-amber-500 text-amber-500" />
                    </dd>
                  </div>
                </dl>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Our Expertise</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Professional Dental Services</h2>
            <p class="text-stone-600 text-lg">Dedicated care tailored to support your dental wellness.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">General Dentistry</h3>
              <p class="text-stone-600 text-sm leading-relaxed">Routine examinations, preventive consultations, and professional advice to maintain oral hygiene.</p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Consultation & Assessment</h3>
              <p class="text-stone-600 text-sm leading-relaxed">Thorough evaluations of dental health conditions with experienced professional guidance.</p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Patient Care</h3>
              <p class="text-stone-600 text-sm leading-relaxed">Compassionate treatment focused on patient comfort, clear communication, and oral health education.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Why Patients Trust Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Experienced Care You Can Rely On</h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl border border-stone-200/60 bg-stone-50/50 space-y-3">
              <div class="size-10 rounded-xl bg-teal-100 flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-user-check" class="size-5" />
              </div>
              <h3 class="font-bold text-stone-900 text-lg">Experienced Professional</h3>
              <p class="text-stone-600 text-sm">Reviewers highlight the professional expertise and experienced care provided at our clinic.</p>
            </div>

            <div class="p-6 rounded-2xl border border-stone-200/60 bg-stone-50/50 space-y-3">
              <div class="size-10 rounded-xl bg-teal-100 flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <h3 class="font-bold text-stone-900 text-lg">Good Moral & Dental Standards</h3>
              <p class="text-stone-600 text-sm">Patients note our strong commitment to ethical practice and supportive patient interactions.</p>
            </div>

            <div class="p-6 rounded-2xl border border-stone-200/60 bg-stone-50/50 space-y-3">
              <div class="size-10 rounded-xl bg-teal-100 flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <h3 class="font-bold text-stone-900 text-lg">Accessible Location</h3>
              <p class="text-stone-600 text-sm">Conveniently situated in {{ boroughStr || cityStr }} for easy accessibility when you need care.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-8">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Ready to prioritize your dental health?</h2>
          <p class="text-teal-100 text-lg max-w-2xl mx-auto">Get in touch with {{ titleStr }} today to speak with our professional team or schedule your visit.</p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <UButton
              v-if="phoneStr"
              :to="`tel:${phoneStr}`"
              color="neutral"
              variant="solid"
              size="xl"
              class="bg-white hover:bg-stone-100 text-stone-900 font-semibold px-8 py-4 rounded-xl shadow-md"
            >
              <UIcon name="i-lucide-phone-call" class="size-5 mr-2 text-(--brand)" />
              Call {{ phoneStr }}
            </UButton>
            <UButton
              to="#contact"
              color="neutral"
              variant="outline"
              size="xl"
              class="border-teal-200 text-white hover:bg-teal-800 font-semibold px-8 py-4 rounded-xl"
            >
              Send Message
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Selected Reviews</h2>
            <p class="text-stone-600 text-lg">See what our patients have to say about their experience.</p>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in allReviews" :key="idx" class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span v-if="rev.When" class="text-xs text-stone-400 font-medium">{{ rev.When }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed whitespace-pre-line">"{{ rev._cleanText }}"</p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-100">
                <div class="size-10 rounded-full bg-teal-100 text-(--brand) font-bold flex items-center justify-center text-sm uppercase">
                  {{ rev.Name ? rev.Name.charAt(0) : 'P' }}
                </div>
                <div>
                  <p class="font-bold text-stone-900 text-sm">{{ rev.Name || 'Verified Patient' }}</p>
                  <p class="text-xs text-stone-500">Google Review</p>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-stone-500">
            <p>No reviews available at the moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Opening Hours</h2>
            <p class="text-stone-600 text-lg">We are available to serve you throughout the week.</p>
          </div>

          <div v-if="openHoursMap" class="bg-stone-50 border border-stone-200/80 rounded-3xl p-8 shadow-xs">
            <div class="space-y-4">
              <div
                v-for="(times, day) in openHoursMap"
                :key="day"
                class="flex items-center justify-between py-3 border-b border-stone-200/60 last:border-b-0"
                :class="{ 'font-bold text-teal-900 bg-teal-50/50 px-4 rounded-xl': currentWeekday === day }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-stone-900 font-medium">{{ day }}</span>
                  <span v-if="currentWeekday === day" class="text-xs bg-(--brand-soft) text-(--brand) px-2 py-0.5 rounded-full font-semibold">Today</span>
                </div>
                <div class="text-stone-600 text-sm text-right">
                  <span v-for="(t, i) in times" :key="i" class="block">{{ t }}</span>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-stone-500">
            <p>Opening hours information is currently unavailable.</p>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Our Location</h2>
            <p class="text-stone-600 text-lg">{{ addressStr }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Contact & Address Details</h3>
                <div class="space-y-4 text-sm text-stone-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <span>{{ addressStr }}</span>
                  </div>
                  <div v-if="phoneStr" class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                    <a :href="`tel:${phoneStr}`" class="font-semibold text-stone-900 hover:text-(--brand)">{{ phoneStr }}</a>
                  </div>
                </div>
                <div v-if="directionsUrl" class="pt-4 border-t border-stone-100">
                  <UButton
                    :to="directionsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    color="neutral"
                    variant="solid"
                    size="md"
                    class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
                    Get Directions
                  </UButton>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden shadow-lg border border-stone-200 bg-stone-200">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Location map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-stone-500">
                  <p>Map view unavailable</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Common Questions</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Frequently Asked Questions</h2>
            <p class="text-stone-600 text-lg">Find answers regarding our practice, hours, and location.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-stone-50 border border-stone-200/80 rounded-2xl p-6 open:bg-white transition-all">
              <summary class="font-bold text-stone-900 cursor-pointer flex justify-between items-center list-none">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                {{ titleStr }} is open 24 hours across all days of the week, ensuring you can access professional dental care whenever needed.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200/80 rounded-2xl p-6 open:bg-white transition-all">
              <summary class="font-bold text-stone-900 cursor-pointer flex justify-between items-center list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are located at {{ addressStr }}. You can use our interactive map and directions link for easy navigation.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200/80 rounded-2xl p-6 open:bg-white transition-all">
              <summary class="font-bold text-stone-900 cursor-pointer flex justify-between items-center list-none">
                <span>How can I contact the clinic?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can reach us directly by phone at {{ phoneStr || 'our listed contact number' }} or by using the contact form on this page.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200/80 rounded-2xl p-6 open:bg-white transition-all">
              <summary class="font-bold text-stone-900 cursor-pointer flex justify-between items-center list-none">
                <span>What services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We provide professional {{ categoryStr.toLowerCase() }} services including general examinations, consultations, and professional dental care.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Contact Us</h2>
            <p class="text-stone-600 text-lg">Send us a message or reach out through our available contact channels.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Contact Information</h3>
                <div class="space-y-4 text-sm text-stone-600">
                  <div class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="font-bold text-stone-900">Address</p>
                      <p>{{ addressStr }}</p>
                    </div>
                  </div>

                  <div v-if="phoneStr" class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="font-bold text-stone-900">Phone</p>
                      <a :href="`tel:${phoneStr}`" class="text-(--brand) font-semibold hover:underline">{{ phoneStr }}</a>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs">
                <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formState.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-bold text-stone-900">Your Name <span class="text-red-500">*</span></label>
                      <input
                        type="text"
                        id="name"
                        v-model="formState.name"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-stone-900 text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-bold text-stone-900">Email Address <span class="text-red-500">*</span></label>
                      <input
                        type="email"
                        id="email"
                        v-model="formState.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-stone-900 text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-bold text-stone-900">Phone Number (Optional)</label>
                    <input
                      type="tel"
                      id="phone"
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 1234567"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-stone-900 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-bold text-stone-900">Message <span class="text-red-500">*</span></label>
                    <textarea
                      id="message"
                      v-model="formState.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="How can we help you?"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-stone-900 text-sm"
                    ></textarea>
                  </div>

                  <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-teal-50 text-teal-800 border border-teal-200'">
                    {{ formMessage }}
                  </div>

                  <div class="space-y-3">
                    <UButton
                      type="submit"
                      color="neutral"
                      variant="solid"
                      size="xl"
                      class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-4 rounded-xl shadow-md"
                    >
                      Send Message via Email App
                    </UButton>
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
    <footer class="bg-stone-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="space-y-4">
            <h3 class="font-bold text-lg text-white">{{ titleStr }}</h3>
            <p class="text-stone-400 text-sm leading-relaxed">
              Professional {{ categoryStr.toLowerCase() }} providing dedicated dental care and patient support in {{ cityStr }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-sm uppercase tracking-wider text-stone-300">Quick Links</h4>
            <ul class="space-y-2 text-sm text-stone-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-sm uppercase tracking-wider text-stone-300">Contact</h4>
            <ul class="space-y-2 text-sm text-stone-400">
              <li v-if="phoneStr">
                <a :href="`tel:${phoneStr}`" class="hover:text-white transition-colors">{{ phoneStr }}</a>
              </li>
              <li><span class="block">{{ addressStr }}</span></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-sm uppercase tracking-wider text-stone-300">Availability</h4>
            <p class="text-stone-400 text-sm">Open 24 hours daily</p>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ titleStr }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a href="#hero" class="hover:text-stone-300 transition-colors">Back to top</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <UButton
        v-if="phoneStr"
        :to="`tel:${phoneStr}`"
        color="neutral"
        variant="solid"
        size="lg"
        class="flex-1 justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-5 mr-2" />
        Call Now
      </UButton>
      <UButton
        to="#contact"
        color="neutral"
        variant="outline"
        size="lg"
        class="flex-1 justify-center border-stone-300 text-stone-800 font-semibold rounded-xl"
      >
        Enquire
      </UButton>
    </div>
  </div>
</template>
