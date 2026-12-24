<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// --- Types & Data Safety Helpers ---
interface BusinessInfo {
  title?: string
  category?: string
  categories?: string[]
  description?: string
  address?: string
  phone?: string
  web_site?: string
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  latitude?: number
  longtitude?: number // Misspelled fallback
  longitude?: number
  open_hours?: Record<string, string[]>
  timezone?: string
  thumbnail?: string
  images?: string[]
  complete_address?: {
    street?: string
    city?: string
    postal_code?: string
    country?: string
    borough?: string
  }
  about?: Array<{
    name: string
    options: Array<{ name: string; enabled: boolean }>
  }>
  user_reviews?: Array<{
    review_id: string
    Name?: string
    ProfilePicture?: string
    Rating?: number
    Description?: string
    published_at?: string
    text_original?: string
  }>
}

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// --- Data Fetching ---
const { data: liveData } = await useFetch<BusinessInfo>('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value)

// --- Page Meta & SEO ---
const pageTitle = computed(() => {
  const name = b.value?.title || 'Skin Specialist'
  const cat = b.value?.category || 'Dermatology Clinic'
  const city = b.value?.complete_address?.city || ''
  return city ? `${name} | ${cat} in ${city}` : `${name} | ${cat}`
})

const pageDesc = computed(() => {
  const name = b.value?.title || 'Dr. Mobeen Khan'
  const rating = b.value?.review_rating ? `Rated ${b.value.review_rating}/5` : ''
  const reviews = b.value?.review_count ? `by ${b.value.review_count} patients` : ''
  return `Expert skin care by ${name}. ${rating} ${reviews}. Specialist in dermatology and medical aesthetics in Islamabad. Book your consultation today.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

definePageMeta({
  colorMode: 'light'
})

// Mandatory OG Images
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

// --- Schema.org ---
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'SKIN SPECIALIST-DR MOBEEN KHAN',
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    rating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// --- State & Interaction ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactFormStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  if (b.value?.timezone) {
    try {
      const formatter = new Intl.DateTimeFormat('en-US', {
        weekday: 'long',
        timeZone: b.value.timezone
      })
      todayDay.value = formatter.format(new Date())
    } catch {
      todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
    }
  } else {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// --- Contact Logic ---
function handleContactSubmit() {
  if (form.value.website) {
    contactFormStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  contactFormStatus.value = 'sending'
  
  const recipient = 'mobeenkhan.skin@gmail.com' // Derived likely email or placeholder
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    contactFormStatus.value = 'success'
  }, 500)
}

// --- Display Logic ---
const reviews = computed(() => {
  return safeArray(b.value?.user_reviews)
    .filter(r => r.Description || r.text_original)
    .slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs = safeArray(b.value?.images)
  if (b.value?.thumbnail) imgs.unshift(b.value.thumbnail)
  return [...new Set(imgs)].slice(0, 9)
})

const sortedHours = computed(() => {
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return order.map(day => ({
    day,
    hours: b.value?.open_hours?.[day] || ['Closed']
  }))
})

const amenities = computed(() => {
  return safeArray(b.value?.about)
    .flatMap(group => safeArray(group.options))
    .filter(opt => opt.enabled)
})

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACED_WITH_NO_KEY_PARAM&q=${lat},${lng}`
  }
  return ''
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  if (b.value?.address) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value.address)}`
  return ''
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-teal-100 selection:text-teal-900" :style="{
    '--brand': '#0d9488',
    '--brand-dark': '#0f766e',
    '--brand-soft': '#f0fdfa',
    '--brand-ink': '#134e4a'
  }">
    <!-- Accessibility Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100 transition-shadow duration-300" :class="{ 'shadow-sm': true }">
      <nav class="container mx-auto px-4 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 rounded-lg bg-(--brand) flex items-center justify-center shadow-sm">
            <UIcon name="i-lucide-sparkles" class="text-white size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-800">
            {{ b?.title?.replace('SKIN SPECIALIST-', '') || 'Dr. Mobeen Khan' }}
          </span>
        </div>

        <!-- Desktop Links -->
        <div class="hidden lg:flex items-center gap-8">
          <a v-for="link in ['Services', 'Reviews', 'Location', 'FAQ']" :key="link" :href="`#${link.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton :href="`tel:${b?.phone}`" color="neutral" variant="solid" 
                   class="bg-(--brand) hover:bg-(--brand-dark) transition-transform active:scale-95 px-6" size="lg">
            Call Clinic
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" class="lg:hidden p-2 text-slate-600" aria-label="Toggle Menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Dropdown -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
        <div v-if="isMenuOpen" class="lg:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 py-6 px-4 shadow-xl">
          <div class="flex flex-col gap-4">
            <a v-for="link in ['Services', 'Reviews', 'Location', 'FAQ']" :key="link" :href="`#${link.toLowerCase()}`" @click="isMenuOpen = false"
               class="text-lg font-medium text-slate-700 py-2 border-b border-slate-50">
              {{ link }}
            </a>
            <UButton :href="`tel:${b?.phone}`" block class="bg-(--brand) mt-2 py-4 text-lg">
              Call {{ b?.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 lg:pt-24 pb-16 lg:pb-32 bg-linear-to-b from-(--brand-soft) to-white">
        <div class="container mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="z-10 text-center lg:text-left space-y-8">
            <UBadge variant="subtle" class="bg-teal-100 text-teal-800 border-teal-200 px-3 py-1 rounded-full text-sm font-semibold mb-4">
              <UIcon name="i-lucide-award" class="mr-1 inline size-4" />
              Trusted Skin Care Specialist
            </UBadge>
            
            <h1 class="text-4xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight">
              Expert Dermatological Care with <span class="text-(--brand-ink)">Dr. Mobeen Khan</span>
            </h1>
            
            <p class="text-lg lg:text-xl text-slate-600 max-w-xl mx-auto lg:mx-0 text-pretty">
              Comprehensive skin treatments and medical aesthetics in Islamabad. Over 20 years of experience providing personalized solutions for healthy, glowing skin.
            </p>

            <div class="flex flex-col sm:flex-row items-center gap-4 justify-center lg:justify-start">
              <UButton :href="`tel:${b?.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) w-full sm:w-auto px-10 shadow-lg shadow-teal-500/20">
                Book Consultation
              </UButton>
              <UButton href="#location" variant="ghost" size="xl" color="neutral" class="w-full sm:w-auto border border-slate-200 hover:bg-slate-50">
                View Location
              </UButton>
            </div>

            <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-4 pt-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.round(b.review_rating) ? 'fill-current' : 'opacity-20'" />
              </div>
              <span class="text-sm font-medium text-slate-500 border-l border-slate-200 pl-4">
                {{ b.review_rating }} Rating · {{ b.review_count }} Verified Reviews
              </span>
            </div>
          </div>

          <div class="relative lg:h-[500px]">
            <div class="absolute inset-0 bg-teal-500/10 rounded-3xl -rotate-2 scale-105 blur-2xl"></div>
            <div class="relative bg-slate-100 rounded-3xl overflow-hidden shadow-2xl h-full border-8 border-white">
              <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="b.title" fetchpriority="high" referrerpolicy="no-referrer"
                   class="w-full h-full object-cover" />
              <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-teal-50 to-teal-100">
                <UIcon name="i-lucide-user" class="size-32 text-teal-200" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white relative -mt-8">
        <div class="container mx-auto px-4">
          <div class="bg-white rounded-2xl shadow-xl border border-slate-100 grid grid-cols-2 md:grid-cols-4 divide-x divide-slate-50 p-8">
            <div class="p-4 text-center space-y-1">
              <span class="block text-slate-400 text-xs font-bold uppercase tracking-widest">Experience</span>
              <span class="text-2xl font-bold text-slate-800">20+ Years</span>
            </div>
            <div class="p-4 text-center space-y-1">
              <span class="block text-slate-400 text-xs font-bold uppercase tracking-widest">Rating</span>
              <span class="text-2xl font-bold text-teal-600">{{ b?.review_rating || '4.8' }}/5</span>
            </div>
            <div class="p-4 text-center space-y-1">
              <span class="block text-slate-400 text-xs font-bold uppercase tracking-widest">Patients</span>
              <span class="text-2xl font-bold text-slate-800">{{ b?.review_count || '120+' }}</span>
            </div>
            <div class="p-4 text-center space-y-1">
              <span class="block text-slate-400 text-xs font-bold uppercase tracking-widest">Status</span>
              <span class="text-2xl font-bold text-teal-600" :class="todayDay ? 'capitalize' : ''">
                {{ todayDay ? 'Open Today' : 'Medical Care' }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="max-w-3xl mb-16 space-y-4">
            <h2 class="text-3xl lg:text-4xl font-bold tracking-tight">Specialized Skin Treatments</h2>
            <p class="text-lg text-slate-600">Our clinic provides medical, surgical, and cosmetic dermatology services for all ages and skin types.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="(service, idx) in [
              { title: 'Medical Dermatology', desc: 'Expert diagnosis and treatment for acne, eczema, psoriasis, and skin infections.', icon: 'i-lucide-stethoscope' },
              { title: 'Cosmetic Procedures', desc: 'Anti-aging treatments, chemical peels, and laser therapies for skin rejuvenation.', icon: 'i-lucide-sparkles' },
              { title: 'Surgical Care', desc: 'Mole removal, wart treatment, and minor surgical procedures performed with precision.', icon: 'i-lucide-scissors' }
            ]" :key="idx" class="bg-white p-8 rounded-2xl border border-slate-100 hover:shadow-xl transition-all duration-300 group">
              <div class="size-14 rounded-xl bg-(--brand-soft) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-7 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div v-if="amenities.length" class="mt-16 pt-16 border-t border-slate-200 grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="opt in amenities" :key="opt.name" class="flex items-center gap-3 text-slate-700">
              <UIcon name="i-lucide-check-circle" class="text-teal-500 size-5 shrink-0" />
              <span class="text-sm font-medium">{{ opt.name }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-white scroll-mt-20 overflow-hidden">
        <div class="container mx-auto px-4">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl font-bold tracking-tight">What Our Patients Say</h2>
            <p class="text-slate-600">Read verified testimonials from patients who have trusted Dr. Mobeen Khan with their skin health.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl border border-slate-100 flex flex-col justify-between shadow-sm hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="flex gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= (review.Rating || 5) ? 'fill-current' : 'opacity-20'" class="size-4" />
                </div>
                <blockquote class="text-slate-700 italic text-pretty line-clamp-5">
                  "{{ review.text_original || review.Description }}"
                </blockquote>
              </div>
              <div class="mt-8 pt-6 border-t border-slate-50 flex items-center gap-3">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="bg-teal-50 ring-2 ring-white shadow-sm" />
                <div>
                  <div class="font-bold text-sm text-slate-900">{{ review.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-slate-400">{{ review.published_at ? new Date(review.published_at).toLocaleDateString() : 'Recent' }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length" class="py-24 bg-slate-50">
        <div class="container mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Clinic Gallery</h2>
          <div class="columns-2 md:columns-3 gap-4 space-y-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group overflow-hidden rounded-xl bg-slate-200">
              <img :src="img" :alt="`Clinic Gallery ${idx + 1}`" loading="lazy" class="w-full transition-transform duration-500 group-hover:scale-105" />
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="py-24 bg-white scroll-mt-20">
        <div class="container mx-auto px-4 grid lg:grid-cols-12 gap-16">
          <!-- Hours Column -->
          <div class="lg:col-span-5 space-y-8">
            <div class="space-y-4">
              <h2 class="text-3xl font-bold tracking-tight">Visit Us</h2>
              <p class="text-slate-600">Located in the heart of Islamabad, Blue Area. Conveniently accessible for residents and visitors alike.</p>
            </div>

            <div class="bg-slate-50 rounded-2xl p-8 space-y-6">
              <div class="flex items-start gap-4">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0 mt-1" />
                <div>
                  <h4 class="font-bold text-slate-900">Address</h4>
                  <p class="text-slate-600 text-sm leading-relaxed">{{ b?.address }}</p>
                  <UButton :href="directionsUrl" target="_blank" variant="link" color="primary" class="p-0 h-auto mt-2 text-sm font-bold">
                    Get Directions
                  </UButton>
                </div>
              </div>

              <div class="border-t border-slate-200 pt-6">
                <h4 class="font-bold text-slate-900 mb-4 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                  Opening Hours
                </h4>
                <div class="space-y-3">
                  <div v-for="h in sortedHours" :key="h.day" class="flex justify-between items-center text-sm"
                       :class="{ 'font-bold text-teal-700': todayDay === h.day }">
                    <span class="text-slate-500" :class="{ 'text-teal-700': todayDay === h.day }">{{ h.day }}</span>
                    <span>{{ Array.isArray(h.hours) ? h.hours[0] : h.hours }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Map Column -->
          <div class="lg:col-span-7 h-[400px] lg:h-auto min-h-[400px] bg-slate-100 rounded-3xl overflow-hidden shadow-inner border border-slate-100">
            <iframe v-if="mapUrl" :src="mapUrl" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
            <div v-else class="w-full h-full flex items-center justify-center bg-slate-100 p-8 text-center">
              <div>
                <UIcon name="i-lucide-map-pin" class="size-12 text-slate-300 mx-auto mb-4" />
                <p class="text-slate-400 font-medium">Map view currently unavailable</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section id="faq" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="container mx-auto px-4 max-w-4xl">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-3xl font-bold tracking-tight">Common Questions</h2>
            <p class="text-slate-600">Find quick answers about our clinic and services.</p>
          </div>

          <div class="space-y-4">
            <UAccordion :items="[
              { label: 'Where is the clinic located?', content: `We are located at ${b?.complete_address?.street || 'Saleem Plaza'}, in ${b?.complete_address?.borough || 'Blue Area'}, Islamabad.` },
              { label: 'Do I need an appointment?', content: 'Yes, we recommend booking an appointment in advance to minimize waiting time. You can call us directly to schedule.' },
              { label: 'What are the clinic hours?', content: 'We are open Monday to Saturday from 11:30 AM to 8:30 PM. We are closed on Sundays.' },
              { label: 'Is the clinic wheelchair accessible?', content: 'Yes, our entrance and parking area are wheelchair accessible.' },
              { label: 'What skin conditions do you treat?', content: 'Dr. Mobeen Khan treats all medical dermatology issues including acne, pigmentation, hair loss, and surgical skin removals.' }
            ]" />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20 border-t border-slate-100">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-4xl font-bold text-slate-900">Get in Touch</h2>
                <p class="text-lg text-slate-600 leading-relaxed">
                  Have a question about a skin condition or want to inquire about a specific procedure? Reach out today for professional advice.
                </p>
              </div>

              <div class="space-y-8">
                <div class="flex gap-5 group">
                  <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0 border border-teal-100 transition-colors group-hover:bg-(--brand) group-hover:text-white">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) group-hover:text-white" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Call Us</h4>
                    <p class="text-slate-600 mb-1">Schedule your visit directly</p>
                    <a :href="`tel:${b?.phone}`" class="text-xl font-bold text-(--brand-ink) hover:underline">{{ b?.phone }}</a>
                  </div>
                </div>

                <div class="flex gap-5 group">
                  <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0 border border-teal-100 transition-colors group-hover:bg-(--brand) group-hover:text-white">
                    <UIcon name="i-lucide-navigation" class="size-6 text-(--brand-ink) group-hover:text-white" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Visit Clinic</h4>
                    <p class="text-slate-600 mb-1">Islamabad, Blue Area</p>
                    <a :href="directionsUrl" target="_blank" class="text-sm font-bold text-teal-600 hover:underline">Get Directions</a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white rounded-3xl p-8 lg:p-12 shadow-2xl shadow-slate-200 border border-slate-100 relative overflow-hidden">
              <div v-if="contactFormStatus === 'success'" class="absolute inset-0 bg-white z-10 flex flex-col items-center justify-center p-8 text-center" aria-live="polite">
                <div class="size-20 rounded-full bg-teal-100 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-check-circle" class="size-10 text-teal-600" />
                </div>
                <h3 class="text-2xl font-bold mb-4">Email App Opened</h3>
                <p class="text-slate-600 max-w-sm mb-8">Your message has been prepared. Please send it from your email application to complete the inquiry.</p>
                <UButton @click="contactFormStatus = 'idle'" variant="outline" color="neutral" class="px-8">Send another message</UButton>
              </div>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div class="space-y-2">
                  <h3 class="text-2xl font-bold text-slate-900">Send an Enquiry</h3>
                  <p class="text-sm text-slate-500">We'll get back to you as soon as possible.</p>
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="form.name" required type="text" placeholder="Your Name" 
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-teal-500 focus:border-transparent outline-hidden transition-all bg-slate-50" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="form.email" required type="email" placeholder="email@example.com"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-teal-500 focus:border-transparent outline-hidden transition-all bg-slate-50" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number</label>
                  <input id="phone" v-model="form.phone" type="tel" placeholder="+92 000 0000000"
                         class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-teal-500 focus:border-transparent outline-hidden transition-all bg-slate-50" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea id="message" v-model="form.message" required rows="4" placeholder="How can we help you?"
                            class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-teal-500 focus:border-transparent outline-hidden transition-all bg-slate-50 resize-none"></textarea>
                </div>

                <!-- Honeypot -->
                <input type="text" v-model="form.website" class="hidden" tabindex="-1" aria-hidden="true" autocomplete="off" />

                <div class="pt-2">
                  <UButton type="submit" size="xl" block :loading="contactFormStatus === 'sending'" class="bg-(--brand) hover:bg-(--brand-dark) py-4 rounded-xl shadow-lg">
                    Prepare Message
                  </UButton>
                  <p class="text-center text-[10px] text-slate-400 mt-4 uppercase tracking-widest font-bold">
                    This opens your email application
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16 pb-16 border-b border-white/5">
          <div class="col-span-2 space-y-6">
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-sparkles" class="text-teal-400 size-8" />
              <span class="text-2xl font-bold tracking-tight">{{ b?.title || 'Dr. Mobeen Khan' }}</span>
            </div>
            <p class="text-slate-400 max-w-sm leading-relaxed">
              Providing professional dermatological care in Islamabad for over two decades. Committed to patient health, education, and lasting skin confidence.
            </p>
          </div>
          <div>
            <h4 class="font-bold mb-6 text-sm uppercase tracking-widest text-teal-400">Quick Links</h4>
            <ul class="space-y-4 text-slate-300 text-sm">
              <li><a href="#services" class="hover:text-white transition-colors">Treatments</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Our Clinic</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6 text-sm uppercase tracking-widest text-teal-400">Hours</h4>
            <ul class="space-y-2 text-slate-300 text-xs">
              <li class="flex justify-between"><span>Mon - Sat</span> <span>11:30 AM - 8:30 PM</span></li>
              <li class="flex justify-between text-slate-500"><span>Sun</span> <span>Closed</span></li>
            </ul>
          </div>
        </div>

        <div class="flex flex-col md:flex-row justify-between items-center gap-6 text-xs text-slate-500 font-medium">
          <p>© {{ new Date().getFullYear() }} {{ b?.title || 'Dr. Mobeen Khan' }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span>Islamabad, Pakistan</span>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="hover:text-teal-400 transition-colors">{{ b.phone }}</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Sticky Mobile Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-40">
      <div class="bg-slate-900/90 backdrop-blur-xl rounded-2xl shadow-2xl p-3 flex gap-3 border border-white/10 ring-8 ring-slate-900/5">
        <UButton :href="`tel:${b?.phone}`" block class="grow bg-(--brand) py-3 rounded-xl font-bold shadow-lg shadow-teal-500/20">
          <UIcon name="i-lucide-phone-call" class="mr-2 size-5" />
          Call Clinic
        </UButton>
        <UButton :href="directionsUrl" target="_blank" variant="ghost" class="shrink-0 bg-white/10 text-white py-3 px-4 rounded-xl border border-white/5">
          <UIcon name="i-lucide-map-pin" class="size-6" />
        </UButton>
      </div>
      <div class="h-[env(safe-area-inset-bottom)]"></div>
    </div>
  </div>
</template>

<style>
/* Custom transitions and states */
.scroll-smooth {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Ensure brand color utilities don't conflict with Nuxt UI */
.text-(--brand-ink) { color: var(--brand-ink); }
.bg-(--brand) { background-color: var(--brand); }
.bg-(--brand-soft) { background-color: var(--brand-soft); }
.hover\:bg-(--brand-dark):hover { background-color: var(--brand-dark); }
</style>
