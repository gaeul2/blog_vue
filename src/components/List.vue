
<script>

export default {
  name: "List",
  data(){
    return {
      // blogNotes : [...blogNotes],
    }
  },
  props:{
    blogNotes : Object,
  }
}

</script>

<template>

  <div v-for="blog in blogNotes" :key="blog" >
    <h5>
      <router-link :to="`/detail/${blog.number}`">{{ blog.title }}</router-link>
    </h5>
    <p>{{ blog.date }}</p>
  </div>
</template>

<style scoped>

</style>