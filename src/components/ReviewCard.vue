<template>
  <div class="card">
    <h3>{{ review.restaurant_name }}</h3>
    <div class="rating">
      <span v-for="n in 5" :key="n" class="star" :class="{ filled: n <= review.rating }">★</span>
    </div>
    <p class="location">{{ review.location }}</p>
    <p class="review-text">{{ review.review }}</p>
    <div class="date">{{ formatDate(review.created_at) }}</div>
  </div>
</template>

<script setup>
const props = defineProps(['review'])

const formatDate = (dateString) => {
  return new Date(dateString).toLocaleDateString()
}
</script>

<style scoped>
.card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}

.card:hover {
  transform: translateY(-2px);
}

h3 {
  color: #333;
  margin-bottom: 8px;
  font-size: 1.2rem;
}

.rating {
  margin-bottom: 8px;
}

.star {
  color: #ddd;
  font-size: 18px;
}

.star.filled {
  color: #ffc107;
}

.location {
  color: #666;
  font-size: 14px;
  margin-bottom: 12px;
}

.review-text {
  color: #444;
  line-height: 1.5;
  margin-bottom: 12px;
}

.date {
  color: #999;
  font-size: 12px;
}
</style>