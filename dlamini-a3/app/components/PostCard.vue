<!--DLAMINI u24978966-->
<script setup>
  const config = useRuntimeConfig()

  const props = defineProps({
    post: {
      type: Object,
      required: true
    }
  })

  const snippet = computed(() => {
    const blocks = props.post.content
    if (!blocks || blocks.length === 0) return ''
    // Get text from first block
    return blocks[0]?.children?.[0]?.text?.slice(0, 100) + '...' || ''
  })
</script>

<template>
  <div class="card">
    <img 
      v-if="post.image" :src="`${config.public.strapiUrl}${post.image.url}`" :alt="post.title"
    />
    <h2>{{ post.title }}</h2>
    <p>By {{ post.author }}</p>
    <p>{{ snippet }}</p>
    <NuxtLink :to="`/posts/${post.slug}`">Read more</NuxtLink>
  </div>
</template>

<style scoped>
  img {
    width:30%;
    height: 50%;
  }

  .card {
    background: #ededed;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    transition: transform 0.2s;
    width: 100%;
    height: 100%;  
    padding: 20px;
    margin: 30px;     
  }
</style>