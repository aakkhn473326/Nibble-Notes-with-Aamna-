<template>
  <div>
    <h3>Notes</h3>
    <ul>
      <li v-for="note in notes" :key="note.id">{{ note.title }}</li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { supabase } from '../supabase.js'

const notes = ref([])
let subscription

onMounted(async () => {
  // Get initial data
  const { data } = await supabase.from('notes').select('*')
  notes.value = data || []

  // Listen for real-time changes
  subscription = supabase
    .channel('notes')
    .on('postgres_changes', { event: '*', schema: 'public', table: 'notes' }, 
        (payload) => {
          if (payload.eventType === 'INSERT') {
            notes.value.push(payload.new)
          } else if (payload.eventType === 'DELETE') {
            notes.value = notes.value.filter(note => note.id !== payload.old.id)
          } else if (payload.eventType === 'UPDATE') {
            const index = notes.value.findIndex(note => note.id === payload.new.id)
            if (index !== -1) notes.value[index] = payload.new
          }
        })
    .subscribe()
})

onUnmounted(() => {
  if (subscription) subscription.unsubscribe()
})
</script>