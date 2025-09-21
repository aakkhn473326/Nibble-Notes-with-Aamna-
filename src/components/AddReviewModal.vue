<template>
  <div class="modal-overlay" @click="$emit('close')">
    <div class="modal" @click.stop>
      <h2>Add New Review</h2>
      <form @submit.prevent="submitReview">
        <input v-model="form.restaurant_name" placeholder="Restaurant Name" required>
        <input v-model="form.location" placeholder="Location" required>
        <div class="rating-input">
          <label>Rating:</label>
          <div class="stars">
            <span v-for="n in 5" :key="n" @click="form.rating = n" class="star" :class="{ active: n <= form.rating }">★</span>
          </div>
        </div>
        <textarea v-model="form.review" placeholder="Your review..." rows="4" required></textarea>
        <div class="buttons">
          <button type="button" @click="$emit('close')" class="cancel-btn">Cancel</button>
          <button type="submit" class="submit-btn">Add Review</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['close', 'submit'])

const form = ref({
  restaurant_name: '',
  location: '',
  rating: 0,
  review: ''
})

const submitReview = () => {
  if (form.value.rating === 0) return
  emit('submit', form.value)
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal {
  background: white;
  border-radius: 12px;
  padding: 30px;
  width: 90%;
  max-width: 500px;
}

h2 {
  margin-bottom: 20px;
  color: #333;
}

input, textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  margin-bottom: 15px;
  font-size: 16px;
}

.rating-input {
  margin-bottom: 15px;
}

.rating-input label {
  display: block;
  margin-bottom: 8px;
  color: #333;
}

.stars {
  display: flex;
  gap: 4px;
}

.star {
  font-size: 24px;
  color: #ddd;
  cursor: pointer;
  transition: color 0.2s;
}

.star.active {
  color: #ffc107;
}

.buttons {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
}

.cancel-btn {
  padding: 10px 20px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 6px;
  cursor: pointer;
}

.submit-btn {
  padding: 10px 20px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.submit-btn:hover {
  background: #0056b3;
}
</style>