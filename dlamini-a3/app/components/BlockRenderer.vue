<!--Dlamini u24978966-->
<script setup>
    defineProps({
    content: {
        type: Array,
        required: true
    }
    })
</script>

<template>
  <div>
    <div v-for="(block, index) in content" :key="index">
      <!-- Paragraph -->
      <p v-if="block.type === 'paragraph'">
        <span v-for="(child, i) in block.children" :key="i">
          <strong v-if="child.bold">{{ child.text }}</strong>
          <em v-else-if="child.italic">{{ child.text }}</em>
          <span v-else>{{ child.text }}</span>
        </span>
      </p>

      <!-- Headings -->
      <h2 v-else-if="block.type === 'heading' && block.level === 2">
        {{ block.children[0].text }}
      </h2>
      <h3 v-else-if="block.type === 'heading' && block.level === 3">
        {{ block.children[0].text }}
      </h3>

      <!-- Image -->
      <img 
        v-else-if="block.type === 'image'"
        :src="block.image.url"
        :alt="block.image.alternativeText || ''"
      />
    </div>
  </div>
</template>