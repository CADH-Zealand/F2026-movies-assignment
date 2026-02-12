<script>
import { watch } from 'vue';
import firedUpCover from './assets/images/fired_up_cover.jpg'

export default {
  name: '',
  components: {
  },
  data() {
    return {
      title: 'Fired up',
      year: 2009,
      imdbURL: 'https://www.imdb.com/title/tt1083456/',
      likes: 0,
      cover: firedUpCover,
      tempComment: '',
      comment: '',
      watched: false,
      watchedMessage: 'You have not watched this movie!'
    }
  },
  computed: {
    likesLevel() {
      if (this.likes <= 5) return 'grey';
      if (this.likes >= 6 && this.likes <= 10) return 'blue';
      return 'green';
    }
  },
  methods: {
    postComment() {
      this.comment = this.tempComment;
      this.tempComment = '';
    },
  },
  watch: {
    watched() {
      console.log("changed")
      if (this.watched) this.watchedMessage = 'You have watched this movie!';
      if (!this.watched) this.watchedMessage = 'You have not watched this movie!';
    }
  }
}
</script>

<template>
  <div class="movie_card" :class="[watched ? 'watched' : 'not-watched']">
    <div class="card_header">
      <img class="cover_image" :src="cover">
    </div>

    <div class="card_body">
      <h2 class="movie_title">{{ title }}</h2>

      <div class="movie_meta">
        <div class="meta_item">
          <span class="meta_label">Year:</span>
          <span class="meta_value">{{ year }}</span>
        </div>
        <div class="meta_item">
          <span class="meta_label">IMDB:</span>
          <a class="meta_link" :href="imdbURL" target="_blank">View on IMDB</a>
        </div>
      </div>

      <div class="likes_section">
        <div class="likes_count">
          <span class="likes_label">Likes:</span>
          <span class="likes_number" :style="{ color: likesLevel }">{{ likes }}</span>
        </div>
        <div class="likes_buttons">
          <button class="btn-like" @click="likes++">👍 Like</button>
          <button class="btn-dislike" @click="likes--">👎 Dislike</button>
        </div>
        <div class="watched_section">
          <input type="checkbox" v-model="watched"> {{ watchedMessage }}
        </div>
      </div>
    </div>

    <div class="card_comment_section">
      <h3 class="comments_title">Comments</h3>

      <div class="comments_display">
        <p class="comment_text">{{ comment }}</p>
      </div>

      <div class="comments_form_section">
        <label class="form_label">Write your comment</label>
        <form ref="commentForm" @submit.prevent="postComment" class="comment_form">
          <textarea v-model="tempComment" @keydown.enter.exact.prevent="$refs.commentForm.requestSubmit()"
            placeholder="Share your thoughts about this movie..." class="comment_textarea"></textarea>
          <div class="form_buttons">
            <button type="submit" class="btn-submit">Post comment</button>
            <button type="button" @click.prevent="tempComment = ''" class="btn-reset">Reset</button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<style scoped>
.watched_section {
  text-align: left;
}

.movie_card {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  margin: 40px auto;
  width: 100%;
  max-width: 480px;
  background: white;
  border: none;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
  color: #333;
  display: flex;
  flex-direction: column;
}

.movie_card.watched {
  border: 2px solid green;
}

.movie_card.not-watched {
  border: 2px solid orange;
}

.card_header {
  background: linear-gradient(135deg, #4a5568 0%, #2d3748 100%);
  padding: 16px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.cover_image {
  width: 100%;
  max-width: 280px;
  height: auto;
  border-radius: 12px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
  display: block;
  object-fit: cover;
}

.card_body {
  padding: 28px 24px 20px;
}

.movie_title {
  margin: 0 0 20px 0;
  font-size: 32px;
  color: #1a1a1a;
  font-weight: 700;
  line-height: 1.2;
}

.movie_meta {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 24px;
  padding-bottom: 20px;
  border-bottom: 1px solid #e5e5e5;
}

.meta_item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 15px;
}

.meta_label {
  color: #666;
  font-weight: 500;
}

.meta_value {
  color: #1a1a1a;
  font-weight: 600;
}

.meta_link {
  color: #4299e1;
  text-decoration: none;
  font-weight: 500;
  transition: all 0.2s ease;
  display: inline-flex;
  align-items: center;
}

.meta_link:hover {
  color: #2b6cb0;
  text-decoration: underline;
}

.likes_section {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.likes_count {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 16px;
}

.likes_label {
  color: #666;
  font-weight: 500;
}

.likes_number {
  color: #4299e1;
  font-weight: 700;
  font-size: 18px;
}

.likes_buttons {
  display: flex;
  gap: 10px;
}

.btn-like,
.btn-dislike {
  flex: 1;
  padding: 11px 16px;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.btn-like {
  background: linear-gradient(135deg, #4a5568 0%, #2d3748 100%);
  color: white;
  box-shadow: 0 4px 12px rgba(74, 85, 104, 0.3);
}

.btn-like:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 18px rgba(74, 85, 104, 0.4);
}

.btn-dislike {
  background: #f0f0f0;
  color: #666;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.btn-dislike:hover {
  background: #e5e5e5;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.btn-like:active,
.btn-dislike:active {
  transform: translateY(0);
}

.card_comment_section {
  padding: 24px;
  background: #f7fafc;
  border-top: 1px solid #e2e8f0;
}

.comments_title {
  margin: 0 0 18px 0;
  font-size: 20px;
  color: #1a1a1a;
  font-weight: 700;
}

.comments_display {
  margin-bottom: 22px;
  padding: 16px;
  background: #edf2f7;
  border-radius: 8px;
  min-height: 60px;
  border: 2px dashed #cbd5e0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.comment_text {
  margin: 0;
  font-size: 15px;
  line-height: 1.6;
  color: #333;
}

.comment_empty {
  margin: 0;
  font-size: 15px;
  color: #4a5568;
  font-style: italic;
  text-align: center;
}

.comments_form_section {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.form_label {
  display: block;
  font-size: 14px;
  font-weight: 600;
  color: #1a1a1a;
}

.comment_form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.comment_textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #cbd5e0;
  border-radius: 8px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  font-size: 14px;
  resize: vertical;
  min-height: 100px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
  background: white;
  color: #333;
}

.comment_textarea:focus {
  outline: none;
  border-color: #4299e1;
  box-shadow: 0 0 0 3px rgba(66, 153, 225, 0.1);
}

.comment_textarea::placeholder {
  color: #999;
}

.form_buttons {
  display: flex;
  gap: 10px;
}

.btn-submit,
.btn-reset {
  flex: 1;
  padding: 11px 16px;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.btn-submit {
  background: linear-gradient(135deg, #4299e1 0%, #3182ce 100%);
  color: white;
  box-shadow: 0 4px 12px rgba(66, 153, 225, 0.3);
}

.btn-submit:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 18px rgba(66, 153, 225, 0.4);
}

.btn-reset {
  background: #e5e5e5;
  color: #666;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.btn-reset:hover {
  background: #d5d5d5;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.12);
}

.btn-submit:active,
.btn-reset:active {
  transform: translateY(0);
}
</style>