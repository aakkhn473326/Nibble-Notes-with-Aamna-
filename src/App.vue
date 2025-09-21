<script setup>
import { ref, onMounted } from 'vue'
import { supabase } from './supabase.js'
import AddReviewModal from './components/AddReviewModal.vue'
import ReviewCard from './components/ReviewCard.vue'

const reviews = ref([])
const showModal = ref(false)

const fetchReviews = async () => {
  const { data } = await supabase.from('reviews').select('*').order('created_at', { ascending: false })
  reviews.value = data || []
}

const addReview = async (reviewData) => {
  const { error } = await supabase.from('reviews').insert(reviewData)
  if (!error) {
    fetchReviews()
    showModal.value = false
  }
}

onMounted(() => {
  fetchReviews()
})
</script>

<template>
  <div class="app">
    <header>
      <h1>Nibble Notes</h1>
      <button @click="showModal = true" class="add-btn">+ Add New Review</button>
    </header>
    
    <div class="reviews-grid">
      <ReviewCard 
        v-for="review in reviews" 
        :key="review.id" 
        :review="review"
      />
    </div>
    
    <AddReviewModal 
      v-if="showModal" 
      @close="showModal = false"
      @submit="addReview"
    />
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: #f5f5f5;
}

.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

h1 {
  color: #333;
  font-size: 2rem;
}

.add-btn {
  background: #007bff;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}

.add-btn:hover {
  background: #0056b3;
}

.reviews-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
}
</style>
