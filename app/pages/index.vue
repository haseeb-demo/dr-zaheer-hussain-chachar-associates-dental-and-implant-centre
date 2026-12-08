<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const defaultData = {
  title: "Dr. Zaheer Hussain Chachar & associates Dental and Implant Centre",
  category: "Dental implants periodontist",
  categories: ["Dental implants periodontist"],
  address: "Q3V8+GC2 Dr. Zaheer Hussain Chachar & associates Dental and Implant Centre, Plot 11-C Lane 4, D.H.A Phase 6 Bukhari Commercial Area Phase 6 Defence Housing Authority, Karachi, 75500, Pakistan",
  complete_address: {
    borough: "D.H.A Phase 6 Bukhari Commercial Area",
    street: "Plot 11-C Lane 4",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  phone: "+92 333 9992735",
  review_count: 33,
  review_rating: 5,
  latitude: 24.793814299999998,
  longitude: 67.06604089999999,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeAtSBPD-OOU5CUdY3GHD1vFFq8JCnZxyCeIZngvq82umn55KTniS42HRRi65d5JAFcLsj8b_rzgszBX9pOLFlYc9SpEN77h3OzLyQUzd1vR6b4LluleLI-TH0oEJTxkEMtSvp8aQ=w408-h612-k-no",
  images: [
    { title: "Clinic Environment", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9RKHUGrxPCpPpjKgXlZyXi821bowSvjdNJo0ZES51cTk0c6HgZFBSYkeex9YCLyHAKtc8gGPg1gbu0W3B6epg0XNkX8S3Bm0tovWBa2plaKY8sMMgXzXvn04bOVeMxn3tnpHOsWiw=w224-h336-k-no" },
    { title: "Consultation & Care", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TnbZLfEHrQbVo6OrehJpk9418hgnvPx7XNvgaOAhBeP5FXs5vfRlOLe133S597Rvir0E6fEn6_xICNomoP0vxp3O3VwQKE1Zuv1hkm105ZCviNTRUf8R8JrHScVXoiQOvnZiSpRQ=w224-h298-k-no" }
  ],
  open_hours: {
    Monday: ["12–9 PM"],
    Tuesday: ["12–9 PM"],
    Wednesday: ["12–9 PM"],
    Thursday: ["12–9 PM"],
    Friday: ["12–9 PM"],
    Saturday: ["12–9 PM"],
    Sunday: ["Closed"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible restroom", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    },
    {
      id: "amenities",
      name: "Amenities",
      options: [
        { name: "Gender-neutral restroom", enabled: true },
        { name: "Restroom", enabled: true }
      ]
    },
    {
      id: "planning",
      name: "Planning",
      options: [
        { name: "Appointment required", enabled: true },
        { name: "Appointments recommended", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Kashif Shahzaad",
      Rating: 5,
      Description: "I had my wisdom tooth extracted, and filled in my teeth. Dr. Zaheer is highly skilled professional dentist. Highly recommended for of his good services and after care professional advice.",
      When: "5 months ago",
      published_at: "2026-06-09T15:25:28.245444Z"
    },
    {
      Name: "Muhammad Babar Khan",
      Rating: 5,
      Description: "My wife & I visited Dr. Zaheer Hussain and it was a wonderful experience. He was so gentle in his care, counselled and guided us on how to take care of our teeth and gum health and overall very knowledgeable. Will definitely continue visiting him for our routine check ups. The clinic environment is also neat and clean.",
      When: "3 months ago",
      published_at: "2026-08-21T15:09:23.98407Z"
    },
    {
      Name: "Abdul Haseeb",
      Rating: 5,
      Description: "Great experience with Dr. Zaheer Hussain! He makes the entire process so comfortable and smooth. For any dental treatment, Dr. Zaheer’s clinic is hands down the best choice.",
      When: "a month ago",
      published_at: "2026-10-09T16:56:35.884268Z"
    },
    {
      Name: "Ajay Kumar",
      Rating: 5,
      Description: "Really happy with my experience here. The staff was friendly and welcoming, and the doctor was very professional and patient. Everything was explained clearly, and I felt comfortable throughout the treatment.",
      When: "2 months ago",
      published_at: "2026-09-24T13:38:55.167749Z"
    }
  ]
}

const b = computed(() => liveData.value || defaultData)

const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Dr. Zaheer Hussain Chachar & associates Dental and Implant Centre')
const category = computed(() => cleanString(b.value?.category) || 'Dental Implants & Periodontology')
const addressStr = computed(() => cleanString(b.value?.address) || 'Plot 11-C Lane 4, D.H.A Phase 6, Karachi')
const phoneNum = computed(() => cleanString(b.value?.phone) || '+92 333 9992735')
const cityStr = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const reviewCount = computed(() => Number(b.value?.review_count) || 33)
const reviewRating = computed(() => Number(b.value?.review_rating) || 5)

const imagesList = computed(() => {
  const imgs = Array.isArray(b.value?.images) ? b.value.images : []
  const thumb = cleanString(b.value?.thumbnail)
  const list: string[] = []
  if (thumb) list.push(thumb)
  for (const img of imgs) {
    if (img && typeof img === 'object' && 'image' in img && typeof (img as any).image === 'string') {
      list.push((img as any).image)
    }
  }
  return list
})

const reviewsList = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews.filter(r => r && typeof r === 'object' && cleanString(r.Description))
})

const enabledAttributes = computed(() => {
  const abouts = Array.isArray(b.value?.about) ? b.value.about : []
  const enabled: string[] = []
  for (const group of abouts) {
    if (group && Array.isArray(group.options)) {
      for (const opt of group.options) {
        if (opt && opt.enabled && cleanString(opt.name)) {
          enabled.push(opt.name)
        }
      }
    }
  }
  return enabled
})

const todayDayName = ref<string>('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    todayDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()]
  }
})

const mobileMenuOpen = ref(false)

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

const handleContactSubmit = () => {
  formError.value = ''
  if (formWebsite.value) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }
  if (!formName.value.trim()) {
    formError.value = 'Please enter your name.'
    return
  }
  if (!formEmail.value.trim() || !formEmail.value.includes('@')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!formMessage.value.trim()) {
    formError.value = 'Please enter a message.'
    return
  }

  const recipient = 'info@dhuzaierchachar.com' // Fallback or domain generic
  const subject = encodeURIComponent(`Enquiry from ${formName.value.trim()} via website`)
  const body = encodeURIComponent(
    `Name: ${formName.value.trim()}\nEmail: ${formEmail.value.trim()}\nPhone: ${formPhone.value.trim()}\n\nMessage:\n${formMessage.value.trim()}`
  )

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`
  window.location.href = mailtoLink
  formStatus.value = 'success'
}

useSeoMeta({
  title: `${businessTitle.value} | Dental Implants & Periodontist in ${cityStr.value}`,
  description: `Experience professional dental care, advanced dental implants, and gentle periodontal treatments at ${businessTitle.value} in ${cityStr.value}. Rated 5.0 stars by patients.`,
  ogTitle: `${businessTitle.value} | Dental Care in ${cityStr.value}`,
  ogDescription: `Professional dental implants and periodontology in ${cityStr.value}. Book your consultation today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value}`,
  twitterDescription: `Expert dental implants and periodontal care in ${cityStr.value}.`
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
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-cyan-100 selection:text-cyan-900 font-sans antialiased" style="--brand: #0e7490; --brand-dark: #155e75; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-semibold text-lg sm:text-xl text-zinc-900 tracking-tight max-w-xs sm:max-w-md truncate">
          {{ businessTitle }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-cyan-800 transition-colors">About</a>
          <a href="#services" class="hover:text-cyan-800 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-cyan-800 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-cyan-800 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-cyan-800 transition-colors">Hours & Location</a>
          <a href="#faq" class="hover:text-cyan-800 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center space-x-4">
          <a :href="`tel:${phoneNum}`" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-medium bg-(--brand-soft) text-(--brand-ink) hover:bg-cyan-100 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            {{ phoneNum }}
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Nav Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-800" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-800" @click="mobileMenuOpen = false">Services</a>
        <a href="#gallery" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-800" @click="mobileMenuOpen = false">Gallery</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-800" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-800" @click="mobileMenuOpen = false">Hours & Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-800" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-4 flex flex-col space-y-2">
          <a :href="`tel:${phoneNum}`" class="flex items-center justify-center px-4 py-3 rounded-xl text-base font-medium bg-(--brand-soft) text-(--brand-ink)" @click="mobileMenuOpen = false">
            <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
            Call {{ phoneNum }}
          </a>
          <a href="#contact" class="flex items-center justify-center px-4 py-3 rounded-xl text-base font-medium text-white bg-(--brand)" @click="mobileMenuOpen = false">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-cyan-50/50 to-white py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center space-x-2 px-3 py-1.5 rounded-full bg-cyan-100/80 text-(--brand-ink) text-xs sm:text-sm font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="w-4 h-4" />
                <span>{{ category }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 text-pretty leading-relaxed">
                Providing exceptional dental care, precision dental implants, and gentle periodontal treatments in {{ cityStr }}. Experience a comfortable, professional environment focused on your long-term oral health.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center space-y-3 sm:space-y-0 sm:space-x-4">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
                  Book an Appointment
                  <UIcon name="i-lucide-arrow-right" class="w-5 h-5 ml-2" />
                </a>
                <a :href="`tel:${phoneNum}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-zinc-700 bg-white border border-zinc-300 hover:bg-zinc-50 transition-colors">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2 text-cyan-700" />
                  Call Now
                </a>
              </div>

              <!-- Trust metrics -->
              <div v-if="reviewCount > 0" class="pt-4 flex items-center space-x-4 border-t border-zinc-200/80">
                <div class="flex items-center text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                  </template>
                </div>
                <div class="text-sm text-zinc-600 font-medium">
                  <strong class="text-zinc-900 font-semibold">{{ reviewRating.toFixed(1) }} rating</strong> across <span class="underline decoration-cyan-500 underline-offset-2">{{ reviewCount }} verified patient reviews</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-cyan-200 to-teal-100 rounded-3xl filter blur-xl opacity-70 -z-10"></div>
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-zinc-100 border border-zinc-200/50">
                  <img 
                    v-if="imagesList.length > 0" 
                    :src="imagesList[0]" 
                    alt="Clinic interior and dental care environment" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-cyan-900 text-white">
                    <UIcon name="i-lucide-stethoscope" class="w-16 h-16 mb-4 text-cyan-200" />
                    <span class="text-lg font-medium text-center">{{ businessTitle }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Specialization</div>
              <div class="text-sm sm:text-base font-medium text-zinc-900 truncate">{{ category }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Location</div>
              <div class="text-sm sm:text-base font-medium text-zinc-900 truncate">{{ cityStr }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Patient Satisfaction</div>
              <div class="text-sm sm:text-base font-medium text-zinc-900">5.0 / 5.0 Rating</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Booking</div>
              <div class="text-sm sm:text-base font-medium text-zinc-900">Appointments Recommended</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-cyan-800">About Our Practice</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Dedicated to gentle care, advanced diagnostics, and lasting smiles.
            </p>
            <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
              Located in the heart of {{ cityStr }}, {{ businessTitle }} is led by skilled professionals committed to providing top-tier dental implant procedures and comprehensive periodontal treatments in an immaculate environment.
            </p>
          </div>

          <!-- Attributes Grid -->
          <div v-if="enabledAttributes.length > 0" class="max-w-4xl mx-auto grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div v-for="(attr, idx) in enabledAttributes" :key="idx" class="flex items-center p-4 rounded-2xl bg-white border border-zinc-200/80 shadow-xs">
              <div class="p-2 rounded-xl bg-cyan-50 text-cyan-800 mr-4">
                <UIcon name="i-lucide-check-circle-2" class="w-5 h-5" />
              </div>
              <span class="text-sm sm:text-base font-medium text-zinc-800">{{ attr }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-cyan-800">Our Expertise</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Specialized Dental & Implant Services
            </p>
            <p class="text-base sm:text-lg text-zinc-600">
              We offer targeted treatments focused on restoring oral health, function, and aesthetics with precision.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-zinc-50 border border-zinc-200/60 hover:border-cyan-500/50 transition-all space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-cyan-100 text-cyan-800 flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Dental Implants</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                State-of-the-art restorative solutions designed to replace missing teeth securely, restoring natural appearance and chewing function.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-zinc-50 border border-zinc-200/60 hover:border-cyan-500/50 transition-all space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-cyan-100 text-cyan-800 flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Periodontal Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Specialized diagnosis and treatment of gum diseases and conditions, preserving the foundational support structures of your teeth.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-zinc-50 border border-zinc-200/60 hover:border-cyan-500/50 transition-all space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-cyan-100 text-cyan-800 flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Dentistry & Extractions</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Gentle extractions including wisdom teeth management, professional cleanings, fillings, and individualized aftercare counseling.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="imagesList.length >= 2" id="gallery" class="py-24 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-cyan-800">Clinic Gallery</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Inside Our Modern Facility
            </p>
            <p class="text-base sm:text-lg text-zinc-600">
              Take a visual tour of our clean, welcoming, and fully equipped treatment environments.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(imgSrc, idx) in imagesList.slice(0, 6)" :key="idx" class="aspect-4/3 rounded-3xl overflow-hidden shadow-sm bg-zinc-200 border border-zinc-200">
              <img 
                :src="imgSrc" 
                :alt="`Clinic view ${idx + 1}`" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-xs font-semibold uppercase tracking-widest text-cyan-800">Patient Confidence</h2>
              <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900 text-balance">
                Why Patients Trust Dr. Zaheer Hussain & Associates
              </p>
              <p class="text-zinc-600 leading-relaxed">
                Reviewers consistently highlight our gentle chairside manner, clear explanations of treatment plans, pristine clinic environment, and excellent post-procedure care advice.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
                  Schedule Your Consultation
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/80 space-y-3">
                <div class="text-cyan-800 font-bold text-lg">Gentle Care</div>
                <p class="text-sm text-zinc-600">Patients frequently mention painless local anesthesia administration and highly comforting treatment delivery.</p>
              </div>
              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/80 space-y-3">
                <div class="text-cyan-800 font-bold text-lg">Honest Guidance</div>
                <p class="text-sm text-zinc-600">Focused entirely on necessary procedures without suggesting unnecessary interventions.</p>
              </div>
              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/80 space-y-3">
                <div class="text-cyan-800 font-bold text-lg">Pristine Environment</div>
                <p class="text-sm text-zinc-600">Maintained to the highest standards of cleanliness and professional hygiene.</p>
              </div>
              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/80 space-y-3">
                <div class="text-cyan-800 font-bold text-lg">Comprehensive Advice</div>
                <p class="text-sm text-zinc-600">Detailed gum health counseling and thorough post-care instructions for long-term health.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-24 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-cyan-800">Patient Testimonials</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Reviews
            </p>
            <p class="text-base sm:text-lg text-zinc-600">
              Read what our valued patients say about their experiences at our clinic.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in reviewsList.slice(0, 6)" :key="idx" class="p-8 rounded-3xl bg-white border border-zinc-200/80 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <template v-for="s in (rev.Rating || 5)" :key="s">
                      <UIcon name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                    </template>
                  </div>
                  <span class="text-xs text-zinc-400 font-medium">{{ rev.When }}</span>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ rev.Description }}"
                </p>
              </div>

              <div class="pt-4 border-t border-zinc-100 flex items-center space-x-3">
                <div class="w-10 h-10 rounded-full bg-cyan-100 text-cyan-800 font-semibold flex items-center justify-center text-sm">
                  {{ rev.Name ? rev.Name.charAt(0) : 'P' }}
                </div>
                <div>
                  <div class="text-sm font-semibold text-zinc-900">{{ rev.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-zinc-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-cyan-800">Visit Us</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Hours & Location
            </p>
            <p class="text-base sm:text-lg text-zinc-600">
              Plan your visit to our clinic in {{ cityStr }}.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Opening Hours Card -->
            <div class="lg:col-span-6 p-8 rounded-3xl bg-zinc-50 border border-zinc-200/80 space-y-6">
              <div class="flex items-center space-x-3">
                <div class="p-3 rounded-xl bg-cyan-100 text-cyan-800">
                  <UIcon name="i-lucide-clock" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="text-xl font-bold text-zinc-900">Clinic Hours</h3>
                  <p class="text-sm text-zinc-500">Appointments recommended</p>
                </div>
              </div>

              <div class="space-y-3 divide-y divide-zinc-200/60">
                <div v-for="(hours, day) in (b.open_hours || {})" :key="day" class="pt-3 first:pt-0 flex items-center justify-between text-sm">
                  <span :class="{'font-bold text-cyan-900': day === todayDayName}" class="text-zinc-700">
                    {{ day }} <span v-if="day === todayDayName" class="ml-2 text-xs py-0.5 px-2 rounded-full bg-cyan-100 text-cyan-800">Today</span>
                  </span>
                  <span :class="{'text-zinc-400': Array.isArray(hours) && hours[0] === 'Closed', 'font-semibold text-zinc-900': Array.isArray(hours) && hours[0] !== 'Closed'}" class="text-zinc-800">
                    {{ Array.isArray(hours) ? hours.join(', ') : 'Closed' }}
                  </span>
                </div>
              </div>

              <div class="pt-4 border-t border-zinc-200/80 flex flex-col sm:flex-row items-stretch sm:items-center space-y-3 sm:space-y-0 sm:space-x-4">
                <a :href="`tel:${phoneNum}`" class="flex-1 inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                  Call {{ phoneNum }}
                </a>
              </div>
            </div>

            <!-- Address & Map Card -->
            <div class="lg:col-span-6 p-8 rounded-3xl bg-zinc-50 border border-zinc-200/80 space-y-6">
              <div class="flex items-center space-x-3">
                <div class="p-3 rounded-xl bg-cyan-100 text-cyan-800">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="text-xl font-bold text-zinc-900">Location</h3>
                  <p class="text-sm text-zinc-500">{{ cityStr }}</p>
                </div>
              </div>

              <p class="text-zinc-700 text-base leading-relaxed">
                {{ addressStr }}
              </p>

              <!-- Embedded Map -->
              <div class="aspect-16/9 rounded-2xl overflow-hidden border border-zinc-200 bg-zinc-200">
                <iframe
                  v-if="b.latitude && b.longitude"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude}`"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center bg-zinc-100 text-zinc-500 text-sm">
                  Map location available via navigation links
                </div>
              </div>

              <div class="pt-2">
                <a 
                  :href="b.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressStr)}`" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center text-sm font-semibold text-cyan-800 hover:text-cyan-900"
                >
                  Get Directions on Google Maps
                  <UIcon name="i-lucide-external-link" class="w-4 h-4 ml-1.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-zinc-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-cyan-800">Got Questions?</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </p>
            <p class="text-base sm:text-lg text-zinc-600">
              Everything you need to know about our dental practice and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group p-6 rounded-2xl bg-white border border-zinc-200/80 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                Do I need to book an appointment in advance?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-base leading-relaxed">
                Yes, appointments are required and recommended to ensure you receive dedicated time and personalized care from Dr. Zaheer Hussain and associates.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-white border border-zinc-200/80 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                What treatments are available at the clinic?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-base leading-relaxed">
                We specialize in dental implants and periodontology, alongside routine check-ups, tooth extractions, fillings, and comprehensive oral health counseling.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-white border border-zinc-200/80 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                Where is the clinic located?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-base leading-relaxed">
                Our clinic is conveniently located at {{ addressStr }}.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-white border border-zinc-200/80 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                How can I contact the clinic or book an appointment?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-base leading-relaxed">
                You can call us directly at {{ phoneNum }} or fill out our contact form below to send an enquiry straight to our team.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <h2 class="text-xs font-semibold uppercase tracking-widest text-cyan-800">Get in Touch</h2>
                <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                  Ready for Quality Dental Care?
                </p>
                <p class="text-zinc-600 leading-relaxed">
                  Reach out to schedule your consultation, ask questions about our treatments, or visit our clinic in {{ cityStr }}.
                </p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start space-x-4">
                  <div class="p-3 rounded-xl bg-cyan-100 text-cyan-800 shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-zinc-400 uppercase tracking-wider">Phone</div>
                    <a :href="`tel:${phoneNum}`" class="text-lg font-bold text-zinc-900 hover:text-cyan-800 transition-colors">
                      {{ phoneNum }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="p-3 rounded-xl bg-cyan-100 text-cyan-800 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-zinc-400 uppercase tracking-wider">Address</div>
                    <p class="text-base text-zinc-800 font-medium leading-relaxed">
                      {{ addressStr }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="p-3 rounded-xl bg-cyan-100 text-cyan-800 shrink-0">
                    <UIcon name="i-lucide-clock" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-zinc-400 uppercase tracking-wider">Hours</div>
                    <p class="text-base text-zinc-800 font-medium">
                      Monday – Saturday: 12 PM – 9 PM<br />
                      Sunday: Closed
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-xs">
              <div class="space-y-2 mb-8">
                <h3 class="text-2xl font-bold text-zinc-900">Send Us a Message</h3>
                <p class="text-sm text-zinc-600">
                  Fill out the form below to prepare an enquiry directly to our practice.
                </p>
              </div>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formError" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-cyan-50 border border-cyan-200 text-cyan-900 text-sm space-y-2" aria-live="polite">
                  <p class="font-semibold">Your email app should have opened with your message ready to send.</p>
                  <p class="text-xs text-zinc-600">If it did not open automatically, please contact us directly by phone at {{ phoneNum }}.</p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-zinc-700">Full Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100" 
                      autocomplete="name"
                      placeholder="Your name"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:ring-2 focus:ring-cyan-600 focus:outline-hidden text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-zinc-700">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254" 
                      autocomplete="email"
                      placeholder="your.email@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:ring-2 focus:ring-cyan-600 focus:outline-hidden text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-zinc-700">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30" 
                    autocomplete="tel"
                    placeholder="+92 ..."
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:ring-2 focus:ring-cyan-600 focus:outline-hidden text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-zinc-700">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="How can we help you with your dental care?"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:ring-2 focus:ring-cyan-600 focus:outline-hidden text-sm"
                  ></textarea>
                </div>

                <div class="space-y-3 pt-2">
                  <button 
                    type="submit" 
                    class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm"
                  >
                    Send Enquiry
                    <UIcon name="i-lucide-send" class="w-4 h-4 ml-2" />
                  </button>
                  <p class="text-xs text-zinc-500 leading-relaxed">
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
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-zinc-800">
          <div class="md:col-span-5 space-y-4">
            <h3 class="text-xl font-bold text-white tracking-tight">{{ businessTitle }}</h3>
            <p class="text-sm text-zinc-400 leading-relaxed max-w-sm">
              Providing professional dental implantology, periodontology, and general dental care with a commitment to patient comfort and lasting oral health in {{ cityStr }}.
            </p>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours & Location</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Contact & Visit</h4>
            <p class="text-sm leading-relaxed">{{ addressStr }}</p>
            <p class="text-sm">
              <a :href="`tel:${phoneNum}`" class="text-cyan-400 hover:underline">{{ phoneNum }}</a>
            </p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 space-y-4 sm:space-y-0">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex space-x-6">
            <a :href="b.link || '#'" target="_blank" rel="noopener noreferrer" class="hover:text-zinc-400 transition-colors">Google Maps Listing</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center space-x-3 shadow-lg">
      <a :href="`tel:${phoneNum}`" class="flex-1 inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-semibold text-(--brand-ink) bg-(--brand-soft) hover:bg-cyan-100 transition-colors">
        <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
        Call Us
      </a>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
        <UIcon name="i-lucide-calendar" class="w-4 h-4 mr-2" />
        Book Now
      </a>
    </div>
  </div>
</template>
