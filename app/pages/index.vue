<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Single business data source with defensive fallback
const embeddedData = {
  longitude: 73.279833,
  input_id: "03e0129f-2145-4e44-bd70-8d6b44b3b2f0",
  link: "https://www.google.com/maps/place/Riwayat+Events+Islamabad/data=!4m7!3m6!1s0x38dfdd981915c2d9:0xd278c3505f9a868a!8m2!3d33.789324!4d73.279833!16s%2Fg%2F11jz9lkv7f!19sChIJ2cIVGZjd3zgRioaaX1DDeNI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  cid: "15166086495138907786",
  title: "Riwayat Events Islamabad",
  categories: ["Event planner"],
  category: "Event planner",
  address: "Golf City Ave, opposite Bahria Warehouse, Islamabad, 44000, Pakistan",
  open_hours: {
    Friday: ["11:30 AM–6:30 PM"],
    Monday: ["11:30 AM–6:30 PM"],
    Saturday: ["11:30 AM–6:30 PM"],
    Sunday: ["10 AM–6:30 PM"],
    Thursday: ["11:30 AM–6:30 PM"],
    Tuesday: ["11:30 AM–6:30 PM"],
    Wednesday: ["11:30 AM–6:30 PM"]
  },
  phone: "+92 316 9192395",
  plus_code: "Q7QH+PW Islamabad, Pakistan",
  review_count: 15,
  review_rating: 4.9,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 1, "5": 14 },
  latitude: 33.789324,
  longtitude: 73.279833,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcBwvfajvX2vMuRE8Ln-8ZexY0hzfVa-AK5qb08isa3sEIxsNws6R8TUU6QmImWILrsHU-NOzqPWVjaiJolYVhxPjHsi4jyYJzr-LqdtxsOGr2bkNoa0vsnu6Nb5T6t4wJcR6wvyPUQwGGc=w426-h240-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJ2cIVGZjd3zgRioaaX1DDeNI",
  complete_address: {
    street: "Golf City Ave, opposite Bahria Warehouse",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  about: [
    {
      id: "accessibility",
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
      Name: "Miss Mir",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWYVLuvKrnaoKvIc3DYvgr8Awrl1EZnfZvlq76aw3OoRGpzqsQw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent service and beautiful decorations! Everything was set up on time, and the venue looked elegant. Highly recommend for any wedding event.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdwzjPKXqEEzmaim73JMmsPRpd8XZNQcCW-Hz5hYny4SrRHyEfcOOJs95rpL0OCE6UUvEKceVT81PY5qSja7-4hhYfhTL2A5CcvQMsRmaU7fnhIo5T6Y6SXy6kSoB3MIpEHznLek-O2U7tG=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLf4iivaZuP0nnIOPRJuLf3ZC4HpD3DkrArDCbJYDaaA2ZsJ5S77sZuds51ByCZgMumlZsEEsJRZl_4_R_50dYfDO8iBrcvOYjuRcSKp-3w0iiS9isNBKCxig41AHGynSk0CngAGWQyPsFM=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfhJtuMDtAFVAi7CNNcAKRmC3-pscr-76Vm_MD5SgT6HiEMkadrtRaezpz6A9bEmop6nNNw37N8sSQJS-Co1ICkqloV9RS4WW4pc-FC1V1ec6QxuxEVGjoZGJTDNGEJS_QXo_isppg4wfe_=k-no"
      ],
      When: "4 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21GdmF6RXlkRFY2U2t4cExVWlZiR0pGYTA5T1owRRAB",
      published_at: "2026-07-07T07:26:23.146452Z"
    },
    {
      Name: "Nadine RT",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIoI0KLe3gPRGyVWMfsP0nalgaKwWQo7jfRwevU224wgL-pYg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "We cannot recommend Riwayat enough! Riwayat is a truly trustworthy, professional, and reliable company. For over a year, we planned my little sister’s Nikkah from abroad, and Alhamdulillah, the whole experience was full of wonderful surprises. From the decoration to the food and the service, everything was absolutely perfect!",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcS8GHzfRHOIQUPdbILfBLzegOUb20cFNW8u9XozgWt2hlT5n_Cv8yF8eI4YDCK68OVMflFDCmCMutzNMiQHhgPUoYpGfiG0OXKe0hlc5BBi_dCzNk_NSY_hh7JWxi9ryqjYFCc5721CP0v=k-no"
      ],
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xabVExQnFaMmwxUlVkaFNFRk9RVEJCVUZSaVprRRAB",
      published_at: "2026-10-28T08:31:00.995221Z"
    },
    {
      Name: "Abdul Moiz Kiyani",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWoCGMP6Bu-ZV0VXNTUjFQsA_82AIRtkVwU_iauYd_JZXy8zuaM=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I am beyond impressed with the incredible decoration and outstanding service! Every detail was thoughtfully planned and executed, creating a stunning ambiance that exceeded my expectations.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdL9s3ZFuNVCg_AEabLlsAxJYivPTYtIj3e-2D6FV-SqE5pniwbRVxgyFgIMvNqa1NMmMYxRcKHf33yCZKP7t0OejFY6M45j8I1cZ9v7xP8xpApaupDugwAkrwIUvCqeGnkxlQT=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLea5L2B0gy62aOhuGIK41RTrsV4LzMFX6HZTJIxTuUaaxyK-cCUdkq7e93O49Nfxhj1zNUB2XDZR269TxqNmbhtxeseMzRcHTScTZa4EimFiHMXzYTFCuQUOV-yerO8XJgFChdYZA=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLd6AR70jdye3VDH676TF1gZb3ulGn3-DuPiuDPmnrskYBxlY2HsquAP4ffn4gLvNyr_S6FxE3Q5h89HKXxpoSU1spocTSduuMF9VooPP7wG0cLg-mpAD7KjM04yRqFP7i5VGszk=k-no"
      ],
      When: "2 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUQzMDhtVmFREAE",
      published_at: "2024-11-18T16:08:40.877188Z"
    },
    {
      Name: "billaal abbassi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLIIF32EqEeHkICzblfKyqLgt3eyARRoI8F1H5CkKTx1iseSQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best event planner. Best nikkah destination event planner in Islamabad. I will suggest them for every event you wanna decor. Highly recommended",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfqpPUbz0g7yDGTwTC9vLu816b9HWSrt_x3HMpk1oPHOjyXmkqrNG0Dkf6ST7Axq5h5YPzyDpgL_Y97_4BruczGGNQxC_CufJyfZ10gD6_RMFY2Xkousftx6avwybfX6AWWJ9xH6dAjxhbG=k-no"
      ],
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25kMU9HaG9TR2RHWm01cVIwTk1VMjg0ZEZsMFlsRRAB",
      published_at: "2025-09-26T10:05:54.067994Z"
    },
    {
      Name: "Dania Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUsnRfF81_JU_3ftl7T4RzPyU2B8EqnfXPo20YVuErjekxSnWoT=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "Very good experience with the team, Haseeb understood the requirements very well and arranged all the decor accordingly.",
      Images: null,
      When: "a year ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUR2dmV1cXFnRRAB",
      published_at: "2024-12-23T08:47:47.283456Z"
    }
  ]
}

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single business data reference with normalization helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const b = computed(() => liveData.value || embeddedData)

