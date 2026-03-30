<template>
  <div class="card shadow-sm border-0 h-100">
    <div class="card-header bg-primary text-white py-3">
      <h5 class="mb-0">
        <i class="bi bi-person-badge me-2"></i>ข้อมูลนิสิต({{ student?.studentId }})
      </h5>
    </div>

    <!-- Loading -->
    <div v-if="loading" class="card-body text-center py-5">
      <div class="spinner-border text-primary" role="status"></div>
      <p class="mt-2 text-muted">กำลังโหลดข้อมูล...</p>
    </div>

    <!-- Error State -->
    <div v-else-if="error" class="card-body text-center py-5">
      <div class="text-danger fs-1">⚠️</div>
      <p class="text-danger fw-semibold mt-2">เชื่อมต่อ json-server ไม่ได้</p>
      <p class="text-muted small">กรุณารัน: <code>npx json-server --watch data/db.json --port 3000</code></p>
      <button class="btn btn-outline-primary btn-sm mt-2" @click="fetchStudent">ลองใหม่</button>
    </div>

    <!-- Profile Display -->
    <div v-else-if="student && !isEditing" class="card-body">
      <div class="text-center mb-4">
        <img
          :src="student.photo"
          :alt="student.firstName"
          class="rounded-circle border border-3 border-primary shadow"
          width="120"
          height="120"
          style="object-fit: cover;"
        />
        <h5 class="mt-3 mb-0 fw-bold">{{ student.firstName }} {{ student.lastName }}</h5>
        <span class="badge bg-primary-subtle text-primary mt-1">{{ student.studentId }}</span>
        <h6>love me</h6>
      </div>

      <hr />

      <ul class="list-group list-group-flush">
        <li class="list-group-item px-0 d-flex align-items-start">
          <i class="bi bi-mortarboard-fill text-primary me-3 mt-1"></i>
          <div>
            <small class="text-muted d-block">สาขาวิชา</small>
            <span class="fw-semibold">{{ student.major }}</span>
          </div>
        </li>
        <li class="list-group-item px-0 d-flex align-items-start">
          <i class="bi bi-building text-primary me-3 mt-1"></i>
          <div>
            <small class="text-muted d-block">คณะ</small>
            <span class="fw-semibold">{{ student.faculty }}</span>
          </div>
        </li>
        <li class="list-group-item px-0 d-flex align-items-start">
          <i class="bi bi-house-door-fill text-primary me-3 mt-1"></i>
          <div>
            <small class="text-muted d-block">โรงเรียนเดิมสมัยหนุ่มๆ</small>
            <span class="fw-semibold">{{ student.previousSchool }}</span>
          </div>
        </li>
      </ul>

      <div class="mt-4">
        <button class="btn btn-outline-primary w-100" @click="startEdit">
          <i class="bi bi-pencil-square me-1"></i>แก้ไขข้อมูล
        </button>
      </div>
    </div>

    <!-- Edit Form -->
    <div v-else-if="isEditing" class="card-body">
      <h6 class="text-muted mb-3"><i class="bi bi-pencil me-1"></i>แก้ไขข้อมูลนิสิต</h6>

      <div class="mb-3">
        <label class="form-label fw-semibold">รหัสนิสิต</label>
        <input v-model="editForm.studentId" type="text" class="form-control" />
      </div>
      <div class="row mb-3">
        <div class="col">
          <label class="form-label fw-semibold">ชื่อ</label>
          <input v-model="editForm.firstName" type="text" class="form-control" />
        </div>
        <div class="col">
          <label class="form-label fw-semibold">นามสกุล</label>
          <input v-model="editForm.lastName" type="text" class="form-control" />
        </div>
      </div>
      <div class="mb-3">
        <label class="form-label fw-semibold">สาขาวิชา</label>
        <input v-model="editForm.major" type="text" class="form-control" />
      </div>
      <div class="mb-3">
        <label class="form-label fw-semibold">คณะ</label>
        <input v-model="editForm.faculty" type="text" class="form-control" />
      </div>
      <div class="mb-3">
        <label class="form-label fw-semibold">โรงเรียนเดิม</label>
        <input v-model="editForm.previousSchool" type="text" class="form-control" />
      </div>
      <div class="mb-3">
        <label class="form-label fw-semibold">URL รูปภาพ</label>
        <input v-model="editForm.photo" type="text" class="form-control" />
        <div class="mt-2 text-center" v-if="editForm.photo">
          <img :src="editForm.photo" width="60" height="60" class="rounded-circle border" style="object-fit:cover;" />
        </div>
      </div>

      <div class="d-flex gap-2 mt-3">
        <button class="btn btn-success flex-grow-1" @click="saveEdit" :disabled="saving">
          <span v-if="saving" class="spinner-border spinner-border-sm me-1"></span>
          <i v-else class="bi bi-check-lg me-1"></i>บันทึก
        </button>
        <button class="btn btn-secondary flex-grow-1" @click="cancelEdit">
          <i class="bi bi-x-lg me-1"></i>ยกเลิก
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const API = 'http://localhost:3000'

const student = ref(null)
const error = ref(false)
const loading = ref(true)
const isEditing = ref(false)
const saving = ref(false)
const editForm = ref({})

// โหลดข้อมูลนิสิต
async function fetchStudent() {
  try {
    loading.value = true
    const res = await axios.get(`${API}/profile`)
    student.value = res.data
  } catch (err) {
    console.error('โหลดข้อมูลไม่สำเร็จ:', err)
    error.value = true
  } finally {
    loading.value = false
  }
}

// เปิด Form แก้ไข — copy ข้อมูลปัจจุบันเข้า editForm
function startEdit() {
  editForm.value = { ...student.value }
  isEditing.value = true
}

// บันทึกข้อมูลผ่าน PUT
async function saveEdit() {
  try {
    saving.value = true
    const res = await axios.put(`${API}/profile`, editForm.value)
    student.value = res.data
    isEditing.value = false
  } catch (err) {
    alert('บันทึกไม่สำเร็จ: ' + err.message)
  } finally {
    saving.value = false
  }
}

function cancelEdit() {
  isEditing.value = false
}

onMounted(fetchStudent)
</script> 