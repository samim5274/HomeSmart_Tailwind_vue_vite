
<template>
  <TheNavbar></TheNavbar>  
  <TheHeader></TheHeader> 
  <TheCard></TheCard> 
  <ThePartners></ThePartners>
  <TheHomeCTA></TheHomeCTA>
  <TheForm></TheForm>
</template>

<script>
import TheNavbar from './components/TheNavbar.vue';
import TheHeader from './components/Theheader.vue';
import TheCard from './components/TheCard.vue';
import ThePartners from './components/ThePartners.vue';
import TheHomeCTA from './components/TheHomeCTA.vue';
import TheForm from './components/TheForm.vue';

export default{
  components: {
    TheNavbar,
    TheHeader,
    TheCard,
    ThePartners,
    TheHomeCTA,
    TheForm,
  }
}
</script>


<style scoped>

</style>
