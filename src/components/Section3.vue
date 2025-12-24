<template>
  <section class="section section-3" id="design">
    <div class="container">
      <div class="content-wrapper">
        <div class="text-content" ref="textBlock">
          <h2 class="section-title">Time to paint the room walls</h2>
          <p class="section-description">
            Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et.
          </p>
        </div>
        <div class="image-layer">
          <img :class="['background-image', { show: popupVisible }]" :src="bgImage" alt="Background">
          <img :src="logoImage" alt="Logo" class="icon">
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Section3',
  data() {
    return {
      bgImage: require('@/assets/image/imgi_19_638e4092e9575c0f9629ae01_walls-p-1080.jpg'),
      logoImage: require('@/assets/image/imgi_3_638e3f259cd4ab766024d0e3_icon.svg'),
      popupVisible: false
    };
  },
  mounted() {
    requestAnimationFrame(() => {
      setTimeout(() => {
        this.popupVisible = true
      }, 150)
    })
  }
}
</script>

<style lang="sass" scoped>
@import '@/assets/styles/section3.sass'
</style>
