<script setup>
import { ref } from 'vue'
import Map from "../components/Map.vue";
import AppBar from "../components/Accueil/AppBar.vue";
import CircuitsDrawer from "../components/Accueil/CircuitsDrawer.vue";
import SettingsDrawer from '../components/Accueil/SettingsDrawer.vue';
  
  const setting = ref(null)
  const circuits = ref(null)

  const theme = ref('dark')
  function changeMode() {
    theme.value = theme.value === 'light' ? 'dark' : 'light'
  }
</script>

<template>
    <v-app :theme="theme" class="h-screen w-screen">

      <AppBar 
        :theme="theme" 
        @update:theme="theme = $event"
        @open-circuits="circuits = !circuits"
        @open-settings="setting = !setting"
      />

      <v-main fill-height>       
        <Map/>
      </v-main>


      <!-- Utiliser le composant avec v-model -->
      <CircuitsDrawer v-model="circuits" />

      <SettingsDrawer v-model="setting" />

    </v-app>
</template>
