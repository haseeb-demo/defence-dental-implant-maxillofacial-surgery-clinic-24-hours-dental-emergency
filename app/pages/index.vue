<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

useSeoMeta({
  title: 'Defence Dental Implant & Maxillofacial Surgery Clinic | Dental clinic in Karachi',
  description: 'Professional dental care and 24 hours emergency services in Karachi. Led by Dr. Safia and experienced staff offering reliable dental implants and maxillofacial surgery.',
  ogTitle: 'Defence Dental Implant & Maxillofacial Surgery Clinic | Dental clinic in Karachi',
  ogDescription: 'Professional dental care and 24 hours emergency services in Karachi. Led by Dr. Safia and experienced staff offering reliable dental implants and maxillofacial surgery.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Defence Dental Implant & Maxillofacial Surgery Clinic | Dental clinic in Karachi',
  twitterDescription: 'Professional dental care and 24 hours emergency services in Karachi. Led by Dr. Safia and experienced staff offering reliable dental implants and maxillofacial surgery.'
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

const rawBusinessData = {
  "longitude": 67.0718416,
  "input_id": "b58e7123-7726-4727-a859-a7e005ee1f44",
  "link": "https://www.google.com/maps/place/Defence+Dental+Implant+%26+Maxillofacial+Surgery+Clinic+%2824+Hours+Dental+Emergency%29/data=!4m7!3m6!1s0x3eb33d0048afe969:0x4e3c888e0e8536aa!8m2!3d24.8206787!4d67.0718416!16s%2Fg%2F11w49rkn_t!19sChIJaemvSAA9sz4RqjaFDo6IPE4?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "5637530977271363242",
  "title": "Defence Dental Implant & Maxillofacial Surgery Clinic (24 Hours Dental Emergency)",
  "categories": [
    "Dental clinic"
  ],
  "category": "Dental clinic",
  "address": "AI- 11, Defence Dental Implant & Maxillofacial Surgery Clinic (24 Hours Dental Emergency), Lane 15 Khayaban-e-Hilal, D.H.A. Phase 7 Phase 7 Defence Housing Authority, Karachi, 75500, Pakistan",
  "open_hours": {
    "Friday": [
      "3–10 PM"
    ],
    "Monday": [
      "3–10 PM"
    ],
    "Saturday": [
      "3–10 PM"
    ],
    "Sunday": [
      "Closed"
    ],
    "Thursday": [
      "3–10 PM"
    ],
    "Tuesday": [
      "1–10 PM"
    ],
    "Wednesday": [
      "1–10 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 333 7575122",
  "plus_code": "R3CC+7P Defence Housing Authority, Karachi, Pakistan",
  "review_count": 6,
  "review_rating": 5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 6
  },
  "latitude": 24.8206787,
  "longtitude": 67.0718416,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLfJJAPYaAx8SxLVMOys2DnEhCIXz3-AuOxGniTf-Q1092yDobZDZOpZikEmiVmMEDtKqk2ZD8sCFywRPhI5Sl8mtwJxH2ylmVUHlTBXtxP3lcLed0NXHMSFlbPO5j21_12CtgY=w446-h240-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33d0048afe969:0x4e3c888e0e8536aa",
  "street_view_url": "",
  "place_id": "ChIJaemvSAA9sz4RqjaFDo6IPE4",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "",
    "name": "Defence Dental Implant & Maxillofacial Surgery Clinic (24 Hours Dental Emergency) (Owner)",
    "link": ""
  },
  "complete_address": {
    "borough": "D.H.A. Phase 7 Phase 7 Defence Housing Authority",
    "street": "AI- 11, Lane 15 Khayaban-e-Hilal",
    "city": "Karachi",
    "postal_code": "75500",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Junaid Khoso",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXVeij5dJYrz5g1dXs1U31P95Da-i7AAXCa7olMp1T8ptqLQD4=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Looking for reliable dental care? You’re in safe hands here.\nDr. Safia and her staff are not only highly skilled but also genuinely care about their patients' comfort and understanding.\nTheir attention to detail and clear communication make every visit smooth and stress-free.",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT214M1dqZHJXV0ptVjFwMmQzUTJaekJoVWpsUFVXYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116916443231207561351/reviews?hl=en-US",
      "posted_at_unix_micros": 1753102912046702,
      "updated_at_unix_micros": 1753102912046702,
      "language": "en",
      "translated_lang": "",
      "text_original": "Looking for reliable dental care? You’re in safe hands here.\nDr. Safia and her staff are not only highly skilled but also genuinely care about their patients' comfort and understanding.\nTheir attention to detail and clear communication make every visit smooth and stress-free.",
      "text_translated": "",
      "published_at": "2025-07-21T13:01:52.046702Z"
    },
    {
      "Name": "Ali Hassan Rahimoon",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUSmKexia0PpCkRF0ZvPGM4nyc0lDUZqvfVu4TaSLFwqersZDTq=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "If you seeking topnotch dental treatment I highly recommend you here .\nDr. Safia and her staff are excellent.  They are professional and they take the time to explain everything to us.\n\nAli Hassan",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21wTVRsZ3plblpXTjNaSFlXMHRkbFUwUmtwSmEwRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/100844945341393293446/reviews?hl=en-US",
      "posted_at_unix_micros": 1752824181032801,
      "updated_at_unix_micros": 1752824973202542,
      "language": "en",
      "translated_lang": "",
      "text_original": "If you seeking topnotch dental treatment I highly recommend you here .\nDr. Safia and her staff are excellent.  They are professional and they take the time to explain everything to us.\n\nAli Hassan",
      "text_translated": "",
      "published_at": "2025-07-18T07:36:21.032801Z"
    },
    {
      "Name": "Rizwaan Alee",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVlnQfl7brm9ZiUgefV47_UQ43toUFlyehQgk3nhKwjHORu_gws=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Best dental services, highly recommended!",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChdDSUhNMG9nS0VQSE1rT0NsbEp6TzhBRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/106427868917941220199/reviews?hl=en-US",
      "posted_at_unix_micros": 1749885993790363,
      "updated_at_unix_micros": 1749885993790363,
      "language": "en",
      "translated_lang": "",
      "text_original": "Best dental services, highly recommended!",
      "text_translated": "",
      "published_at": "2025-06-14T07:26:33.790363Z"
    },
    {
      "Name": "Aneel Kumar",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjV1DxHimmWKuESqemm1bmEj6sHwZ_VD_8fywI7w2Xpqx_jevJJjBg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Best Dentist in the town",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSURudTd2VGhRRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/109890502691163800659/reviews?hl=en-US",
      "posted_at_unix_micros": 1728573130164637,
      "updated_at_unix_micros": 1728573130164637,
      "language": "en",
      "translated_lang": "",
      "text_original": "Best Dentist in the town",
      "text_translated": "",
      "published_at": "2024-10-10T15:12:10.164637Z"
    },
    {
      "Name": "Uraiz Ahmed Shaikh",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVx1k4q_dVLaCXUCu0_QmfE3l78Aii8Tq4rnQzbPMm1OrJtc0JJ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Best clinical experience 👍🏻",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSURuMlpQTmx3RRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/115874964483662498678/reviews?hl=en-US",
      "posted_at_unix_micros": 1728313893406871,
      "updated_at_unix_micros": 1728313893406871,
      "language": "en",
      "translated_lang": "",
      "text_original": "Best clinical experience 👍🏻",
      "text_translated": "",
      "published_at": "2024-10-07T15:11:33.406871Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const { data: apiData } = await useFetch('/api/info.json', {
  default: () => rawBusinessData
})

const b = computed(() => apiData.value || rawBusinessData)

const mobileMenuOpen = ref(false)
const currentDay = ref<string>('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    currentDay.value = formatter.format(new Date())
  } catch {
    currentDay.value = ''
  }
})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]): []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Dental Clinic')
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessAddress = computed(() => cleanString(b.value?.address))
const businessThumbnail = computed(() => cleanString(b.value?.thumbnail))
const reviewRating = computed(() => Number(b.value?.review_rating) || 5)
const reviewCount = computed(() => Number(b.value?.review_count) || safeArray(b.value?.user_reviews).length)

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return {}
  return oh as Record<string, string[]>
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const reviewsList = computed(() => {
  const base = safeArray(b.value?.user_reviews)
  const ext = safeArray(b.value?.user_reviews_extended)
  const combined = [...base, ...ext]
  const unique = new Map()
  for (const r of combined) {
    if (r && typeof r === 'object') {
      const id = (r as any).review_id || (r as any).Name || Math.random()
      if (!unique.has(id)) {
        unique.set(id, r)
      }
    }
  }
  return Array.from(unique.values()).filter((r: any) => {
    const text = cleanString(r?.text_original || r?.text_translated || r?.Description)
    return text.length > 0
  })
})

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const honeypot = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  formErrorMsg.value = ''
  if (honeypot.value) {
    // Silent success for honeypot
    formStatus.value = 'success'
    return
  }

  const name = cleanString(formName.value)
  const email = cleanString(formEmail.value)
  const message = cleanString(formMessage.value)

  if (!name) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter your name.'
    return
  }
  if (!email || !email.includes('@') || !email.includes('.')) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a valid email address.'
    return
  }
  if (!message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter your message or inquiry.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@defencedental.example' 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  setTimeout(() => {
    try {
      window.location.href = mailtoUrl
      formStatus.value = 'success'
    } catch {
      formStatus.value = 'error'
      formErrorMsg.value = 'Could not open email application automatically. Please reach us directly by phone or email.'
    }
  }, 300)
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-800 antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-800">
      Skip to content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 text-left group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-stethoscope" class="size-5" />
          </div>
          <div>
            <span class="block font-bold text-slate-900 leading-tight text-sm sm:text-base line-clamp-1 max-w-xs sm:max-w-md">
              {{ businessTitle }}
            </span>
            <span class="block text-xs font-medium text-slate-500">
              24 Hours Emergency & Implant Clinic
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm hover:bg-(--brand) hover:text-white transition-all shadow-xs">
            <UIcon name="i-lucide-phone-call" class="size-4" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 text-white font-semibold text-sm hover:bg-slate-800 transition-all shadow-xs">
            <span>Contact Us</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-xl text-slate-700 hover:bg-slate-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-100 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-ink)">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-ink)">Services</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-ink)">Hours</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-ink)">Reviews</a>
        <a href="#location" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-ink)">Location</a>
        <a href="#faq" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-ink)">FAQ</a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="w-full py-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-semibold text-center flex items-center justify-center gap-2">
            <UIcon name="i-lucide-phone-call" class="size-4" />
            <span>Call {{ businessPhone }}</span>
          </a>
          <a href="#contact" @click="mobileMenuOpen = false" class="w-full py-3 rounded-xl bg-slate-900 text-white font-semibold text-center">
            Send Enquiry
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-slate-50 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-cyan-50 border border-cyan-100 text-cyan-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4 text-cyan-600" />
                <span>24 Hours Emergency Dental Care</span>
              </div>
              
              <h1 class="text-3xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance leading-tight">
                {{ businessTitle }}
              </h1>

              <p class="text-base sm:text-lg text-slate-600 text-pretty max-w-2xl leading-relaxed">
                Led by Dr. Safia and an experienced professional staff in Karachi. Delivering reliable dental implants, maxillofacial surgery, and comprehensive oral care in a comfortable, stress-free environment.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold shadow-sm hover:bg-(--brand-dark) transition-all text-base">
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call Now</span>
                </a>
                <a href="#contact" class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-white text-slate-800 border border-slate-200 font-semibold shadow-2xs hover:bg-slate-50 transition-all text-base">
                  <span>Send Enquiry</span>
                </a>
              </div>

              <!-- Rating Badge bar -->
              <div class="pt-6 border-t border-slate-200/60 flex items-center gap-6 text-sm text-slate-600">
                <div class="flex items-center gap-1.5">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="font-bold text-slate-900">{{ reviewRating.toFixed(1) }}</span>
                </div>
                <div class="text-slate-300">|</div>
                <div>
                  <span class="font-bold text-slate-900">{{ reviewCount }}</span> Patient Reviews
                </div>
                <div class="text-slate-300">|</div>
                <div class="flex items-center gap-1 text-slate-700">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-slate-400" />
                  <span>Phase 7, DHA, Karachi</span>
                </div>
              </div>
            </div>

            <!-- Hero Image/Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-1 rounded-2xl bg-gradient-to-tr from-cyan-500 to-blue-600 opacity-20 blur-xl"></div>
                <div class="relative rounded-2xl bg-white p-3 shadow-xl border border-slate-100 overflow-hidden">
                  <img 
                    v-if="businessThumbnail" 
                    :src="businessThumbnail" 
                    alt="Defence Dental Clinic Karachi" 
                    class="w-full h-80 sm:h-96 object-cover rounded-xl"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-80 sm:h-96 bg-slate-100 rounded-xl flex flex-col items-center justify-center text-slate-400 gap-3">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-cyan-600 animate-pulse" />
                    <span class="text-sm font-medium text-slate-600">Professional Dental & Implant Clinic</span>
                  </div>

                  <div class="absolute bottom-6 left-6 right-6 bg-white/90 backdrop-blur-md p-4 rounded-xl shadow-lg border border-slate-100 flex items-center gap-3">
                    <div class="size-10 rounded-lg bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider">Availability</span>
                      <span class="block text-sm font-bold text-slate-900">24 Hours Emergency Assistance</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-b border-slate-100 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1">Category</div>
              <div class="text-base font-bold text-slate-900">Dental Clinic</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1">Patient Satisfaction</div>
              <div class="text-base font-bold text-slate-900">5.0 / 5.0 Rating</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1">Emergency Support</div>
              <div class="text-base font-bold text-slate-900">24 Hours Open</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1">Location</div>
              <div class="text-base font-bold text-slate-900">D.H.A. Phase 7, Karachi</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Committed to Gentle, Expert Oral Care & Advanced Surgery
              </h2>
              <p class="text-slate-600 leading-relaxed text-base">
                Located in the heart of Defence Housing Authority, Karachi, Defence Dental Implant & Maxillofacial Surgery Clinic provides comprehensive dental treatments ranging from routine hygiene to specialized surgical interventions and dental implants.
              </p>
              <p class="text-slate-600 leading-relaxed text-base">
                Patients consistently highlight the dedication of Dr. Safia and her professional team. Every consultation emphasizes clear communication, patient comfort, and attention to detail to ensure smooth, stress-free procedures.
              </p>
              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-50 text-cyan-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Skilled & Caring Professional Staff</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-50 text-cyan-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Clear Communication & Patient Education</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-50 text-cyan-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Advanced Dental Implants & Surgery</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-50 text-cyan-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">24 Hours Emergency Response</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Clinic Information</h3>
                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3 pb-3 border-b border-slate-200/60">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-cyan-600 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-semibold text-slate-900">Address</span>
                      <span class="text-slate-600">{{ businessAddress }}</span>
                    </div>
                  </div>
                  <div class="flex items-start gap-3 pb-3 border-b border-slate-200/60">
                    <UIcon name="i-lucide-phone" class="size-5 text-cyan-600 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-semibold text-slate-900">Phone</span>
                      <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="text-cyan-700 hover:underline font-medium">{{ businessPhone }}</a>
                      <span v-else class="text-slate-500">Not provided</span>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-cyan-600 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-semibold text-slate-900">Emergency Support</span>
                      <span class="text-slate-600">Available 24 hours for urgent dental needs.</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 bg-slate-50 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <div class="max-w-3xl mx-auto space-y-4 mb-16">
            <span class="inline-block px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Specialized Care
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Our Core Services & Treatments
            </h2>
            <p class="text-slate-600 text-base">
              Professional dental procedures delivered with precision, care, and modern techniques.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-left">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-cyan-50 text-cyan-600 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Dental Implants</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Permanent, natural-looking tooth replacement solutions performed with expert surgical precision to restore your smile and bite function.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 text-xs font-semibold text-slate-500 flex items-center justify-between">
                <span>Expert Care</span>
                <span class="text-cyan-700">Consultation Available</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-cyan-50 text-cyan-600 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Maxillofacial Surgery</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Specialized surgical care for complex conditions affecting the mouth, jaw, face, and neck, handled by qualified professionals.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 text-xs font-semibold text-slate-500 flex items-center justify-between">
                <span>Surgical Excellence</span>
                <span class="text-cyan-700">Consultation Available</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-cyan-50 text-cyan-600 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-clock" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">24 Hours Dental Emergency</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Immediate professional attention for sudden toothaches, trauma, broken restorations, and urgent dental emergencies around the clock.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 text-xs font-semibold text-slate-500 flex items-center justify-between">
                <span>Immediate Help</span>
                <span class="text-cyan-700">Call Anytime</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="inline-block px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Patient Trust
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Why Patients Recommend Us
            </h2>
            <p class="text-slate-600 text-base">
              Insights based on verified patient experiences and reviews.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 space-y-4 text-left">
              <div class="size-10 rounded-xl bg-cyan-100 text-cyan-700 flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Genuine Care & Comfort</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                As Junaid Khoso notes, Dr. Safia and her staff genuinely care about patient comfort, ensuring every visit is smooth and stress-free.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 space-y-4 text-left">
              <div class="size-10 rounded-xl bg-cyan-100 text-cyan-700 flex items-center justify-center">
                <UIcon name="i-lucide-message-square-check" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Clear Communication</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Ali Hassan highlights that the team takes the time to explain every treatment thoroughly so patients always understand their care plan.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 space-y-4 text-left">
              <div class="size-10 rounded-xl bg-cyan-100 text-cyan-700 flex items-center justify-center">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Top-Notch Treatment</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Consistently rated 5 stars by patients who praise the clinical expertise, professional environment, and exceptional results.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-50 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="inline-block px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Patient Testimonials
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
              </div>
              <span class="font-bold text-slate-900 text-lg">{{ reviewRating.toFixed(1) }}</span>
              <span class="text-slate-500 font-medium">({{ reviewCount }} Google Reviews)</span>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(review, index) in reviewsList.slice(0, 6)" 
              :key="review.review_id || index"
              class="bg-white p-6 rounded-2xl shadow-xs border border-slate-100 flex flex-col justify-between space-y-4 text-left"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Patient'" 
                      class="size-10 rounded-full object-cover"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-10 rounded-full bg-cyan-100 text-cyan-800 font-bold flex items-center justify-center text-sm">
                      {{ (review.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm">{{ review.Name || 'Anonymous Patient' }}</h3>
                      <span class="text-xs text-slate-500">{{ review.When || 'Verified Patient' }}</span>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in Number(review.Rating) || 5" :key="i" name="i-lucide-star" class="size-3.5 fill-amber-400" />
                  </div>
                </div>

                <p class="text-slate-600 text-sm leading-relaxed whitespace-pre-line">
                  "{{ review.text_original || review.text_translated || review.Description }}"
                </p>
              </div>

              <div class="pt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span>Google Review</span>
                <a v-if="review.author_url" :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-cyan-700 hover:underline flex items-center gap-1">
                  <span>View original</span>
                  <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-slate-500 py-8">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="inline-block px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Working Hours
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Clinic Timings
            </h2>
            <p class="text-slate-600 text-base">
              Plan your visit accordingly. 24 hours emergency support is available.
            </p>
          </div>

          <div class="max-w-2xl mx-auto bg-slate-50 rounded-2xl border border-slate-100 p-6 sm:p-8 shadow-xs">
            <div class="space-y-4">
              <div 
                v-for="day in daysOrder" 
                :key="day"
                class="flex items-center justify-between py-3 border-b border-slate-200/60 last:border-none"
                :class="{'font-bold text-cyan-900 bg-cyan-50/50 px-3 rounded-lg': currentDay === day}"
              >
                <div class="flex items-center gap-2">
                  <span class="text-slate-800 text-sm sm:text-base">{{ day }}</span>
                  <span v-if="currentDay === day" class="text-xs bg-cyan-600 text-white px-2 py-0.5 rounded-full">Today</span>
                </div>
                <div class="text-sm sm:text-base font-medium">
                  <span v-if="openHoursMap[day] && openHoursMap[day].length > 0">
                    {{ openHoursMap[day].join(', ') }}
                  </span>
                  <span v-else class="text-rose-600 font-semibold">Closed</span>
                </div>
              </div>
            </div>
            
            <div class="mt-6 pt-6 border-t border-slate-200/60 flex items-center justify-between text-sm text-slate-600">
              <span class="flex items-center gap-2 font-medium text-slate-900">
                <UIcon name="i-lucide-alert-circle" class="size-4 text-cyan-600" />
                <span>Emergency Dental Care</span>
              </span>
              <span class="font-bold text-slate-900">Available 24 Hours</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-slate-50 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="inline-block px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Find Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Location & Directions
            </h2>
            <p class="text-slate-600 text-base">
              Easily accessible in D.H.A. Phase 7, Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-100 shadow-xs space-y-6 text-left">
              <h3 class="text-xl font-bold text-slate-900">Clinic Address</h3>
              <div class="space-y-4 text-sm text-slate-600">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-cyan-600 shrink-0 mt-0.5" />
                  <div>
                    <span class="block font-semibold text-slate-900">Full Address</span>
                    <span class="leading-relaxed">{{ businessAddress }}</span>
                  </div>
                </div>
                <div v-if="businessPhone" class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-cyan-600 shrink-0 mt-0.5" />
                  <div>
                    <span class="block font-semibold text-slate-900">Phone Number</span>
                    <a :href="`tel:${businessPhone}`" class="text-cyan-700 font-medium hover:underline">{{ businessPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  href="https://www.google.com/maps/place/Defence+Dental+Implant+%26+Maxillofacial+Surgery+Clinic+%2824+Hours+Dental+Emergency%29/@24.8206787,67.0718416,17z" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7 h-96 rounded-2xl overflow-hidden border border-slate-100 shadow-xs bg-slate-200">
              <iframe
                title="Defence Dental Clinic Location Map"
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3621.849313498877!2d67.0718416!3d24.8206787!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3eb33d0048afe969%3A0x4e3c888e0e8536aa!2sDefence%20Dental%20Implant%20%26%20Maxillofacial%20Surgery%20Clinic%20(24%20Hours%20Dental%20Emergency)!5e0!3m2!1sen!2s!4v1700000000000!5m2!1sen!2s"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-white border-t border-slate-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="inline-block px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              FAQ
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Find quick answers about our dental clinic, operating hours, and emergency services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-100 open:bg-white open:shadow-sm transition-all">
              <summary class="font-bold text-slate-900 cursor-pointer flex items-center justify-between text-base select-none">
                <span>Are you open 24 hours for dental emergencies?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                Yes, Defence Dental Implant & Maxillofacial Surgery Clinic provides 24 hours dental emergency assistance to handle urgent toothaches, trauma, and acute dental issues.
              </p>
            </details>

            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-100 open:bg-white open:shadow-sm transition-all">
              <summary class="font-bold text-slate-900 cursor-pointer flex items-center justify-between text-base select-none">
                <span>Who leads the dental team at the clinic?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                The clinic is led by Dr. Safia, alongside a highly skilled and caring professional staff dedicated to patient comfort and clear communication.
              </p>
            </details>

            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-100 open:bg-white open:shadow-sm transition-all">
              <summary class="font-bold text-slate-900 cursor-pointer flex items-center justify-between text-base select-none">
                <span>Where is the clinic located in Karachi?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are located at AI-11, Lane 15 Khayaban-e-Hilal, D.H.A. Phase 7, Defence Housing Authority, Karachi, Pakistan (Postal Code 75500).
              </p>
            </details>

            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-100 open:bg-white open:shadow-sm transition-all">
              <summary class="font-bold text-slate-900 cursor-pointer flex items-center justify-between text-base select-none">
                <span>What regular hours does the clinic maintain?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                Standard hours are typically Monday through Saturday with afternoon and evening schedules (such as 3–10 PM, or 1–10 PM on Tuesdays and Wednesdays). Sundays are closed, but emergency care is available.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 bg-slate-50 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="inline-block px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Get in Touch
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Contact Us or Send an Enquiry
            </h2>
            <p class="text-slate-600 text-base">
              Reach out via phone or fill out the form below to open an email enquiry directly with our clinic.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-2xl border border-slate-100 shadow-xs space-y-6 text-left">
                <h3 class="text-xl font-bold text-slate-900">Contact Information</h3>
                <div class="space-y-4 text-sm text-slate-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-cyan-600 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-semibold text-slate-900">Phone</span>
                      <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="text-cyan-700 font-medium hover:underline">{{ businessPhone }}</a>
                      <span v-else class="text-slate-500">Not provided</span>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-cyan-600 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-semibold text-slate-900">Address</span>
                      <span>{{ businessAddress }}</span>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-cyan-600 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-semibold text-slate-900">Emergency Support</span>
                      <span>Available 24 hours</span>
                    </div>
                  </div>
                </div>

                <div class="pt-4">
                  <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm hover:bg-(--brand) hover:text-white transition-all">
                    <UIcon name="i-lucide-phone-call" class="size-4" />
                    <span>Call {{ businessPhone }}</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 rounded-2xl border border-slate-100 shadow-xs text-left">
              <h3 class="text-xl font-bold text-slate-900 mb-6">Send a Message</h3>

              <form @submit.prevent="handleContactSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input id="website-field" v-model="honeypot" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-sm font-semibold text-slate-700 mb-1">Your Name <span class="text-rose-500">*</span></label>
                  <input 
                    id="name"
                    v-model="formName" 
                    type="text" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Enter your full name" 
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 text-slate-800 text-sm focus:outline-hidden focus:border-cyan-600 focus:ring-1 focus:ring-cyan-600 transition-all"
                  />
                </div>

                <div>
                  <label for="email" class="block text-sm font-semibold text-slate-700 mb-1">Email Address <span class="text-rose-500">*</span></label>
                  <input 
                    id="email"
                    v-model="formEmail" 
                    type="email" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    placeholder="your.email@example.com" 
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 text-slate-800 text-sm focus:outline-hidden focus:border-cyan-600 focus:ring-1 focus:ring-cyan-600 transition-all"
                  />
                </div>

                <div>
                  <label for="phone" class="block text-sm font-semibold text-slate-700 mb-1">Phone Number (Optional)</label>
                  <input 
                    id="phone"
                    v-model="formPhone" 
                    type="tel" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..." 
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 text-slate-800 text-sm focus:outline-hidden focus:border-cyan-600 focus:ring-1 focus:ring-cyan-600 transition-all"
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-700 mb-1">Message <span class="text-rose-500">*</span></label>
                  <textarea 
                    id="message"
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Describe your inquiry or dental care needs..." 
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 text-slate-800 text-sm focus:outline-hidden focus:border-cyan-600 focus:ring-1 focus:ring-cyan-600 transition-all"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-3 rounded-xl bg-rose-50 text-rose-700 text-sm font-medium" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-3 rounded-xl bg-emerald-50 text-emerald-700 text-sm font-medium" aria-live="polite">
                  Your email application should have opened with your message ready to send. If it did not, please contact us directly by phone.
                </div>

                <div>
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-all shadow-xs disabled:opacity-50"
                  >
                    <span v-if="formStatus === 'sending'">Preparing Email...</span>
                    <span v-else>Send Message via Email App</span>
                  </button>
                  <p class="text-xs text-slate-500 text-center mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-slate-800">
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span class="font-bold text-white text-lg leading-tight">
                {{ businessTitle }}
              </span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed max-w-sm">
              Professional dental implants, maxillofacial surgery, and 24 hours emergency dental care in D.H.A. Phase 7, Karachi.
            </p>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h4 class="font-bold text-white text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Clinic Hours</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h4 class="font-bold text-white text-sm uppercase tracking-wider">Contact & Location</h4>
            <div class="space-y-3 text-sm text-slate-400">
              <p>{{ businessAddress }}</p>
              <p v-if="businessPhone">
                Phone: <a :href="`tel:${businessPhone}`" class="text-white hover:underline font-semibold">{{ businessPhone }}</a>
              </p>
              <p class="text-cyan-400 font-medium">24 Hours Dental Emergency</p>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a href="#about" class="hover:text-slate-400">Privacy Policy</a>
            <a href="#contact" class="hover:text-slate-400">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex-1 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm text-center flex items-center justify-center gap-2 shadow-xs">
        <UIcon name="i-lucide-phone-call" class="size-4" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 py-3 px-4 rounded-xl bg-slate-900 text-white font-semibold text-sm text-center flex items-center justify-center gap-2 shadow-xs">
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquiry</span>
      </a>
    </div>
  </div>
</template>
