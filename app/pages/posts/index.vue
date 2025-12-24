<template>
  <div>
  
      <UCard v-for="post in postsData" :key="post.id">
      <template #header>
        <Placeholder class="h-8">{{post.title}}</Placeholder>
      </template>

      <template #footer>
        {{post.content}}
      </template>
    </UCard>
    
  </div>

</template>

<script lang="ts" setup>
  definePageMeta({
    layout: "main"
  })

  const {data: postsData} = await useFetch<{
    title: string;
    id: number;
    content: string;
  }[]>("http://localhost:8080/posts")
</script>

<style>

</style>