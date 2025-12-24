<template>
  <section class="section section-5" id="section5">
    <div class="hero">
      <img class="hero-image image-plan" :src="imgPlan" alt="plan" />
      <img class="hero-image image-design" :src="imgDesign" alt="design" />
      <img class="hero-image image-build" :src="imgBuild" alt="build" />

      <div class="overlay">
        <div class="counter" ref="counterEl">1–3</div>
        <div class="label" ref="labelEl">plan</div>
        <button class="cta">Learn More</button>
      </div>
    </div>
  </section>
</template>

<script>
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/all'

gsap.registerPlugin(ScrollTrigger)

export default {
  name: 'Section5',
  data() {
    return {
      imgPlan: require('@/assets/image/imgi_4_638e4092e9575c0f9629ae01_walls.jpg'),
      imgDesign: require('@/assets/image/imgi_2_638e3f15b3ed3463ebe6038b_pexels-wendy-wei-14397945.jpg'),
      imgBuild: require('@/assets/image/imgi_25_638e45c467fd8f44a5687f97_pexels-cottonbro-studio-5474032-p-3200.jpg'),
      tl: null
    }
  },
  mounted() {
    const plan = this.$el.querySelector('.image-plan')
    const design = this.$el.querySelector('.image-design')
    const build = this.$el.querySelector('.image-build')
    const label = this.$refs.labelEl
    const counter = this.$refs.counterEl

    gsap.set([plan, design, build], { scale: 1.05, opacity: 0 })
    gsap.set(plan, { opacity: 1 })

    const tl = gsap.timeline({
      scrollTrigger: {
        trigger: this.$el,
        start: 'top top',
        end: '+=2400',
        scrub: 0.8,
        pin: true
      },
      defaults: { ease: 'power2.out' }
    })

    tl.addLabel('step1')
      .fromTo(plan, { scale: 1.05, opacity: 0 }, { scale: 1, opacity: 1, duration: 0.8 })
      .fromTo(label, { y: 40, opacity: 0 }, { y: 0, opacity: 1, duration: 0.6 }, '<0.2')
      .call(() => { counter.textContent = '1–3'; label.textContent = 'plan' }, null, 'step1')

    tl.addLabel('step2')
      .to(plan, { opacity: 0, duration: 0.4 })
      .fromTo(design, { scale: 1.06, opacity: 0 }, { scale: 1, opacity: 1, duration: 0.8 }, '<')
      .fromTo(label, { y: 40, opacity: 0 }, { y: 0, opacity: 1, duration: 0.6 }, '<0.2')
      .call(() => { counter.textContent = '2–3'; label.textContent = 'design' }, null, 'step2')

    tl.addLabel('step3')
      .to(design, { opacity: 0, duration: 0.4 })
      .fromTo(build, { scale: 1.06, opacity: 0 }, { scale: 1, opacity: 1, duration: 0.8 }, '<')
      .fromTo(label, { y: 40, opacity: 0 }, { y: 0, opacity: 1, duration: 0.6 }, '<0.2')
      .call(() => { counter.textContent = '3–3'; label.textContent = 'build' }, null, 'step3')

    this.tl = tl
  },
  beforeDestroy() {
    if (this.tl && this.tl.scrollTrigger) this.tl.scrollTrigger.kill()
  }
}
</script>

<style lang="sass" scoped>
@import '@/assets/styles/section5.sass'
</style>
