<!--Dlamini u24978966-->
<script setup>
  const config = useRuntimeConfig()

  const { data } = await useFetch(
    `${config.public.strapiUrl}/api/posts?populate=image`
  )

  const posts = computed(() => data.value?.data || [])
  const selectedCategory = ref('Categories')

  const categories = computed(() => {
    const ctg = posts.value.map(post => post.category)
    return ['Categories', ...new Set(ctg)]
  })

  const filteredPosts = computed(() => {
    if (selectedCategory.value === 'Categories') return posts.value
    return posts.value.filter(post => post.category === selectedCategory.value)
  })
</script>

<template>
  <div class="home">
    <h1>My Blog</h1>

    <select v-model="selectedCategory" class="selectCat">
      <option v-for="category in categories" :key="category">
        {{ category }}
      </option>
    </select>
    
    <div class="postCard">
    <PostCard 
      v-for="post in filteredPosts" 
      :key="post.id" 
      :post="post"
    />
    </div>
  </div>
</template>

<style scoped>
  @import url('https://fonts.googleapis.com/css2?family=Cal+Sans&display=swap');

  .home {
    font-size: 1.1rem;
    font-family: "Cal Sans", sans-serif;
    display: flex;
    justify-content: center;
    flex-direction: column;
    margin: auto;
    width: 50%;
  }

  h1 {
    font-family: "Cal Sans", sans-serif;
    font-size: 2.1rem;
    text-align: center;
  }

  .postCard {
    width: 80%;
    margin: 30px;
    display: flex;
    flex-direction: column;
    flex-wrap: wrap;
  }

  .selectCat {
    padding: 1rem;
    margin-bottom: auto;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 1rem;
    margin-left: 50px;
  }
</style>