const title = computed(() => cleanString(b.value?.title) || 'Riwayat Events Islamabad')
const category = computed(() => cleanString(b.value?.category) || 'Event planner')
const phone = computed(() => cleanString(b.value?.phone) || '+92 316 9192395')
const phoneClean = computed(() => phone.value.replace(/[^\d+]/g, ''))
const address = computed(() => cleanString(b.value?.address) || 'Golf City Ave, opposite Bahria Warehouse, Islamabad, Pakistan')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const postalCode = computed(() => cleanString(b.value?.complete_address?.postal_code) || '44000')
const mapsLink = computed(() => cleanString(b.value?.link) || `https://maps.google.com/?q=${encodeURIComponent(address.value)}`)
const rating = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 15)

// Lat/Lng with fallback guard
const lat = computed(() => safeNumber(b.value?.latitude) || 33.789324)
const lng = computed(() => safeNumber(b.value?.longitude) || safeNumber((b.value as Record<string, unknown>)?.longtitude) || 73.279833)

// Enabled attributes
const enabledAttributes = computed(() => {
  const list: string[] = []
  const aboutGroups = safeArray<Record<string, unknown>>(b.value?.about)
  for (const group of aboutGroups) {
    const options = safeArray<Record<string, unknown>>(group?.options)
    for (const opt of options) {
      if (opt?.enabled === true && typeof opt?.name === 'string') {
        const name = cleanString(opt.name)
        if (name) list.push(name)
      }
    }
  }
  return list
})

// Gallery Images extraction from thumbnail & reviews
const galleryImages = computed(() => {
  const set = new Set<string>()
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb) set.add(thumb)

  const reviews = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  for (const r of reviews) {
    const imgs = safeArray<unknown>(r?.Images)
    for (const img of imgs) {
      const url = cleanString(img)
      if (url && !url.includes('avatar') && !url.includes('profile')) {
        set.add(url)
      }
    }
  }
  return Array.from(set).slice(0, 9)
})

// Deduplicated User Reviews
const reviewsList = computed(() => {
  const reviews = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  const seen = new Set<string>()
  const result = []

  for (const r of reviews) {
    const id = cleanString(r?.review_id) || cleanString(r?.Name) || Math.random().toString()
    if (seen.has(id)) continue
    seen.add(id)

    const desc = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
    if (!desc) continue

    const name = cleanString(r?.Name) || 'Valued Client'
    const profilePic = cleanString(r?.ProfilePicture)
    const ratingVal = safeNumber(r?.Rating) || safeNumber(r?.rating_float) || 5
    const when = cleanString(r?.When)

    result.push({
      id,
      name,
      profilePic,
      rating: ratingVal,
      text: desc,
      when,
      initial: name.charAt(0).toUpperCase()
    })
  }
  return result.slice(0, 6)
})

