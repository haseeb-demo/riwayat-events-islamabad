<script setup lang="ts">
// Technical Requirements: definePageMeta for light mode only
definePageMeta({
  colorMode: 'light',
})

// Data Embedding: Verbatim from source
const business = {
  title: "Riwayat Events Islamabad",
  category: "Event planner",
  categories: ["Event planner"],
  address: "Golf City Ave, opposite Bahria Warehouse, Islamabad, 44000, Pakistan",
  complete_address: {
    street: "Golf City Ave, opposite Bahria Warehouse",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  phone: "+92 316 9192395",
  review_count: 15,
  review_rating: 4.9,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 1, "5": 14 },
  latitude: 33.789324,
  longitude: 73.279833,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcBwvfajvX2vMuRE8Ln-8ZexY0hzfVa-AK5qb08isa3sEIxsNws6R8TUU6QmImWILrsHU-NOzqPWVjaiJolYVhxPjHsi4jyYJzr-LqdtxsOGr2bkNoa0vsnu6Nb5T6t4wJcR6wvyPUQwGGc=w1200-k-no",
  open_hours: {
    "Monday": ["11:30 AM–6:30 PM"],
    "Tuesday": ["11:30 AM–6:30 PM"],
    "Wednesday": ["11:30 AM–6:30 PM"],
    "Thursday": ["11:30 AM–6:30 PM"],
    "Friday": ["11:30 AM–6:30 PM"],
    "Saturday": ["11:30 AM–6:30 PM"],
    "Sunday": ["10 AM–6:30 PM"]
  },
  about: [
    {
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Nadine RT",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIoI0KLe3gPRGyVWMfsP0nalgaKwWQo7jfRwevU224wgL-pYg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "We cannot recommend Riwayat enough! Riwayat is a truly trustworthy, professional, and reliable company. For over a year, we planned my little sister’s Nikkah from abroad, and Alhamdulillah, the whole experience was full of wonderful surprises. From the decoration to the food and the service, everything was absolutely perfect! They truly manage everything from A to Z, which makes such a huge difference, especially when you are organising an event from overseas.",
      When: "a month ago",
      published_at: "2026-10-28T08:31:00.995221Z",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLcS8GHzfRHOIQUPdbILfBLzegOUb20cFNW8u9XozgWt2hlT5n_Cv8yF8eI4YDCK68OVMflFDCmCMutzNMiQHhgPUoYpGfiG0OXKe0hlc5BBi_dCzNk_NSY_hh7JWxi9ryqjYFCc5721CP0v=k-no"]
    },
    {
      Name: "Miss Mir",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWYVLuvKrnaoKvIc3DYvgr8Awrl1EZnfZvlq76aw3OoRGpzqsQw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent service and beautiful decorations! Everything was set up on time, and the venue looked elegant. Highly recommend for any wedding event.",
      published_at: "2026-07-07T07:26:23.146452Z",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdwzjPKXqEEzmaim73JMmsPRpd8XZNQcCW-Hz5hYny4SrRHyEfcOOJs95rpL0OCE6UUvEKceVT81PY5qSja7-4hhYfhTL2A5CcvQMsRmaU7fnhIo5T6Y6SXy6kSoB3MIpEHznLek-O2U7tG=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLf4iivaZuP0nnIOPRJuLf3ZC4HpD3DkrArDCbJYDaaA2ZsJ5S77sZuds51ByCZgMumlZsEEsJRZl_4_R_50dYfDO8iBrcvOYjuRcSKp-3w0iiS9isNBKCxig41AHGynSk0CngAGWQyPsFM=k-no"
      ]
    },
    {
      Name: "Abdul Moiz Kiyani",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWoCGMP6Bu-ZV0VXNTUjFQsA_82AIRtkVwU_iauYd_JZXy8zuaM=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I am beyond impressed with the incredible decoration and outstanding service! Every detail was thoughtfully planned and executed, creating a stunning ambiance that exceeded my expectations.",
      published_at: "2024-11-18T16:08:40.877188Z",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdL9s3ZFuNVCg_AEabLlsAxJYivPTYtIj3e-2D6FV-SqE5pniwbRVxgyFgIMvNqa1NMmMYxRcKHf33yCZKP7t0OejFY6M45j8I1cZ9v7xP8xpApaupDugwAkrwIUvCqeGnkxlQT=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLea5L2B0gy62aOhuGIK41RTrsV4LzMFX6HZTJIxTuUaaxyK-cCUdkq7e93O49Nfxhj1zNUB2XDZR269TxqNmbhtxeseMzRcHTScTZa4EimFiHMXzYTFCuQUOV-yerO8XJgFChdYZA=k-no"
      ]
    },
    {
      Name: "billaal abbassi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLIIF32EqEeHkICzblfKyqLgt3eyARRoI8F1H5CkKTx1iseSQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best event planner. Best nikkah destination event planner in Islamabad. I will suggest them for every event you wanna decor. Highly recommended",
      published_at: "2025-09-26T10:05:54.067994Z",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLfqpPUbz0g7yDGTwTC9vLu816b9HWSrt_x3HMpk1oPHOjyXmkqrNG0Dkf6ST7Axq5h5YPzyDpgL_Y97_4BruczGGNQxC_CufJyfZ10gD6_RMFY2Xkousftx6avwybfX6AWWJ9xH6dAjxhbG=k-no"]
    }
  ],
  place_id: "ChIJ2cIVGZjd3zgRioaaX1DDeNI",
  link: "https://www.google.com/maps/place/Riwayat+Events+Islamabad/data=!4m7!3m6!1s0x38dfdd981915c2d9:0xd278c3505f9a868a!8m2!3d33.789324!4d73.279833!16s%2Fg%2F11jz9lkv7f!19sChIJ2cIVGZjd3zgRioaaX1DDeNI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
}

