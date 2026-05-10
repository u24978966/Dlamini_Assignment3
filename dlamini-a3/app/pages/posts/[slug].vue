<!--DLAMINI u24978966-->
<script setup>
import BlockRenderer from '~/components/BlockRenderer.vue';

    const config = useRuntimeConfig()
    const route = useRoute()

    const { data } = await useFetch(
    `${config.public.strapiUrl}/api/posts?filters[slug][$eq]=${route.params.slug}&populate=image`
    )

    const post = computed(() => data.value?.data?.[0] || null)
</script>

<template>
    <div v-if="post" class="post">
        <h1>{{ post.title }}</h1>
        <p>{{ post.author }}</p>
        <p class="category"> {{ post.category }}</p>

        <img v-if="post.image" :src="`${config.public.strapiUrl}${post.image.url}`" :alt="post.title" />

        <BlockRenderer v-if="post.content" :content="post.content" />
    </div>
    <div v-else>
        <p>Post not found</p>
    </div>
</template>

<style scoped>
    @import url('https://fonts.googleapis.com/css2?family=Cal+Sans&display=swap');
    @import url('https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,100..1000;1,9..40,100..1000&display=swap');

  .post {
    font-size: 1.1rem;
    font-family: "DM Sans", sans-serif;
    font-weight: 600;
    margin: auto;
    width: 70%;
    border-radius: 5px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    padding: 50px;
    margin-top: 50px;
  }

  h1 {
    font-family: "Cal Sans", sans-serif;
    font-size: 2rem;
    text-align: center;
  }

  img {
    width: 60%;
    height: 90%;
  }

  .category {
    opacity: 0.7;
  }
</style>