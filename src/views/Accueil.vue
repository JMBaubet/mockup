<script setup>
import { ref } from 'vue'
import Map from "../components/Accueil/Map.vue";
import AppBar from "../components/Accueil/AppBar.vue";
import CircuitsDrawer from "../components/Accueil/CircuitsDrawer.vue";
import SettingsDrawer from '../components/Accueil/SettingsDrawer.vue';
  
  const setting = ref(null)

  const theme = ref('dark')
  function changeMode() {
    theme.value = theme.value === 'light' ? 'dark' : 'light'
  }
</script>

<template>
  <v-app :theme="theme" class="h-screen w-screen">
    <v-layout>
      <CircuitsDrawer/>>
      
      <AppBar 
        :theme="theme" 
        @update:theme="changeMode" 
        @open-settings="setting = !setting"/>  

      <v-main fill-height style="padding-left: 492px;">       
        <Map/>
      </v-main>

      <!-- Utiliser le composant avec v-model -->
      <SettingsDrawer v-model="setting" />
    </v-layout>
  </v-app>
</template>
