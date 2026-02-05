<script>
import firedUpCover from './assets/images/fired_up_cover.jpg'

export default {
  name: '',
  data() {
    return {
      title: 'Fired up',
      year: 2009,
      imdbURL: 'https://www.imdb.com/title/tt1083456/',
      likes: 0,
      cover: firedUpCover
    }
  },
  methods: {

  },
  components: {

  }
}
</script>

<template>
  <div class="movie_card">
    <img class="cover_image" :src="cover
      ">
    <h2>{{ title }}</h2>
    <div>
      <p>Year: {{ year }}</p>
    </div>
    <div>
      <p>IMDB:
        <a :href="imdbURL" target="_blank">
          Link til IMDB
        </a>
      </p>
    </div>
    <div>
      <p>Likes: {{ likes }}</p>
    </div>
    <button @click="likes++">Like!</button>
    <button @click="likes--">Dislike!</button>
  </div>
</template>

<style scoped>
.movie_card {
  margin: 40px auto;
  width: fit-content;
  border: 1px solid black;
  padding: 40px;
}

.cover_image {
  width: 300px;
}
</style>