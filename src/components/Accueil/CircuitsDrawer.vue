<script setup>
import Circuit from "./Circuit.vue";

defineProps({
  modelValue: Boolean
})

const emit = defineEmits(['update:modelValue'])
</script>

<template>
      <v-navigation-drawer
        permanent
        width="500"
        class=" py-2"
      >
      <!-- Navigation Drawer (Sidebar) - 500px -->
    
    <v-btn
      icon='mdi-image-plus-outline'
      variant="flat"
    ></v-btn>
    <v-btn
      icon='mdi-image-edit-outline'
      variant="flat"
    ></v-btn>
    <v-btn
      icon='mdi-image-search-outline'
      variant="flat"
    ></v-btn>
  
    <v-list-item class="pt-4 px-0" >
      <Circuit 
        backgroundColor="bg-yellow"
        nom="2024 Santa susanna 122 col turo de home"
        communes="100"
        url="https://www.openrunner.com/route-details/18239499"
      > 
    </Circuit>
      <Circuit> </Circuit>
      <Circuit> </Circuit>
      <Circuit> </Circuit>
      <Circuit> </Circuit>
      <Circuit> </Circuit>
      <Circuit> </Circuit>
      <Circuit> </Circuit>
      <Circuit> </Circuit>
      <Circuit> </Circuit>
    </v-list-item>
    

  </v-navigation-drawer>
</template>