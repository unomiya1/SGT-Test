<template>
  <div id="app">
    <Header />
    <Index />
  </div>
</template>

<script>
import Header from './components/Header.vue'
import Index from './pages/index.vue'

export default {
  name: 'App',
  components: {
    Header,
    Index
  }
}
</script>

<style lang="sass">
@import '@/assets/styles/typography.sass'
*
  box-sizing: border-box
</style>
