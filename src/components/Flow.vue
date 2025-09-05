<script setup>
import { ref } from "vue";
import { VueFlow, useVueFlow } from "@vue-flow/core";

import SpecialNode from "./SpecialNode.vue";
import SpecialEdge from "./SpecialEdge.vue";
const nodes = ref([]);
const edges = ref([]);
let verticalY = 100;

const { addNodes, onNodeDoubleClick, removeNodes } = useVueFlow();
const principalLaneIds = [];

function addCard(prevNode) {
  let nodeCount = nodes.value.length;

  const newNode = {
    id: nodeCount.toString(),
    type: "special",
    position: { x: 200, y: verticalY },
    draggable: true,
    data: { label: nodeCount.toString(), hello: "ola" },
  };

  if (prevNode) {
    newNode.position.x = prevNode.position.x + 200;
    newNode.position.y = prevNode.position.y;
  }

  if (nodeCount > 0) {
    const edge = {
      id: `e${
        prevNode?.id || principalLaneIds[principalLaneIds.length - 1]
      }-${nodeCount}`,
      source: prevNode?.id || principalLaneIds[principalLaneIds.length - 1],
      target: nodeCount.toString(),
      style: { stroke: "#6b7280", strokeWidth: 2 },
      type: "special",
      data: { label: nodeCount.toString(), hello: "ola" },
    };

    if (prevNode) {
      edge.sourceHandle = "source-right";
      edge.targetHandle = "target-left";
    } else {
      edge.targetHandle = "target-top";
    }
    edges.value.push(edge);
  }
  addNodes(newNode);
  if (!prevNode) {
    principalLaneIds.push(newNode.id);
    verticalY += 300;
  }
  nodeCount++;
  return;
}
</script>

<template>
  <div style="width: 100vh; height: 100vh">
    <button @click="addCard(null)">Add</button>

    <VueFlow v-model:nodes="nodes" v-model:edges="edges">
      <!-- bind your custom node type to a component by using slots, slot names are always `node-<type>` -->
      <template #node-special="specialNodeProps">
        <SpecialNode @add-card="addCard" v-bind="specialNodeProps" />
      </template>

      <!-- bind your custom edge type to a component by using slots, slot names are always `edge-<type>` -->
      <template #edge-special="specialEdgeProps">
        <SpecialEdge v-bind="specialEdgeProps" />
      </template>
    </VueFlow>
  </div>
</template>

<style>
/* import the necessary styles for Vue Flow to work */
@import "@vue-flow/core/dist/style.css";

/* import the default theme, this is optional but generally recommended */
@import "@vue-flow/core/dist/theme-default.css";
</style>
