<template>
  <section class="section section-4" id="build">
    <div class="container">
      <div class="content-wrapper">
        <div class="text-content" ref="textBlock">
          <h2 class="section-title">Magic happenes to build it out</h2>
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
  name: 'Section4',
  data() {
    return {
      bgImage: require('@/assets/image/imgi_22_638e45c467fd8f44a5687f97_pexels-cottonbro-studio-5474032-p-1080.jpg'),
      logoImage: require('@/assets/image/imgi_5_638e45c4ee2e7c91334d22ba_code.svg'),
      popupVisible: false,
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
@import '@/assets/styles/section4.sass'
</style>
