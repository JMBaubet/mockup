<script setup>
defineProps({
  modelValue: Boolean
})

const emit = defineEmits(['update:modelValue'])
</script>

<template>
  <v-navigation-drawer 
    location="left" 
    :model-value="modelValue"
    @update:model-value="emit('update:modelValue', $event)"
    temporary 
    width="500"
  >
    <v-list-item
      prepend-icon="mdi-map-legend"
      title="Liste des circuits"
    ></v-list-item>

    <v-divider></v-divider>

    <v-list density="compact" nav>
      <v-list-item
        prepend-icon="mdi-view-dashboard"
        title="Home"
        value="home"
        @click="emit('update:modelValue', false)"
      ></v-list-item>
      <v-list-item
        prepend-icon="mdi-forum"
        title="About"
        value="about"
      ></v-list-item>
    </v-list>
  </v-navigation-drawer>
</template>