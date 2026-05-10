<!--DLAMINI u24978966-->
<script setup>
    const config = useRuntimeConfig()

    const { data } = await useFetch(
    `${config.public.strapiUrl}/api/posts`
    )

    const posts = computed(() => data.value?.data || [])
    const query = ref('')

    const filteredPosts = computed(() =>
    posts.value.filter(post =>
        post.title.toLowerCase().includes(query.value.toLowerCase()) ||
        post.author.toLowerCase().includes(query.value.toLowerCase())
    )
    )
</script>

<template>
    <div class="main">
        <h1>Search</h1>
        <input v-model="query" type="text" placeholder="Search..." class="searchBar" />
        <div v-for="post in filteredPosts" :key="post.id" class="filtered">
            <h2>{{ post.title }}</h2>
            <p> {{ post.author }}</p>
            <NuxtLink :to="`/posts/${post.slug}`" class="link">Read More On Post</NuxtLink>
        </div>
    </div>
</template>

<style scoped>
    @import url('https://fonts.googleapis.com/css2?family=Cal+Sans&display=swap');
    @import url('https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,100..1000;1,9..40,100..1000&display=swap');
    
    h1 {
        font-family: "Cal Sans", sans-serif;
        font-size: 2.1rem;
    }

    .main {
        font-family: "DM Sans", sans-serif;
        display: flex;
        justify-content: center;
        flex-direction: column;
        width: 60%;
        margin: auto;
    }

    .searchBar {
         padding: 1rem;
         margin-bottom: auto;
         border: 1px solid #ddd;
         border-radius: 5px;
         font-size: 1rem;
    }

    .filtered {
        border-radius: 5px;
        padding: 20px;
        width: 80%;
        margin: 30px 10px;
        box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    }
</style>