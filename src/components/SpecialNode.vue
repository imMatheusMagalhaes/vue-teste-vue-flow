<script setup>
import { computed } from "vue";
import { Position, Handle } from "@vue-flow/core";

const props = defineProps({
  position: {
    type: Object,
    required: true,
  },
  data: {
    type: Object,
    required: true,
  },
  id: {
    type: String,
    required: true,
  },
});

const x = computed(() => `${Math.round(props.position.x)}px`);
const y = computed(() => `${Math.round(props.position.y)}px`);
</script>

<template>
  <div class="vue-flow__node-default">
    <div>{{ data.label }}</div>
    <button @click="$emit('add-card', props)">Add</button>

    <div>{{ x }} {{ y }}</div>

    <Handle id="source-bottom" type="source" :position="Position.Bottom" />
    <Handle id="source-right" type="source" :position="Position.Right" />
    <Handle id="source-left" type="source" :position="Position.Left" />
    <Handle id="source-top" type="source" :position="Position.Top" />

    <Handle id="target-bottom" type="target" :position="Position.Bottom" />
    <Handle id="target-right" type="target" :position="Position.Right" />
    <Handle id="target-left" type="target" :position="Position.Left" />
    <Handle id="target-top" type="target" :position="Position.Top" />
  </div>
</template>
