<template>
  <section class="section section-2" id="plan">
    <div class="container">
      <div class="content-wrapper">
        <div class="text-content" ref="textBlock">
          <h2 class="section-title">The sitemap of the experience</h2>
          <p class="section-description">
            Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum.
          </p>
        </div>
        <div class="image-layer">
          <img
            :class="['popup-image', { show: popupVisible }]"
            :src="popupImg"
            alt="popup"
            loading="lazy"
            @error="onImageError"
          />
          <img class="icon" :src="planIcon" alt="plan icon" />
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Section2',
  data() {
    return {
      popupVisible: false,
      popupImg: require('@/assets/image/imgi_14_638e3f15b3ed3463ebe6038b_pexels-wendy-wei-14397945-p-1080.jpg'),
      planIcon: require('@/assets/image/imgi_1_638e411bd0e9dd70ed4f30e8_plan.svg'),
    }
  },
  mounted() {
    requestAnimationFrame(() => {
      setTimeout(() => {
        this.popupVisible = true
      }, 150)
    })
  },
  methods: {
    onImageError(e) {
      const img = e && e.target ? e.target : null
      if (!img) return
      if (img.dataset.fallback) return
      img.dataset.fallback = '1'
      img.src = 'https://via.placeholder.com/1200x800?text=Fallback+Image'
      img.alt = 'fallback image'
      img.classList.add('show')
    }
  }
}
</script>

<style lang="sass" scoped>
@import '@/assets/styles/section2.sass'
</style>
