<template>
  <v-card class="mx-auto" max-width="500">
    <v-card-title> 2024 santa susanna 122 col turo de home </v-card-title>

    <v-card-subtitle> Distance : 123.5 km | Dénivelé : 2094 m </v-card-subtitle>

    <v-card-actions>
      <v-btn
        color="orange-lighten-2"
        text="Configurer"
        @click="show = !show; info =false"
      ></v-btn>
      <v-btn
        icon="mdi-information-outline"
        color="blue"
        @click="info = !info; show = false"
      ></v-btn>

      <v-spacer></v-spacer>
      <v-btn icon="mdi-star-outline" color="yellow-darken-3"></v-btn>
      <v-btn icon="mdi-map-check-outline" color="blue"></v-btn>
      <v-btn icon="mdi-video-image" color="green"></v-btn>
    </v-card-actions>

    <v-expand-transition>
      <div v-show="show">
        <v-divider></v-divider>
        <v-btn icon="mdi-pencil" variant="flat"></v-btn>
        <v-btn icon="mdi-account-group" variant="flat"></v-btn>
        <v-btn icon="mdi-sun-thermometer-outline" variant="flat"></v-btn>

        <v-btn icon="mdi-delete" color="red" variant="plain"></v-btn>
      </div>
    </v-expand-transition>

    <v-expand-transition>
      <div v-show="info">
        <v-divider></v-divider>

        <v-card-text> Information sur le cicuit.... </v-card-text>
      </div>
    </v-expand-transition>
  </v-card>
</template>

<script setup>
  import { ref } from 'vue'

  const show = ref(false)
  const info = ref(false)
</script>