// Open Hours normalization
const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const formattedHours = computed(() => {
  const hoursMap = (b.value?.open_hours || {}) as Record<string, unknown>
  return daysOrder.map(day => {
    const rawTimes = hoursMap[day]
    let timeStr = 'Closed'
    if (Array.isArray(rawTimes) && rawTimes.length > 0) {
      timeStr = rawTimes.map(t => cleanString(t)).filter(Boolean).join(', ') || 'Closed'
    } else if (typeof rawTimes === 'string') {
      timeStr = cleanString(rawTimes) || 'Closed'
    }
    return { day, timeStr }
  })
})

// SSR Safety & Mounting State
const isMounted = ref(false)
const todayName = ref<string>('')
const currentYear = computed(() => new Date().getFullYear())
const brokenImages = ref<Record<string, boolean>>({})

function handleImageError(url: string) {
  brokenImages.value[url] = true
}

onMounted(() => {
  isMounted.value = true
  try {
    const dayIndex = new Date().getDay()
    // JS getDay(): 0 is Sunday, 1 is Monday...
    const mapDays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = mapDays[dayIndex] || ''
  } catch {
    todayName.value = ''
  }
})

// Mobile Menu State & Keyboard Handler
const isMenuOpen = ref(false)

function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value
}

function closeMenu() {
  isMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMenuOpen.value) {
    closeMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  if (import.meta.client) {
    window.removeEventListener('keydown', handleKeydown)
  }
})

// Contact Form State & Validation
const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateEmail(emailStr: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailStr)
}

