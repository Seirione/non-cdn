<script setup>  
import {ref} from 'vue'
import Header from '@/components/h_f_c/Header.vue';

const name =ref("Airone Pol");
const age = ref(22);
const href="Amen";
const isBtnDisabled = ref(false);
name.value =  ref("Prgoramming");
</script>





<template>
  <a v-bind:href="href"></a>
    <a v-bind:disabled="isBtnDisabled"></a> 
    <!-- :attrbutr ? :href :src image -->
<Header />
</template>








<style scoped>
</style>
