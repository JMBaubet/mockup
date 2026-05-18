<script setup>
const props = defineProps({
  theme: String
})

const emit = defineEmits(['update:theme', 'open-circuits', 'open-settings'])

function changeMode() {
  emit('update:theme', props.theme === 'light' ? 'dark' : 'light')
}

</script>

<template>
  <v-app-bar class="px-3">
    <v-btn
      icon='mdi-map-legend'
      
      slim
      @click="$emit('open-circuits')"
    ></v-btn>

    <v-spacer></v-spacer>
    <v-chip color="blue" variant="outlined" class="ma-2">
      DEV
    </v-chip>
    <v-chip color="orange" variant="outlined" class="ma-2">
      Version-1.0.1
    </v-chip>
    <v-chip color="red" variant="outlined" class="ma-2">
      Debug
    </v-chip>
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
      icon='mdi-close'
      slim 
    ></v-btn>
  </v-app-bar>
</template>