<script setup>
defineProps({
  modelValue: Boolean
})

const emit = defineEmits(['update:modelValue'])
</script>

<template>
  <v-navigation-drawer
    location="right" 
    :model-value="modelValue"
    @update:model-value="emit('update:modelValue', $event)"
    temporary
  >
    <v-list-item
        prepend-icon="mdi-cog"
        title="Paramètres"
    ></v-list-item>

    <v-divider></v-divider>

    <v-list density="compact" nav>
        <v-list-item
        prepend-icon="mdi-database-cog-outline"
        title="Modes d'éxecution"
        value="mode"
        @click="emit('update:modelValue', false)"
        ></v-list-item>
        <v-list-item
        prepend-icon="mdi-map-legend"
        title="Nbre de circuits affichés"
        value="nbre-circuits"
        ></v-list-item>
        <v-list-item
        prepend-icon="mdi-key-chain"
        title="Licences"
        value="licences"
        ></v-list-item>
    </v-list>
  </v-navigation-drawer>
</template>