// Accent Colors: Emerald Green for tradition and elegance
const brandStyles = {
  '--brand': '#064e3b',
  '--brand-dark': '#022c22',
  '--brand-soft': '#ecfdf5',
  '--brand-ink': '#064e3b'
}

// Computed & Helpers
const formattedPhone = computed(() => business.phone.replace(/\s/g, ''))
const telLink = computed(() => `tel:${formattedPhone.value.replace(/[^\d+]/g, '')}`)

const fullAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.city,
    business.complete_address.postal_code,
    business.complete_address.country
  ].filter(p => p && p.trim())
  return parts.join(', ')
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})

const galleryImages = computed(() => {
  const imgs = new Set<string>()
  if (business.thumbnail) imgs.add(business.thumbnail)
  business.user_reviews.forEach(rev => {
    rev.Images?.forEach(img => imgs.add(img))
  })
  return Array.from(imgs)
})

const isMounted = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  isMounted.value = true
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch (e) {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => { isMobileMenuOpen.value = !isMobileMenuOpen.value }
const closeMobileMenu = () => { isMobileMenuOpen.value = false }

// SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | Premium Event Planner in Islamabad`,
  description: `Professional Nikkah and wedding planning services in Islamabad. Highly rated for stunning decorations and seamless event management, especially for overseas families.`,
  ogTitle: `${business.title} | Event Planner Islamabad`,
  ogDescription: `Specialized Nikkah destination event planning with a 4.9-star rating. Trusted A to Z event management and elegant decorations in Islamabad.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG image calls - STRICT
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

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

// Refs for individual review expanded states
const expandedReviews = ref<Record<number, boolean>>({})
const toggleReview = (idx: number) => {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white font-sans text-slate-900 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:ring-2 focus:ring-(--brand) focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6">
        <div class="flex items-center gap-2">
          <span class="text-xl font-serif font-bold tracking-tight text-(--brand-ink)">Riwayat</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a href="#" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">Home</a>
          <a href="#about" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">About</a>
          <a href="#gallery" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">Portfolio</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">Contact</a>
        </nav>

        <div class="flex items-center gap-4">
          <a :href="telLink" class="hidden rounded-full bg-(--brand) px-5 py-2.5 text-sm font-semibold text-white transition-all hover:bg-(--brand-dark) active:scale-95 sm:block motion-reduce:transition-none">
            Call to Book
          </a>
          <button @click="toggleMobileMenu" class="rounded-md p-2 text-slate-600 md:hidden" aria-label="Toggle menu" :aria-expanded="isMobileMenuOpen">
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" class="absolute inset-x-0 top-full border-b border-slate-100 bg-white p-4 shadow-xl md:hidden">
          <nav class="flex flex-col gap-4">
            <a href="#" @click="closeMobileMenu" class="text-lg font-medium text-slate-900">Home</a>
            <a href="#about" @click="closeMobileMenu" class="text-lg font-medium text-slate-900">About</a>
            <a href="#gallery" @click="closeMobileMenu" class="text-lg font-medium text-slate-900">Portfolio</a>
            <a href="#reviews" @click="closeMobileMenu" class="text-lg font-medium text-slate-900">Reviews</a>
            <a href="#contact" @click="closeMobileMenu" class="text-lg font-medium text-slate-900">Contact</a>
            <a :href="telLink" class="mt-2 w-full rounded-lg bg-(--brand) py-3 text-center font-bold text-white">Call Now</a>
          </nav>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-slate-50 pt-16 pb-24 md:pt-24 md:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="max-w-2xl">
              <div class="mb-6 flex items-center gap-2">
                <UBadge color="neutral" variant="subtle" class="rounded-full px-3 py-1">
                  {{ business.category }}
                </UBadge>
                <div class="flex items-center gap-1 text-sm font-medium text-slate-600">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  <span>{{ business.review_rating }} ({{ business.review_count }} Reviews)</span>
                </div>
              </div>
              <h1 class="font-serif text-4xl font-bold tracking-tight text-slate-900 sm:text-6xl md:text-7xl">
                {{ business.title }}
              </h1>
              <p class="mt-6 text-pretty text-lg leading-relaxed text-slate-600 sm:text-xl">
                Elegant decorations and seamless A to Z event management in Islamabad. Specialized in Nikkah destination planning with a focus on overseas families and meticulous detail.
              </p>
              <div class="mt-10 flex flex-wrap gap-4">
                <a :href="telLink" class="inline-flex items-center gap-2 rounded-full bg-(--brand) px-8 py-4 text-lg font-bold text-white shadow-lg shadow-emerald-900/10 transition-all hover:bg-(--brand-dark) hover:shadow-xl active:scale-95 motion-reduce:transition-none">
                  <UIcon name="i-lucide-phone" class="size-5" />
                  Start Planning
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 rounded-full border border-slate-200 bg-white px-8 py-4 text-lg font-bold text-slate-900 transition-all hover:border-(--brand) hover:text-(--brand-ink) active:scale-95 motion-reduce:transition-none">
                  Get Directions
                </a>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-16/10 overflow-hidden rounded-2xl shadow-2xl md:aspect-4/3">
                <img 
                  :src="business.thumbnail" 
                  :alt="`${business.title} – ${business.category}`"
                  class="h-full w-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
              </div>
              <!-- Decorative Accent -->
              <div class="absolute -top-6 -right-6 -z-10 size-48 rounded-full bg-(--brand-soft) blur-3xl"></div>
              <div class="absolute -bottom-6 -left-6 -z-10 size-48 rounded-full bg-amber-50 blur-3xl"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <div class="border-y border-slate-100 bg-white py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-wrap justify-between gap-y-6">
            <div class="flex items-center gap-3">
              <div class="flex size-10 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Location</p>
                <p class="text-sm font-medium text-slate-900">Islamabad, PK</p>
              </div>
            </div>
            <div class="flex items-center gap-3">
              <div class="flex size-10 items-center justify-center rounded-full bg-amber-50 text-amber-700">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Google Rating</p>
                <p class="text-sm font-medium text-slate-900">{{ business.review_rating }} / 5.0</p>
              </div>
            </div>
            <div class="flex items-center gap-3">
              <div class="flex size-10 items-center justify-center rounded-full bg-blue-50 text-blue-700">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div v-if="isMounted && todayDay">
                <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Today</p>
                <p class="text-sm font-medium text-slate-900">{{ business.open_hours[todayDay]?.[0] || 'Closed' }}</p>
              </div>
              <div v-else>
                <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Operating Hours</p>
                <p class="text-sm font-medium text-slate-900">7 Days a Week</p>
              </div>
            </div>
            <div class="flex items-center gap-3">
              <div class="flex size-10 items-center justify-center rounded-full bg-purple-50 text-purple-700">
                <UIcon name="i-lucide-check-circle" class="size-5" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Nikkah Specialized</p>
                <p class="text-sm font-medium text-slate-900">Destination Events</p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2 lg:items-center">
            <div>
              <h2 class="font-serif text-3xl font-bold text-slate-900 sm:text-4xl">Exquisite Events, Professionally Managed</h2>
              <div class="mt-8 space-y-6 text-lg text-slate-600">
                <p>
                  At {{ business.title }}, we believe every tradition deserves a beautiful celebration. Our team is dedicated to creating stunning, elegant atmospheres for Nikkahs and weddings throughout Islamabad.
                </p>
                <p>
                  Clients and overseas families describe our service as trustworthy and reliable. From beautifully organized food to breathtaking decorations, we manage every little detail from A to Z, providing peace of mind from a distance.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-2 gap-4">
                <div v-for="opt in business.about[0].options" :key="opt.name" class="flex items-center gap-3 rounded-lg border border-slate-100 bg-slate-50 p-4">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink)" />
                  <span class="text-sm font-medium text-slate-700">{{ opt.name }}</span>
                </div>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <img 
                  :src="business.user_reviews[0].Images[0]" 
                  class="h-64 w-full rounded-2xl object-cover shadow-lg" 
                  alt="Elegant event decoration by Riwayat Events" 
                  loading="lazy" 
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
                <img 
                  :src="business.user_reviews[1].Images[0]" 
                  class="h-48 w-full rounded-2xl object-cover shadow-lg" 
                  alt="Floral arrangements for Nikkah ceremony" 
                  loading="lazy" 
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="pt-8">
                <img 
                  :src="business.user_reviews[2].Images[1]" 
                  class="h-96 w-full rounded-2xl object-cover shadow-lg" 
                  alt="Wedding venue ambiance by Riwayat Events" 
                  loading="lazy" 
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Portfolio Gallery -->
      <section id="gallery" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 text-center">
            <h2 class="font-serif text-3xl font-bold text-slate-900 sm:text-4xl">Our Work in Detail</h2>
            <p class="mt-4 text-lg text-slate-600">Photography shared by guests and families from recent Islamabad events.</p>
          </div>
          <div class="grid grid-cols-2 gap-4 md:grid-cols-3 lg:gap-6">
            <div v-for="(img, idx) in galleryImages.slice(0, 9)" :key="idx" class="group relative overflow-hidden rounded-xl bg-slate-200">
              <img 
                :src="img" 
                class="aspect-square h-full w-full object-cover transition-transform duration-500 group-hover:scale-110" 
                :alt="`Event photo ${idx + 1} from Riwayat Events`" 
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-linear-to-t from-black/60 via-transparent to-transparent opacity-0 transition-opacity group-hover:opacity-100"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-3">
            <div>
              <h2 class="font-serif text-3xl font-bold text-slate-900">Trusted by Families</h2>
              <div class="mt-8 flex items-baseline gap-2">
                <span class="text-6xl font-bold text-slate-900">{{ business.review_rating }}</span>
                <span class="text-xl text-slate-400">/ 5.0</span>
              </div>
              <div class="mt-4 flex gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6" :class="i <= Math.floor(business.review_rating) ? 'fill-amber-400 text-amber-400' : 'text-slate-200'" />
              </div>
              <p class="mt-4 text-sm font-medium text-slate-500">Based on {{ business.review_count }} Google Reviews</p>
              
              <!-- Review Bars -->
              <div class="mt-10 space-y-3">
                <div v-for="star in [5,4,3,2,1]" :key="star" class="flex items-center gap-3">
                  <span class="w-2 text-sm font-medium text-slate-600">{{ star }}</span>
                  <div class="h-2 flex-1 rounded-full bg-slate-100 overflow-hidden">
                    <div 
                      class="h-full bg-amber-400 transition-all duration-1000" 
                      :style="{ width: `${(business.reviews_per_rating[star.toString() as keyof typeof business.reviews_per_rating] || 0) / business.review_count * 100}%` }"
                    ></div>
                  </div>
                </div>
              </div>
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="mt-12 inline-flex items-center gap-2 font-bold text-(--brand-ink) hover:underline">
                Read all reviews on Google
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <div class="lg:col-span-2">
              <div class="grid gap-8 sm:grid-cols-2">
                <div v-for="(review, idx) in business.user_reviews" :key="idx" class="rounded-2xl border border-slate-100 bg-white p-6 shadow-sm transition-all hover:shadow-md">
                  <div class="flex items-center gap-3 mb-4">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" class="bg-slate-100" />
                    <div>
                      <p class="text-sm font-bold text-slate-900">{{ review.Name }}</p>
                      <div class="flex gap-0.5">
                        <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3" :class="i <= review.Rating ? 'fill-amber-400 text-amber-400' : 'text-slate-200'" />
                      </div>
                    </div>
                  </div>
                  <div class="relative">
                    <p class="text-sm leading-relaxed text-slate-600 whitespace-pre-line" :class="{ 'line-clamp-4': !expandedReviews[idx] }">
                      {{ review.Description }}
                    </p>
                    <button 
                      v-if="review.Description.length > 200"
                      @click="toggleReview(idx)"
                      class="mt-2 text-xs font-bold text-(--brand-ink) hover:underline"
                    >
                      {{ expandedReviews[idx] ? 'Read less' : 'Read more' }}
                    </button>
                  </div>
                  <p class="mt-4 text-[10px] font-semibold uppercase tracking-widest text-slate-400">
                    {{ new Date(review.published_at).toLocaleDateString('en-US', { month: 'long', year: 'numeric' }) }}
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section class="bg-(--brand-soft) py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div>
              <h2 class="font-serif text-3xl font-bold text-(--brand-ink)">Planning Availability</h2>
              <p class="mt-4 text-lg text-slate-700">We welcome inquiries and site visits during our standard operating hours. For destination Nikkah planning, our team is available for remote consultations.</p>
              <div class="mt-10 inline-block overflow-hidden rounded-xl border border-emerald-100 bg-white shadow-xl">
                <table class="w-full text-left">
                  <thead class="bg-slate-50 text-xs font-bold uppercase tracking-wider text-slate-500">
                    <tr>
                      <th class="px-6 py-4">Day</th>
                      <th class="px-6 py-4 text-right">Hours</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100">
                    <tr 
                      v-for="(hours, day) in business.open_hours" 
                      :key="day"
                      :class="{ 'bg-(--brand-soft) font-bold': isMounted && day === todayDay }"
                    >
                      <td class="px-6 py-4 text-sm text-slate-700">{{ day }}</td>
                      <td class="px-6 py-4 text-right text-sm font-medium text-slate-900">{{ hours[0] }}</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>
            <div class="hidden lg:block">
              <div class="relative overflow-hidden rounded-3xl">
                <img 
                  :src="galleryImages[galleryImages.length - 1]" 
                  class="h-[600px] w-full object-cover" 
                  alt="A beautiful event setup in Islamabad" 
                  loading="lazy" 
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute inset-0 bg-linear-to-t from-(--brand) to-transparent opacity-40"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Map -->
      <section id="contact" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="font-serif text-3xl font-bold text-slate-900">Visit Our Office</h2>
              <div class="mt-10 space-y-8">
                <div class="flex items-start gap-6">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-2xl bg-slate-50 text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Address</h3>
                    <p class="mt-2 text-lg text-slate-600">{{ fullAddress }}</p>
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-4 inline-flex items-center gap-1 font-bold text-(--brand-ink) hover:underline">
                      Get Directions on Google Maps
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-6">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-2xl bg-slate-50 text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Phone</h3>
                    <p class="mt-2 text-lg text-slate-600">{{ business.phone }}</p>
                    <a :href="telLink" class="mt-4 inline-flex items-center gap-1 font-bold text-(--brand-ink) hover:underline">
                      Call for Consultation
                    </a>
                  </div>
                </div>

                <div class="rounded-2xl border border-(--brand-soft) bg-slate-50 p-8">
                  <h3 class="font-serif text-xl font-bold text-slate-900">Let's Create Your Tradition</h3>
                  <p class="mt-4 text-slate-600">Specialized event planning for weddings and Nikkahs. Trusted by over 15 families with a near-perfect rating.</p>
                  <a :href="telLink" class="mt-8 block w-full rounded-xl bg-(--brand) py-4 text-center font-bold text-white shadow-md transition-transform hover:bg-(--brand-dark) active:scale-95">
                    Call Today
                  </a>
                </div>
              </div>
            </div>

            <div class="overflow-hidden rounded-3xl border border-slate-100 shadow-xl">
              <iframe 
                :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&z=16&output=embed`" 
                class="h-full min-h-[400px] w-full border-0"
                loading="lazy" 
                :title="`Map showing ${business.title}`"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-100 bg-white py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 sm:grid-cols-2 lg:grid-cols-4">
          <div class="lg:col-span-1">
            <span class="font-serif text-2xl font-bold text-(--brand-ink)">Riwayat</span>
            <p class="mt-6 text-pretty text-sm leading-relaxed text-slate-500">
              Islamabad's trusted event planner for elegant decorations and seamless A to Z management of Nikkah and wedding ceremonies.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-slate-900">Navigation</h4>
            <nav class="mt-6 flex flex-col gap-3">
              <a href="#" class="text-sm text-slate-500 hover:text-(--brand-ink)">Home</a>
              <a href="#about" class="text-sm text-slate-500 hover:text-(--brand-ink)">About</a>
              <a href="#gallery" class="text-sm text-slate-500 hover:text-(--brand-ink)">Portfolio</a>
              <a href="#reviews" class="text-sm text-slate-500 hover:text-(--brand-ink)">Reviews</a>
              <a href="#contact" class="text-sm text-slate-500 hover:text-(--brand-ink)">Contact</a>
            </nav>
          </div>
          <div>
            <h4 class="font-bold text-slate-900">Operating Hours</h4>
            <div class="mt-6 space-y-2 text-sm text-slate-500">
              <p class="flex justify-between"><span>Mon - Sat:</span> <span>11:30 AM – 6:30 PM</span></p>
              <p class="flex justify-between"><span>Sunday:</span> <span>10:00 AM – 6:30 PM</span></p>
            </div>
          </div>
          <div>
            <h4 class="font-bold text-slate-900">Connect</h4>
            <div class="mt-6 space-y-4">
              <a :href="telLink" class="flex items-center gap-2 text-sm text-slate-500 hover:text-(--brand-ink)">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ business.phone }}
              </a>
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2 text-sm text-slate-500 hover:text-(--brand-ink)">
                <UIcon name="i-lucide-globe" class="size-4" />
                Google Listing
              </a>
              <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2 text-sm text-slate-500 hover:text-(--brand-ink)">
                <UIcon name="i-lucide-map" class="size-4" />
                Get Directions
              </a>
            </div>
          </div>
        </div>
        <div class="mt-16 border-t border-slate-100 pt-8 text-center">
          <p class="text-xs text-slate-400">
            &copy; {{ new Date().getFullYear() }} {{ business.title }}. Photos shared by customers via Google. All rights reserved.
          </p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Custom Serif for elegant brand feel */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400..900;1,400..900&display=swap');

.font-serif {
  font-family: 'Playfair Display', serif;
}

/* Base styles to ensure standard Tailwind 4 behavior */
:root {
  scroll-padding-top: 5rem;
}
</style>
