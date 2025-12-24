<template>
  <section class="section section-6" id="section6">
    <div class="end-wrapper">
      <h2 class="end-title" ref="titleEl">Thank you</h2>
    </div>
  </section>
</template>

<script>
import { gsap } from 'gsap'

export default {
  name: 'Section6',
  mounted() {
    const el = this.$refs.titleEl
    if (el) {
      gsap.fromTo(el, { y: 30, opacity: 0 }, { y: 0, opacity: 1, duration: 0.8, ease: 'power2.out' })
    }
  }
}
</script>

<style lang="sass" scoped>
@import '@/assets/styles/section6.sass'
</style>
