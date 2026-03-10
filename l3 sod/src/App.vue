<template>
  <div class="posts-container">

    <h1 class="title">DummyJSON Blog Posts</h1>

    <div v-if="loading" class="loading">
      Loading posts...
    </div>

    <div class="posts-grid">

      <div v-for="post in posts" :key="post.id" class="post-card">

        <h2 class="post-title">{{ post.title }}</h2>

        <p class="post-body">
          {{ post.body }}
        </p>

        <div class="tags">
          <span v-for="tag in post.tags" :key="tag" class="tag">
            #{{ tag }}
          </span>
        </div>

        <div class="post-footer">

          <div class="stats">
            👍 {{ post.reactions.likes }}
            👎 {{ post.reactions.dislikes }}
          </div>

          <div class="views">
            👁 {{ post.views }} views
          </div>

        </div>

      </div>

    </div>

  </div>
</template>

<script>
export default {

  data() {
    return {
      posts: [],
      loading: true
    }
  },

  async mounted() {

    const res = await fetch("https://dummyjson.com/posts")
    const data = await res.json()

    this.posts = data.posts
    this.loading = false
  }

}
</script>

<style>

.posts-container{
  max-width:1200px;
  margin:auto;
  padding:30px;
  font-family:Arial;
}

.title{
  text-align:center;
  margin-bottom:40px;
  font-size:32px;
}

.posts-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
  gap:20px;
}

.post-card{
  background:white;
  border-radius:10px;
  padding:20px;
  box-shadow:0 5px 15px rgba(0,0,0,0.1);
  transition:0.3s;
}

.post-card:hover{
  transform:translateY(-5px);
}

.post-title{
  font-size:20px;
  margin-bottom:10px;
}

.post-body{
  color:#555;
  margin-bottom:15px;
}

.tags{
  margin-bottom:15px;
}

.tag{
  background:#eef2ff;
  padding:5px 10px;
  border-radius:5px;
  margin-right:5px;
  font-size:12px;
}

.post-footer{
  display:flex;
  justify-content:space-between;
  font-size:14px;
  color:#777;
}

.loading{
  text-align:center;
}

</style>