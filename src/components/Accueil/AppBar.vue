<script setup>
const props = defineProps({
  theme: String
})

const emit = defineEmits(['update:theme', 'open-settings'])

function changeMode() {
  emit('update:theme', props.theme === 'light' ? 'dark' : 'light')
}

</script>

<template>
  <v-app-bar >
    <v-icon
      class="ma-2"
      color="green-darken-2"
      icon="mdi-web-check"
    ></v-icon>

    <v-spacer></v-spacer>
    <v-icon
      show="false"
      class="ma-2"
      color="blue-darken-2"
      icon="mdi-tools"
    ></v-icon>

    <v-btn color="green" variant="text" class="ma-2">
      Environnement : OK
    </v-btn>

    <v-icon
      class="ma-2"
      color="purple"
      icon="mdi-bug"
    ></v-icon>

    <v-spacer></v-spacer>
    
    
    <v-btn
      :icon="props.theme === 'light' ? 'mdi-weather-sunny' : 'mdi-weather-night'"
      slim
      @click="changeMode"
    ></v-btn>
    <v-btn
      icon='mdi-cog-outline'
      slim
      @click="$emit('open-settings')"
    ></v-btn>
    <v-btn
      color="red"
      icon='mdi-exit-to-app'
    ></v-btn>
  </v-app-bar>
</template>