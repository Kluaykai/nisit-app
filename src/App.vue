<template>
  <div>
    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark" style="background: linear-gradient(135deg, #1a237e, #1565c0);">
      <div class="container">
        <a class="navbar-brand fw-bold d-flex align-items-center gap-2" href="#">
          <i class="bi bi-mortarboard-fill fs-4"></i>
          <span>Student Portal for me</span>
        </a>
        <span class="navbar-text text-white-50 small">
          <i class="bi bi-circle-fill text-success me-1" style="font-size: 0.5rem;"></i>
          ระบบข้อมูลของผม
        </span>
      </div>
    </nav>

    <!-- Main Content -->
    <div class="container py-10">
      <div class="row g-4">
        <!-- Left: StudentProfile -->
        <div class="col-lg-10">
          <StudentProfile />
        </div>

        <!-- Right: CourseList -->
        <div class="col-lg-10"> <CourseList />
</div>

<div class="col-lg-2"> <StdImage :id="'6730200618'" />
</div>
      </div>

      <!-- Footer -->
      <footer class="text-center text-muted mt-5 pt-4 border-top small">
        <i class="bi bi-code-slash me-1"></i>
        พัฒนาด้วย Vue 3 + Bootstrap 5 + json-server by fame บางน้ำเปรี้ยว
      </footer>
    </div>
  </div>
</template>

<script setup>
import StudentProfile from './components/StudentProfile.vue'
import CourseList from './components/CourseList.vue'
import StdImage from './components/StdImage.vue'
</script>

<style>
* {
  font-family: 'Sarabun', sans-serif;
}

body {
  background-color: #42a5f5;
  min-height: 100vh;
}

.card {
  border-radius: 12px;
  transition: box-shadow 0.2s;
}

.card:hover {
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.1) !important;
}

.card-header {
  border-radius: 12px 12px 0 0 !important;
}

.list-group-item {
  border-left: none;
  border-right: none;
}

.table th {
  font-weight: 600;
  font-size: 0.875rem;
  letter-spacing: 0.03em;
}

.btn {
  border-radius: 8px;
}

.modal-content {
  border-radius: 16px;
  border: none;
}

.modal-header {
  border-radius: 16px 16px 0 0;
}

.badge {
  border-radius: 6px;
}

/* Navbar active indicator line */
.navbar::after {
  content: '';
  display: block;
  height: 3px;
  background: linear-gradient(90deg, #42a5f5, #26c6da, #66bb6a);
}
</style>