function handleSubmit() {
  // Clear errors
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''
  formFeedbackMessage.value = ''

  // Honeypot check
  if (formState.website.trim() !== '') {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message has been processed successfully.'
    return
  }

  const trimmedName = cleanString(formState.name)
  const trimmedEmail = cleanString(formState.email)
  const trimmedPhone = cleanString(formState.phone)
  const trimmedMessage = formState.message.trim()

  let hasError = false

  if (!trimmedName) {
    formErrors.name = 'Please enter your full name.'
    hasError = true
  } else if (trimmedName.length > 100) {
    formErrors.name = 'Name must be 100 characters or less.'
    hasError = true
  }

  if (!trimmedEmail) {
    formErrors.email = 'Please enter your email address.'
    hasError = true
  } else if (!validateEmail(trimmedEmail)) {
    formErrors.email = 'Please enter a valid email address.'
    hasError = true
  } else if (trimmedEmail.length > 254) {
    formErrors.email = 'Email must be 254 characters or less.'
    hasError = true
  }

  if (!trimmedMessage) {
    formErrors.message = 'Please enter your event details or inquiry.'
    hasError = true
  } else if (trimmedMessage.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or less.'
    hasError = true
  }

  if (hasError) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the errors above before sending.'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto URL
  const targetEmail = 'info@riwayatevents.pk'
  const subject = `Event Inquiry from ${trimmedName}`
  const bodyText = `Name: ${trimmedName}\nEmail: ${trimmedEmail}\nPhone: ${trimmedPhone || 'Not provided'}\n\nMessage:\n${trimmedMessage}`

  const mailtoUrl = `mailto:${encodeURIComponent(targetEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  if (import.meta.client) {
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
  formFeedbackMessage.value = `Your email application has been opened. If it did not open automatically, you can email us directly at ${phone.value} or phone us directly.`
}

// SEO & Head Configuration
const pageTitle = `${title.value} | Luxury Wedding & Event Planner in ${city.value}`
const pageDescription = `Riwayat Events Islamabad specializes in bespoke wedding decor, Nikkah stage setups, and complete destination event planning in ${city.value}. High rating (${rating.value}★).`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

// Mandatory Open Graph Images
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: title.value,
    description: pageDescription
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    '@type': 'ProfessionalService',
    name: title.value,
    image: galleryImages.value[0] || '',
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Golf City Ave, opposite Bahria Warehouse',
      addressLocality: city.value,
      postalCode: postalCode.value,
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

// Services offered based on business facts & reviews
const servicesList = [
  {
    icon: 'i-lucide-sparkles',
    title: 'Nikkah & Wedding Stage Decor',
    desc: 'Custom-designed stages, traditional floral arrangements, elegant lighting, and aesthetic backdrop setups crafted for your special day.'
  },
  {
    icon: 'i-lucide-plane-takeoff',
    title: 'Overseas Family Event Management',
    desc: 'Complete end-to-end event planning for overseas Pakistani families planning weddings in Islamabad, offering full peace of mind.'
  },
  {
    icon: 'i-lucide-palette',
    title: 'Theme & Floral Styling',
    desc: 'Personalized color themes, luxury entrance arches, table centerpieces, and ambiance lighting tailored to client vision.'
  },
  {
    icon: 'i-lucide-calendar-check',
    title: 'Complete Venue Setup & Coordination',
    desc: 'Seamless coordination, prompt setup, and professional vendor management ensuring a stress-free event execution.'
  }
]

// FAQ Items
const faqList = [
  {
    q: 'What event planning services does Riwayat Events Islamabad offer?',
    a: 'Riwayat Events Islamabad specializes in complete wedding decor, Nikkah stage setups, floral styling, theme arrangements, venue setup, and destination event planning for both local and overseas clients.'
  },
  {
    q: 'Can overseas families plan events in Islamabad through Riwayat Events?',
    a: 'Yes! We specialize in managing weddings and Nikkahs for families residing abroad. We manage everything from A to Z with continuous communication to ensure peace of mind.'
  },
  {
    q: 'Where is Riwayat Events located in Islamabad?',
    a: 'We are located at Golf City Ave, opposite Bahria Warehouse, Islamabad, 44000, Pakistan.'
  },
  {
    q: 'What are your operational hours?',
    a: 'We are open Monday through Saturday from 11:30 AM to 6:30 PM, and on Sundays from 10:00 AM to 6:30 PM.'
  },
  {
    q: 'Is the venue accessible for guests with disabilities?',
    a: 'Yes, our setup areas feature wheelchair accessible entrance, parking lot, restroom, and seating facilities.'
  },
  {
    q: 'How can I discuss my event requirements or book a consultation?',
    a: 'You can call us directly at +92 316 9192395 or submit an inquiry through our online contact form to schedule an event consultation.'
  }
]
</script>

<template>

  <!-- Root Theme Wrapper with Custom Brand CSS Variables -->
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-[#8b1e3f]/10 selection:text-[#8b1e3f]"
    style="--brand: #8b1e3f; --brand-dark: #67142d; --brand-soft: #fdf2f4; --brand-ink: #8b1e3f;"
  >
    <!-- Skip to main content link for accessibility -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-[#8b1e3f] text-white px-4 py-2 rounded-md shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Business Brand Name / Logo -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f] rounded-lg p-1">
          <div class="size-10 rounded-lg bg-(--brand) text-white flex items-center justify-center font-serif text-xl font-bold shadow-sm transition-transform duration-200 group-hover:scale-105">
            R
          </div>
          <div class="flex flex-col">
            <span class="font-serif text-xl font-bold text-slate-900 tracking-tight group-hover:text-(--brand-ink) transition-colors">
              {{ title }}
            </span>
            <span class="text-xs text-slate-500 font-medium tracking-wide uppercase">
              {{ category }} • {{ city }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f] rounded-md px-1">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f] rounded-md px-1">Services</a>
          <a href="#gallery" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f] rounded-md px-1">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f] rounded-md px-1">Reviews</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f] rounded-md px-1">Location</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f] rounded-md px-1">Contact</a>
        </nav>

        <!-- Desktop Primary Call-To-Action Button -->
        <div class="hidden md:flex items-center gap-3">
          <a
            :href="`tel:${phoneClean}`"
            class="inline-flex items-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-full shadow-sm hover:shadow-md transition-all duration-200 focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-[#8b1e3f]"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now</span>
          </a>
        </div>

        <!-- Mobile Hamburger Menu Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f]"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMenu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <a
          href="#about"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMenu"
        >
          Services
        </a>
        <a
          href="#gallery"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMenu"
        >
          Gallery
        </a>
        <a
          href="#reviews"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMenu"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMenu"
        >
          Hours
        </a>
        <a
          href="#location"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMenu"
        >
          Location
        </a>
        <a
          href="#contact"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMenu"
        >
          Contact Us
        </a>

        <div class="pt-2">
          <a
            :href="`tel:${phoneClean}`"
            class="w-full flex items-center justify-center gap-2 bg-(--brand) text-white font-medium px-4 py-3 rounded-xl shadow-sm text-center"
            @click="closeMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Body -->
    <main id="main-content">

      <!-- Hero Section -->
      <section id="hero" class="scroll-mt-24 relative bg-gradient-to-b from-rose-50/60 via-slate-50 to-white pt-12 pb-20 lg:pt-20 lg:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Left Text Column -->
            <div class="lg:col-span-7 space-y-6 text-left">
              
              <!-- Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) border border-rose-200 text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-4 shrink-0" />
                <span>Premier Wedding & Nikkah Destination Planner</span>
              </div>

              <!-- Main Heading -->
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.15]">
                Crafting Timeless & Elegant Celebrations in {{ city }}
              </h1>

              <!-- Hero Supporting Copy -->
              <p class="text-lg sm:text-xl text-slate-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Specializing in bespoke wedding stage decor, intimate Nikkah setups, and complete event management. Trusted by local and overseas families to deliver stress-free, picture-perfect moments.
              </p>

              <!-- Rating Badge & Social Proof -->
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <div class="flex items-center gap-1 bg-white px-3.5 py-2 rounded-xl border border-slate-200/80 shadow-xs">
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="font-bold text-slate-900 ml-1.5 text-sm">{{ rating }}</span>
                  <span class="text-slate-500 text-xs">({{ reviewCount }} verified reviews)</span>
                </div>
                <div class="flex items-center gap-2 text-xs text-slate-600 bg-emerald-50 text-emerald-800 px-3 py-2 rounded-xl border border-emerald-200 font-medium">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600 shrink-0" />
                  <span>100% 5-Star Rated Decor & Service</span>
                </div>
              </div>

              <!-- Action Buttons -->
              <div class="flex flex-wrap sm:flex-nowrap items-center gap-4 pt-4">
                <a
                  href="#contact"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-7 py-3.5 rounded-xl shadow-md hover:shadow-lg transition-all duration-200 text-base"
                >
                  <UIcon name="i-lucide-calendar" class="size-5" />
                  <span>Plan Your Event</span>
                </a>
                <a
                  :href="`tel:${phoneClean}`"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white hover:bg-slate-50 text-slate-800 font-medium px-6 py-3.5 rounded-xl border border-slate-300 shadow-xs transition-colors text-base"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                  <span>Call {{ phone }}</span>
                </a>
              </div>

            </div>

            <!-- Hero Right Image Column -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                
                <!-- Decorative Card Background Accent -->
                <div class="absolute -inset-2 rounded-3xl bg-gradient-to-tr from-[#8b1e3f]/20 to-amber-200/30 blur-xl opacity-70"></div>
                
                <!-- Main Featured Hero Image -->
                <div class="relative bg-white p-3 rounded-3xl shadow-xl border border-slate-200/80 overflow-hidden">
                  <div class="relative aspect-4/3 rounded-2xl overflow-hidden bg-slate-100">
                    <img
                      v-if="galleryImages[0] && !brokenImages[galleryImages[0]]"
                      :src="galleryImages[0]"
                      alt="Riwayat Events Islamabad luxury decor setup"
                      class="w-full h-full object-cover transition-transform duration-500 hover:scale-105"
                      loading="eager"
                      fetchpriority="high"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="handleImageError(galleryImages[0])"
                    />
                    <div v-else class="w-full h-full flex flex-col items-center justify-center bg-rose-50 text-(--brand-ink) p-6 text-center">
                      <UIcon name="i-lucide-flower-2" class="size-16 mb-2 opacity-80" />
                      <span class="font-serif text-xl font-bold">Riwayat Events</span>
                      <span class="text-xs text-slate-600 mt-1"> Islamabad</span>
                    </div>
                  </div>

                  <!-- Overlay Feature Tag -->
                  <div class="absolute bottom-6 left-6 right-6 bg-white/95 backdrop-blur-md p-4 rounded-xl border border-slate-200/80 shadow-md flex items-center justify-between">
                    <div>
                      <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Venue Location</p>
                      <p class="text-sm font-bold text-slate-900 truncate">Golf City Ave, {{ city }}</p>
                    </div>
                    <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) hover:bg-rose-100 transition-colors">
                      <UIcon name="i-lucide-navigation" class="size-5" />
                      <span class="sr-only">Get directions to Riwayat Events</span>
                    </a>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section id="highlights" class="scroll-mt-24 border-y border-slate-200/80 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <p class="font-serif text-3xl font-bold text-(--brand-ink)">{{ rating }} / 5</p>
              <p class="text-xs text-slate-600 font-medium mt-1">Client Satisfaction Rating</p>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <p class="font-serif text-3xl font-bold text-slate-900">100%</p>
              <p class="text-xs text-slate-600 font-medium mt-1">On-Time Event Setup</p>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <p class="font-serif text-3xl font-bold text-(--brand-ink)">Abroad A-Z</p>
              <p class="text-xs text-slate-600 font-medium mt-1">Overseas Planning Support</p>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <p class="font-serif text-3xl font-bold text-slate-900">Accessible</p>
              <p class="text-xs text-slate-600 font-medium mt-1">Wheelchair Ramp & Parking</p>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Text -->
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span>About Riwayat Events</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight leading-tight">
                Bringing Tradition & Elegance to Every Celebration
              </h2>
              <p class="text-slate-600 leading-relaxed">
                At Riwayat Events Islamabad, we believe every wedding and Nikkah should reflect your unique story. Located along Golf City Avenue, our dedicated team brings together creative vision, meticulous planning, and timely execution to transform any space into a unforgettable venue.
              </p>
              <p class="text-slate-600 leading-relaxed">
                We specialize in working closely with both local clients and overseas families who require trustworthy, hassle-free event management from a distance. From floral arrangements to complete stage setups, we ensure every detail is handled with elegance and care.
              </p>

              <!-- Enabled Attributes Badges -->
              <div v-if="enabledAttributes.length > 0" class="pt-2">
                <h3 class="text-xs font-semibold text-slate-500 uppercase tracking-wider mb-3">Venue & Planning Amenities</h3>
                <div class="flex flex-wrap gap-2">
                  <span
                    v-for="(attr, idx) in enabledAttributes"
                    :key="idx"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-slate-200 text-xs font-medium text-slate-700 shadow-xs"
                  >
                    <UIcon name="i-lucide-check" class="size-3.5 text-emerald-600 shrink-0" />
                    <span>{{ attr }}</span>
                  </span>
                </div>
              </div>

              <div class="pt-4">
                <a href="#contact" class="inline-flex items-center gap-2 text-(--brand-ink) font-semibold hover:underline">
                  <span>Speak with our event coordinator</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Right Image Grid -->
            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="aspect-4/5 rounded-2xl overflow-hidden bg-slate-200 shadow-sm">
                  <img
                    v-if="galleryImages[1] && !brokenImages[galleryImages[1]]"
                    :src="galleryImages[1]"
                    alt="Riwayat Events decor setup"
                    class="w-full h-full object-cover"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="handleImageError(galleryImages[1])"
                  />
                  <div v-else class="w-full h-full bg-rose-100 flex items-center justify-center p-4 text-center">
                    <span class="font-serif text-sm text-(--brand-ink)">Nikkah Stage Styling</span>
                  </div>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="aspect-4/5 rounded-2xl overflow-hidden bg-slate-200 shadow-sm">
                  <img
                    v-if="galleryImages[2] && !brokenImages[galleryImages[2]]"
                    :src="galleryImages[2]"
                    alt="Riwayat Events floral decor"
                    class="w-full h-full object-cover"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="handleImageError(galleryImages[2])"
                  />
                  <div v-else class="w-full h-full bg-amber-100 flex items-center justify-center p-4 text-center">
                    <span class="font-serif text-sm text-slate-800">Floral Arrangements</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Our Event Planning Offerings
            </h2>
            <p class="text-slate-600 text-lg">
              Comprehensive styling and coordination tailored for weddings, Nikkah ceremonies, and celebratory gatherings in Islamabad.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="(service, idx) in servicesList"
              :key="idx"
              class="bg-slate-50 border border-slate-200/80 rounded-2xl p-6 hover:shadow-lg transition-all duration-300 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900">
                  {{ service.title }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ service.desc }}
                </p>
              </div>

              <div class="pt-6">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-xs font-bold text-(--brand-ink) hover:underline uppercase tracking-wider">
                  <span>Enquire Now</span>
                  <UIcon name="i-lucide-chevron-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Gallery Section (Actual Customer Photos) -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="scroll-mt-24 py-20 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6">
            <div>
              <span class="text-rose-400 text-xs font-semibold uppercase tracking-wider">Our Recent Work</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-1">
                Real Event & Decor Gallery
              </h2>
            </div>
            <p class="text-slate-400 text-sm max-w-md">
              Photographs captured directly from actual weddings and Nikkah setups coordinated by Riwayat Events.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(imgUrl, idx) in galleryImages"
              :key="idx"
              class="group relative aspect-4/3 rounded-2xl overflow-hidden bg-slate-800 border border-slate-800 shadow-md"
            >
              <img
                v-if="!brokenImages[imgUrl]"
                :src="imgUrl"
                :alt="`Riwayat Events Islamabad decor photo ${idx + 1}`"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="handleImageError(imgUrl)"
              />
              <div v-else class="w-full h-full flex items-center justify-center bg-slate-800 text-slate-400 text-xs p-4">
                <span>Riwayat Setup Photo {{ idx + 1 }}</span>
              </div>
              <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 p-4 flex items-end">
                <span class="text-xs font-medium text-white/90">Customer Verified Event Setup</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Why Choose Us -->
      <section id="why-us" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Why Families Trust Riwayat
            </h2>
            <p class="text-slate-600 mt-3">
              Feedback directly from verified clients highlighting our commitment to quality.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-rose-50 text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <h3 class="font-serif text-lg font-bold text-slate-900">Punctual & Reliable Setup</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                "Everything was set up on time, and the venue looked elegant." Reviewers consistently emphasize our punctuality and attention to timing.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-rose-50 text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-globe" class="size-5" />
              </div>
              <h3 class="font-serif text-lg font-bold text-slate-900">Seamless Overseas Coordination</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Planning from abroad? Overseas families trust us 1000% to manage everything from A to Z with stress-free regular communication.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-rose-50 text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-5" />
              </div>
              <h3 class="font-serif text-lg font-bold text-slate-900">Attentive Requirements Understanding</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Our team takes the time to thoroughly understand your specific theme and budget requirements, executing decor accordingly.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page Call To Action Band -->
      <section class="bg-(--brand) text-white py-16">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight">
            Ready to Design Your Dream Nikkah or Wedding?
          </h2>
          <p class="text-rose-100 text-lg max-w-2xl mx-auto">
            Get in touch with Riwayat Events Islamabad today. Let us take care of your decor and event logistics seamlessly.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a
              href="#contact"
              class="bg-white text-(--brand-ink) font-semibold px-8 py-3.5 rounded-xl shadow-md hover:bg-rose-50 transition-colors"
            >
              Send an Inquiry
            </a>
            <a
              :href="`tel:${phoneClean}`"
              class="border border-white/40 hover:bg-white/10 text-white font-medium px-6 py-3.5 rounded-xl transition-colors inline-flex items-center gap-2"
            >
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>Call {{ phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section v-if="reviewsList.length > 0" id="reviews" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-16">
          
          <div class="grid lg:grid-cols-12 gap-8 items-center border-b border-slate-200 pb-12">
            <div class="lg:col-span-5 space-y-4">
              <span class="text-xs font-bold text-(--brand-ink) uppercase tracking-wider">Client Feedback</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
                Selected Client Reviews
              </h2>
              <p class="text-slate-600">
                Read authentic feedback from families who celebrated their special occasions with Riwayat Events.
              </p>
            </div>

            <div class="lg:col-span-7 bg-slate-50 p-6 rounded-2xl border border-slate-200/80 flex flex-col sm:flex-row items-center justify-around gap-6 text-center">
              <div>
                <div class="font-serif text-5xl font-extrabold text-slate-900">{{ rating }}</div>
                <div class="flex text-amber-400 justify-center my-1">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <p class="text-xs text-slate-500 font-medium">Average Rating ({{ reviewCount }} reviews)</p>
              </div>
              <div class="h-12 w-px bg-slate-200 hidden sm:block"></div>
              <div class="space-y-1 text-left text-xs text-slate-600">
                <div class="flex items-center gap-2">
                  <span class="w-12 font-medium">5 Stars</span>
                  <div class="w-32 h-2 bg-slate-200 rounded-full overflow-hidden">
                    <div class="bg-amber-400 h-full w-[93%]"></div>
                  </div>
                  <span class="font-bold">14</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-12 font-medium">4 Stars</span>
                  <div class="w-32 h-2 bg-slate-200 rounded-full overflow-hidden">
                    <div class="bg-amber-400 h-full w-[7%]"></div>
                  </div>
                  <span class="font-bold">1</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="rev in reviewsList"
              :key="rev.id"
              class="bg-slate-50 rounded-2xl p-6 border border-slate-200/80 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.profilePic && !brokenImages[rev.profilePic]"
                      :src="rev.profilePic"
                      :alt="rev.name"
                      class="size-10 rounded-full object-cover border border-slate-200"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="handleImageError(rev.profilePic)"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                      {{ rev.initial }}
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-slate-900">{{ rev.name }}</h3>
                      <p v-if="rev.when" class="text-xs text-slate-600">{{ rev.when }}</p>
                    </div>
                  </div>
                </div>

                <div class="flex text-amber-400">
                  <UIcon v-for="s in rev.rating" :key="s" name="i-lucide-star" class="size-4 fill-current" />
                </div>

                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="pt-2 text-xs text-slate-600 border-t border-slate-200/60 flex items-center justify-between">
                <span>Verified Google Review</span>
                <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600" />
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-3xl p-8 sm:p-12 border border-slate-200/80 shadow-sm space-y-8">
            
            <div class="text-center space-y-2">
              <div class="size-12 rounded-2xl bg-rose-50 text-(--brand-ink) flex items-center justify-center mx-auto mb-3">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h2 class="font-serif text-3xl font-bold text-slate-900">Business Opening Hours</h2>
              <p class="text-slate-600 text-sm">Visit our office or get in touch during operational hours.</p>
            </div>

            <div class="divide-y divide-slate-100 max-w-lg mx-auto">
              <div
                v-for="item in formattedHours"
                :key="item.day"
                class="py-3.5 flex items-center justify-between text-sm px-4 rounded-lg transition-colors"
                :class="{ 'bg-rose-50/80 font-bold text-(--brand-ink)': isMounted && todayName === item.day }"
              >
                <div class="flex items-center gap-2">
                  <span>{{ item.day }}</span>
                  <span
                    v-if="isMounted && todayName === item.day"
                    class="text-[10px] uppercase font-bold bg-(--brand) text-white px-2 py-0.5 rounded-md"
                  >
                    Today
                  </span>
                </div>
                <span :class="item.timeStr === 'Closed' ? 'text-rose-600 font-medium' : 'text-slate-700'">
                  {{ item.timeStr }}
                </span>
              </div>
            </div>

            <p class="text-center text-xs text-slate-600">
              Timezone: {{ b?.timezone || 'Asia/Karachi' }}
            </p>

          </div>
        </div>
      </section>

      <!-- Location Section with Embedded Map -->
      <section id="location" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-2xl mx-auto space-y-3">
            <span class="text-xs font-bold text-(--brand-ink) uppercase tracking-wider">Find Us</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Office & Location Details
            </h2>
            <p class="text-slate-600">
              Situated conveniently along Golf City Avenue in Islamabad.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address & Directions info -->
            <div class="lg:col-span-5 bg-slate-50 p-8 rounded-3xl border border-slate-200/80 space-y-6">
              
              <div class="space-y-4">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Full Address</h3>
                    <p class="text-slate-600 text-sm mt-1 leading-relaxed">
                      {{ address }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Phone Contact</h3>
                    <p class="text-slate-600 text-sm mt-1">
                      <a :href="`tel:${phoneClean}`" class="hover:text-(--brand-ink) font-medium">
                        {{ phone }}
                      </a>
                    </p>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-200">
                <a
                  :href="mapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>

            </div>

            <!-- Embedded Google Map iframe -->
            <div class="lg:col-span-7 bg-slate-100 rounded-3xl overflow-hidden border border-slate-200/80 shadow-xs h-[400px] relative">
              <iframe
                title="Riwayat Events Islamabad Location Map"
                width="100%"
                height="100%"
                style="border: 0;"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${lat},${lng}&hl=en&z=15&output=embed`"
              ></iframe>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center space-y-3">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600">
              Answers to common queries about our event decor and planning services.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-white rounded-2xl border border-slate-200/80 shadow-xs overflow-hidden [&[open]]:border-rose-200"
            >
              <summary class="flex items-center justify-between p-6 cursor-pointer font-serif font-bold text-slate-900 text-lg hover:text-(--brand-ink) transition-colors select-none">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform duration-200 shrink-0 ml-4" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-4">
                {{ item.a }}
              </div>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Contact Left Info -->
            <div class="lg:col-span-5 space-y-8">
              <div>
                <span class="text-xs font-bold text-(--brand-ink) uppercase tracking-wider">Get In Touch</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2">
                  Start Planning Your Celebration
                </h2>
                <p class="text-slate-600 text-base mt-4 leading-relaxed">
                  Have an upcoming wedding, Nikkah, or special occasion? Contact us to discuss your preferred dates, decor theme, and venue setup.
                </p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-slate-500 uppercase">Direct Call / WhatsApp</p>
                    <a :href="`tel:${phoneClean}`" class="text-lg font-bold text-slate-900 hover:text-(--brand-ink)">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-slate-500 uppercase">Office Location</p>
                    <p class="text-slate-800 text-sm font-medium mt-0.5">
                      {{ address }}
                    </p>
                  </div>
                </div>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200 text-xs text-slate-500 space-y-2">
                <p class="font-bold text-slate-700">Planning from Abroad?</p>
                <p>We work seamlessly with international clients via WhatsApp audio & video consultations for A-Z coordination.</p>
              </div>
            </div>

            <!-- Contact Right Form -->
            <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200/80 shadow-xs">
              
              <h3 class="font-serif text-2xl font-bold text-slate-900 mb-2">Send an Event Inquiry</h3>
              <p class="text-slate-600 text-sm mb-6">
                Fill out the form below. This form prepares your email application with your message ready to send.
              </p>

              <form @submit.prevent="handleSubmit" class="space-y-5" novalidate>
                
                <!-- Honeypot Field for Spam Protection -->
                <div class="hidden" aria-hidden="true">
                  <label for="form-website">Website</label>
                  <input
                    id="form-website"
                    type="text"
                    name="website"
                    v-model="formState.website"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <!-- Name Field -->
                <div>
                  <label for="contact-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                    Your Name <span class="text-rose-500">*</span>
                  </label>
                  <input
                    id="contact-name"
                    type="text"
                    required
                    maxlength="100"
                    autocomplete="name"
                    v-model="formState.name"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f] focus:border-transparent transition-all"
                    :class="formErrors.name ? 'border-rose-500' : 'border-slate-300'"
                    placeholder="e.g. Fatima Ali"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 mt-1 font-medium">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email & Phone Grid -->
                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="contact-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="contact-email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      v-model="formState.email"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f] focus:border-transparent transition-all"
                      :class="formErrors.email ? 'border-rose-500' : 'border-slate-300'"
                      placeholder="name@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="contact-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      v-model="formState.phone"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f] focus:border-transparent transition-all"
                      placeholder="+92 300 1234567"
                    />
                  </div>
                </div>

                <!-- Message Field -->
                <div>
                  <label for="contact-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                    Event Details & Requirements <span class="text-rose-500">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    required
                    rows="4"
                    maxlength="2000"
                    v-model="formState.message"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-[#8b1e3f] focus:border-transparent transition-all resize-none"
                    :class="formErrors.message ? 'border-rose-500' : 'border-slate-300'"
                    placeholder="Mention event dates, type of event (Nikkah, Wedding), decor theme, and guest count..."
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 mt-1 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Submit Button -->
                <button
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-3.5 px-6 rounded-xl shadow-md transition-all duration-200 disabled:opacity-50 flex items-center justify-center gap-2"
                >
                  <UIcon name="i-lucide-mail" class="size-5" />
                  <span>Prepare Email Inquiry</span>
                </button>

                <p class="text-xs text-slate-500 text-center">
                  This form opens your default email client with your formatted inquiry.
                </p>

                <!-- Form Feedback Message -->
                <div
                  v-if="formFeedbackMessage"
                  aria-live="polite"
                  class="p-4 rounded-xl text-sm font-medium mt-4"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'"
                >
                  {{ formFeedbackMessage }}
                </div>

              </form>

            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 border-t border-slate-800 pt-16 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-(--brand) text-white flex items-center justify-center font-serif text-lg font-bold">
                R
              </div>
              <span class="font-serif text-xl font-bold text-white">
                {{ title }}
              </span>
            </div>
            <p class="text-sm text-slate-400 max-w-sm leading-relaxed">
              Premier event planner and decor specialist in Islamabad. Crafting memorable Nikkah ceremonies and wedding celebrations with elegance and care.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-bold text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-bold text-white uppercase tracking-wider">Contact Info</h4>
            <p class="text-sm">
              {{ address }}
            </p>
            <p class="text-sm">
              Phone: <a :href="`tel:${phoneClean}`" class="text-white hover:underline">{{ phone }}</a>
            </p>
          </div>

        </div>

        <div class="border-t border-slate-800 pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ currentYear }} {{ title }}. All rights reserved.</p>
          <p>Golf City Ave, Islamabad, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- Mobile Fixed Bottom Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a
        :href="`tel:${phoneClean}`"
        class="flex-1 inline-flex items-center justify-center gap-2 bg-(--brand) text-white font-bold py-3 px-4 rounded-xl text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a
        :href="mapsLink"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 bg-slate-100 text-slate-800 font-bold py-3 px-4 rounded-xl text-sm border border-slate-300"
      >
        <UIcon name="i-lucide-navigation" class="size-4 text-(--brand-ink)" />
        <span>Directions</span>
      </a>
    </div>

  </div>

</template>
