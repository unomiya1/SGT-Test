<template>
  <header class="header" :class="{ hidden: !isVisible }">
    <nav class="nav">
      <ul class="nav-list">
        <li class="nav-item">
          <a href="#plan" class="nav-link" :class="{ active: activeId === 'plan' }" @click.prevent="onClick('plan')">plan</a>
        </li>
        <li class="nav-item">
          <a href="#design" class="nav-link" :class="{ active: activeId === 'design' }" @click.prevent="onClick('design')">design</a>
        </li>
        <li class="nav-item">
          <a href="#build" class="nav-link" :class="{ active: activeId === 'build' }" @click.prevent="onClick('build')">build</a>
        </li>
      </ul>
    </nav>
  </header>
</template>

<script>
import { gsap } from 'gsap'
import { ScrollTrigger, ScrollToPlugin } from 'gsap/all'

export default {
  name: 'Header',
  data() {
    return {
      activeId: 'plan',
      isVisible: true,
      visibilityTrigger: null,
      sections: [
        { id: 'plan', selector: '.section-2' },
        { id: 'design', selector: '.section-3' },
        { id: 'build', selector: '.section-4' },
      ],
    }
  },
  mounted() {
    gsap.registerPlugin(ScrollTrigger, ScrollToPlugin)
    this.visibilityTrigger = ScrollTrigger.create({
      trigger: document.body,
      start: 'top top',
      end: 'bottom bottom',
      onUpdate: () => this.updateActiveFromScroll(),
    })
    const ensure = () => {
      const ready = this.sections.some(s => document.querySelector(s.selector))
      if (ready) {
        this.updateActiveFromScroll()
      } else {
        setTimeout(ensure, 50)
      }
    }
    ensure()
  },
  beforeDestroy() {
    if (this.visibilityTrigger) this.visibilityTrigger.kill()
  },
  methods: {
    updateActiveFromScroll() {
      const els = this.sections.map(s => document.querySelector(s.selector)).filter(Boolean)
      if (els.length === 0) {
        this.isVisible = true
        return
      }
      const inView = els.some(el => {
        const rect = el.getBoundingClientRect()
        return rect.top < window.innerHeight && rect.bottom > 0
      })
      this.isVisible = inView

      let current = null
      for (const el of els) {
        const rect = el.getBoundingClientRect()
        if (rect.top < window.innerHeight / 2 && rect.bottom > window.innerHeight / 2) {
          current = el.id || (el.classList.contains('section-2') ? 'plan' : el.classList.contains('section-3') ? 'design' : 'build')
          break
        }
      }
      if (current) this.activeId = current
    },
    onClick(id) {
      this.activeId = id
      const target = document.getElementById(id) || document.querySelector(this.sections.find(s => s.id === id)?.selector)
      if (!target) return
      gsap.to(window, { duration: 1, ease: 'power2.inOut', scrollTo: { y: target, offsetY: 0, autoKill: false } })
    }
  }
}
</script>

<style lang="sass" scoped>
@import '@/assets/styles/header.sass'
</style>
