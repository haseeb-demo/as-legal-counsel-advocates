<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

useSeoMeta({
  title: `${b.value?.title || 'Legal Services'} | Family Law Attorney in Lahore`,
  description: 'Professional legal counsel and advocacy for family law matters in Lahore. Experienced legal services with online appointments available.',
  ogTitle: `${b.value?.title || 'Legal Services'} | Family Law Attorney in Lahore`,
  ogDescription: 'Professional legal counsel and advocacy for family law matters in Lahore. Experienced legal services with online appointments available.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Legal Services'} | Family Law Attorney in Lahore`,
  twitterDescription: 'Professional legal counsel and advocacy for family law matters in Lahore. Experienced legal services with online appointments available.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

const sections = [
  { id: 'about', label: 'About Us' },
  { id: 'services', label: 'Services' },
  { id: 'location', label: 'Location' },
  { id: 'contact', label: 'Contact' }
]

const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const feedback = ref('')

function submitForm() {
  if (form.value.website) return
  if (!form.value.name || !form.value.email || !form.value.message) {
    status.value = 'error'
    feedback.value = 'Please fill in all required fields.'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@aslegalcounsel.com'}?subject=${subject}&body=${body}`

  window.location.href = mailto
  status.value = 'success'
  feedback.value = 'Your email app should have opened. If it did not, please contact us directly.'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-slate-200 bg-white/95 backdrop-blur">
      <div class="mx-auto flex max-w-7xl items-center justify-between p-4 md:px-8">
        <a href="#hero" class="text-xl font-bold text-(--brand)">{{ b?.title || 'Legal Counsel' }}</a>
        <nav class="hidden md:flex gap-6">
          <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="text-sm font-medium hover:text-(--brand)">{{ s.label }}</a>
        </nav>
        <UButton href="#contact" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Contact Us</UButton>
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>
      <nav v-if="isMobileMenuOpen" class="flex flex-col p-4 border-t md:hidden bg-white">
        <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="py-3 font-medium" @click="isMobileMenuOpen = false">{{ s.label }}</a>
      </nav>
    </header>

    <main>
      <!-- Hero -->
      <section id="hero" class="mx-auto max-w-7xl px-4 py-16 md:py-24 md:px-8">
        <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight mb-6">Expert Legal Counsel & Advocacy</h1>
        <p class="text-lg md:text-xl text-slate-600 mb-8 max-w-2xl">Dedicated legal services for family law matters in Lahore. Professional, transparent, and results-driven advocacy tailored to your needs.</p>
        <div class="flex gap-4">
          <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Get Consultation</UButton>
          <UButton href="tel:+923238306521" variant="outline" class="text-(--brand) border-(--brand)">{{ b?.phone || 'Call Now' }}</UButton>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="bg-(--brand-soft) py-16 md:py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-8 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Advocating for Your Family's Future</h2>
            <p class="mb-4">At AS.Legal Counsel & Advocates, we understand that legal matters involving family are sensitive and often complex. Our firm provides compassionate, highly skilled representation to guide you through your legal journey.</p>
            <p>Whether navigating disputes or seeking counsel for legal protections, our team is committed to providing clear advice and vigorous representation based on professional standards and local expertise.</p>
          </div>
          <div class="grid grid-cols-2 gap-4">
            <img v-for="(img, idx) in b?.images?.slice(0, 2)" :key="idx" :src="img.image" :alt="img.title || 'Office environment'" class="rounded-xl w-full h-64 object-cover" referrerpolicy="no-referrer">
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="mx-auto max-w-7xl px-4 py-16 md:py-24 md:px-8">
        <h2 class="text-3xl font-bold mb-12">Our Core Services</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div class="p-6 border rounded-2xl bg-white shadow-sm">
            <UIcon name="i-lucide-users" class="size-8 text-(--brand) mb-4" />
            <h3 class="font-bold mb-2">Family Law Counsel</h3>
            <p class="text-sm text-slate-600">Expert guidance and advocacy for family legal disputes, custody, and matrimonial rights.</p>
          </div>
          <div class="p-6 border rounded-2xl bg-white shadow-sm">
            <UIcon name="i-lucide-globe" class="size-8 text-(--brand) mb-4" />
            <h3 class="font-bold mb-2">Online Appointments</h3>
            <p class="text-sm text-slate-600">Convenient remote legal consultations available to provide expert advice wherever you are.</p>
          </div>
          <div class="p-6 border rounded-2xl bg-white shadow-sm">
            <UIcon name="i-lucide-scale" class="size-8 text-(--brand) mb-4" />
            <h3 class="font-bold mb-2">Onsite Legal Services</h3>
            <p class="text-sm text-slate-600">Professional courtroom and office representation tailored to your specific case requirements.</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-16 md:py-24 bg-white border-t">
        <div class="mx-auto max-w-7xl px-4 md:px-8 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Reach Out to Us</h2>
            <p class="text-slate-600 mb-8">Discuss your case with experienced advocates. Complete this form to prepare an inquiry that opens in your email application.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                <p>{{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand)" />
                <p>{{ b?.phone }}</p>
              </div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="space-y-4 border p-6 rounded-2xl bg-(--brand-soft)">
            <input type="text" name="website" class="hidden" tabindex="-1" v-model="form.website" aria-hidden="true" autocomplete="off">
            <div>
              <label class="block text-sm font-medium mb-1">Full Name</label>
              <input v-model="form.name" required class="w-full p-2 border rounded-md" aria-required="true">
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email Address</label>
              <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" aria-required="true">
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required class="w-full p-2 border rounded-md h-32" aria-required="true"></textarea>
            </div>
            <UButton type="submit" size="lg" class="w-full bg-(--brand)">Send Enquiry</UButton>
            <p v-if="feedback" class="text-sm" aria-live="polite">{{ feedback }}</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-slate-900 text-white py-12">
      <div class="mx-auto max-w-7xl px-4 md:px-8 text-center text-sm">
        <p class="font-bold mb-2">{{ b?.title || 'Legal Counsel' }}</p>
        <p class="text-slate-400">Professional legal counsel and advocacy based in Lahore, Pakistan.</p>
        <p class="mt-8 text-slate-500">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 md:hidden pb-[env(safe-area-inset-bottom)]">
      <UButton href="tel:+923238306521" class="flex-1 bg-(--brand)">Call Now</UButton>
      <UButton href="#contact" class="flex-1 border-(--brand) text-(--brand)" variant="outline">Enquiry</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
