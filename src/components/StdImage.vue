<template>
  <div class="card shadow-sm border-0">
    <div class="card-header bg-white border-0 pt-3">
      <h6 class="mb-0 fw-bold text-primary">รูป</h6>
    </div>
    <div class="card-body text-center">
      <img :src="imageUrl || 'https://via.placeholder.com/150'" 
           class="rounded-circle border mb-3 shadow-sm" 
           style="width: 120px; height: 120px; object-fit: cover;">
      
      <div class="input-group input-group-sm">
        <input type="text" v-model="tempUrl" class="form-control" placeholder="URL รูปภาพ">
        <button class="btn btn-primary" @click="saveImg">Save</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const imageUrl = ref('')
const tempUrl = ref('')

onMounted(async () => {
  const res = await fetch('http://localhost:3000/userImage')
  const data = await res.json()
  imageUrl.value = data.url
  tempUrl.value = data.url
})

async function saveImg() {
  await fetch('http://localhost:3000/userImage', {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ url: tempUrl.value })
  })
  imageUrl.value = tempUrl.value
}
</script>