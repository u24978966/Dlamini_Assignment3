<!--DLAMINI u24978966-->
<template>
    <nav>
        <NuxtLink to="/" class="navig">Home</NuxtLink>
        <NuxtLink to="/search" class="navig">Search</NuxtLink>
    </nav>
</template>

<style scoped>
  nav {
    display: flex;
    justify-content: space-evenly;
    background-color: black;
    width: 100%;
    padding: 20px;
    font-weight: bold;
    font-size: 1.5rem;
  }

  .navig {
    color: white;
    text-decoration: none;
  }

  .navig:hover {
    color:rgb(135, 135, 253);
  }
</style>