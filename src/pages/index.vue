<template>
  <div class="index">
    <Section2 />
    <Section3 />
    <Section4 />
    <Section5 />
    <Section6 />
  </div>
</template>

<script>
import Section2 from '@/components/Section2.vue'
import Section3 from '@/components/Section3.vue'
import Section4 from '@/components/Section4.vue'
import Section5 from '@/components/Section5.vue'
import Section6 from '@/components/Section6.vue'
import { gsap } from 'gsap'
import { ScrollTrigger, ScrollToPlugin } from 'gsap/all'

gsap.registerPlugin(ScrollTrigger, ScrollToPlugin)

export default {
  name: 'Index',
  components: { Section2, Section3, Section4, Section5, Section6 },
  data() {
    return {
      scrollTriggers: [],
      sections: [],
      currentIndex: 0,
      isSnapping: false,
      wheelHandler: null,
      resizeHandler: null,
    }
  },
  mounted() {
    this.$nextTick(() => {
      this.sections = Array.from(document.querySelectorAll('.section-2, .section-3, .section-4'))
      this.initWheelSnap()
      this.initAnimations()
      this.bindSmoothScroll()
      this.runLandingZoom()
    })
  },
  beforeDestroy() {
    this.scrollTriggers.forEach(trigger => trigger && trigger.kill && trigger.kill())
    ScrollTrigger.getAll().forEach(trigger => trigger.kill())
    if (this.wheelHandler) window.removeEventListener('wheel', this.wheelHandler)
    if (this.resizeHandler) window.removeEventListener('resize', this.resizeHandler)
  },
  methods: {
    getImageEl(sectionEl) {
      if (!sectionEl) return null
      return sectionEl.querySelector('.popup-image') || sectionEl.querySelector('.background-image')
    },
    scrollToSection(idx) {
      if (!this.sections.length) return
      const total = this.sections.length
      const normalized = ((idx % total) + total) % total
      if (normalized === this.currentIndex || this.isSnapping) return
      const target = this.sections[normalized]
      if (!target) return

      this.isSnapping = true
      const current = this.sections[this.currentIndex]
      const curImg = this.getImageEl(current)
      const nextImg = this.getImageEl(target)

      gsap.killTweensOf([curImg, nextImg])
      const tl = gsap.timeline({
        defaults: { ease: 'power2.inOut' },
        onComplete: () => {
          this.currentIndex = normalized
          setTimeout(() => { this.isSnapping = false }, 150)
        }
      })

      if (curImg) tl.to(curImg, { scale: 1.05, duration: 0.25 })
      tl.to(window, { scrollTo: { y: target, offsetY: 0, autoKill: false }, duration: 1 }, curImg ? '>-0.05' : '>')
      if (nextImg) tl.fromTo(nextImg, { scale: 0.95 }, { scale: 1.02, duration: 1 }, '<')
      if (nextImg) tl.to(nextImg, { scale: 1, duration: 0.2 }, '>')
    },
    initWheelSnap() {
      this.wheelHandler = (e) => {
        const pinned = document.querySelector('.section-5')
        if (pinned) {
          const rect = pinned.getBoundingClientRect()
          const viewportTop = 0
          const viewportBottom = window.innerHeight
          const inView = rect.top < viewportBottom && rect.bottom > viewportTop
          if (inView) {
            return
          }
        }
        e.preventDefault()
        if (this.isSnapping) return
        const delta = e.deltaY
        if (Math.abs(delta) < 5) return
        const nextIdx = delta > 0 ? this.currentIndex + 1 : this.currentIndex - 1
        this.scrollToSection(nextIdx)
      }

      this.resizeHandler = () => {
        this.sections = Array.from(document.querySelectorAll('.section-2, .section-3, .section-4'))
      }

      window.addEventListener('wheel', this.wheelHandler, { passive: false })
      window.addEventListener('resize', this.resizeHandler)
    },
    initAnimations() {
      const animatedSections = document.querySelectorAll('.section-2, .section-3, .section-4')
      animatedSections.forEach((section) => {
        const text = section.querySelector('.text-content')
        const imgEl = this.getImageEl(section)
        const tl = gsap.timeline({
          scrollTrigger: {
            trigger: section,
            start: 'top center',
            end: 'bottom center',
            scrub: 0.8,
            markers: false,
          }
        })
        if (text) tl.fromTo(text, { opacity: 0, y: 80 }, { opacity: 1, y: 0, duration: 0.8, ease: 'power2.out' })
        if (imgEl) tl.fromTo(imgEl, { scale: 0.98 }, { scale: 1.02, duration: 0.6, ease: 'power2.out' }, '<0.2')
        this.scrollTriggers.push(tl.scrollTrigger)
      })
    },
    bindSmoothScroll() {
      document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', (e) => {
          e.preventDefault()
          const targetId = anchor.getAttribute('href')
          const target = document.querySelector(targetId)
          if (target) {
            gsap.to(window, { duration: 1, ease: 'power2.inOut', scrollTo: { y: target, offsetY: 0, autoKill: false } })
          }
        })
      })
    },
    runLandingZoom() {
      const first = this.sections[0]
      const imgEl = this.getImageEl(first)
      if (imgEl) {
        gsap.fromTo(imgEl, { scale: 0.95 }, { scale: 1, duration: 0.8, ease: 'power2.out' })
      }
    }
  }
}
</script>
