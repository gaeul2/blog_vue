<script>
// import List from "@/components/List.vue";
import blogNotes from "./data/blogNotes.js"

export default {
  name: 'App',
  // components: {List},
  data(){
    return {
      blogNotes : [...blogNotes],
    }
  },

}
</script>

<template>
  <nav class="navbar navbar-expand-lg navbar-light bg-light">
    <div class="container-fluid">
      <a class="navbar-brand" href="#">블로그</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav">
          <li class="nav-item">
            <router-link to="/">Home</router-link>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#">인사말</a>
          </li>
          <li class="nav-item">
            <router-link to="/list">글목록</router-link>
          </li>
          <li class="nav-item">
            <a class="nav-link disabled">오시는길</a>
          </li>
        </ul>
      </div>
    </div>
  </nav>

  <!--  글?-->
  <router-view :blogNotes="blogNotes"></router-view>
<!--  <List :blogNotes="blogNotes" />-->
</template>

<style scoped>
header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }

}
</style>
