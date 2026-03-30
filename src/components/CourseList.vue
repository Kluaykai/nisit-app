  <template>
    <div class="card shadow-sm border-0">
      <div class="card-header bg-success text-white py-3 d-flex justify-content-between align-items-center">
        <h5 class="mb-0">
          <i class="bi bi-journal-bookmark-fill me-2"></i>รายวิชาที่ลงทะเบียน
        </h5>
        <button class="btn btn-light btn-sm" @click="openAddModal">
          <i class="bi bi-plus-lg me-1"></i>เพิ่มวิชา
        </button>
      </div>

      <div class="card-body p-0">
        <!-- Loading -->
        <div v-if="loading" class="text-center py-5">
          <div class="spinner-border text-success" role="status"></div>
          <p class="mt-2 text-muted">กำลังโหลด...</p>
        </div>  

        <!-- Table -->
        <div v-else class="table-responsive">
          <table class="table table-hover align-middle mb-0">
            <thead class="table-light">
              <tr>
                <th class="ps-4">มีกี่วิชา</th>
                <th class="ps-4">รหัสวิชา</th>
                <th>ชื่อวิชา</th>
                <th class="text-center">หน่วยกิต</th>
                <th class="text-center">เกรด</th>
                <th class="text-center">ตั้งค่า</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="courses.length === 0">
                <td colspan="5" class="text-center text-muted py-4">
                  <i class="bi bi-inbox fs-4 d-block mb-1"></i>ยังไม่มีรายวิชา
                </td>
              </tr>
              <tr v-for="(course, index) in courses" :key="course.id">
                <td class="fw-semibold">{{ index + 1 }}</td>
                <td class="ps-4">
                  <span class="badge bg-success-subtle text-success fw-semibold fs-6">
                    {{ course.courseCode }}
                  </span>
                </td>
                <td class="fw-semibold">{{ course.courseName }}</td>
                <td class="text-center">
                  <span class="badge bg-secondary">{{ course.credits }} หน่วย</span>
                </td>
                <td class="text-center">
                  <span class="badge fs-6" :class="gradeClass(course.grade)">{{ course.grade }}</span>
                </td>
                <td class="text-center">
                  <div class="btn-group btn-group-sm">
                    <button class="btn btn-outline-primary" @click="openEditModal(course)">
                      ✏️ แก้ไข
                    </button>
                    <button class="btn btn-outline-danger" @click="deleteCourse(course)">
                      🗑️ ลบ
                    </button>
                  </div>
                </td>
              </tr>
            </tbody>
            <tfoot v-if="courses.length > 0" class="table-light">
              <tr>
                <td colspan="2" class="ps-4 fw-bold">รวมทั้งหมด {{ courses.length }} วิชา</td>
                <td class="text-center fw-bold">{{ totalCredits }} หน่วย</td>
                <td colspan="2"></td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>
    </div>

    <!-- Modal เพิ่ม/แก้ไข -->
    <div class="modal fade" id="courseModal" tabindex="-1" ref="modalRef">
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content">
          <div class="modal-header" :class="isEditMode ? 'bg-primary text-white' : 'bg-success text-white'">
            <h5 class="modal-title">
              <i class="bi me-2" :class="isEditMode ? 'bi-pencil-square' : 'bi-plus-circle'"></i>
              {{ isEditMode ? 'แก้ไขรายวิชา' : 'เพิ่มรายวิชา' }}
            </h5>
            <button type="button" class="btn-close btn-close-white" @click="closeModal"></button>
          </div>
          <div class="modal-body">
            <div class="mb-3">
              <label class="form-label fw-semibold">รหัสวิชา <span class="text-danger">*</span></label>
              <input
                v-model="form.courseCode"
                type="text"
                class="form-control"
                :class="{ 'is-invalid': errors.courseCode }"
                placeholder="เช่น CS101"
              />
              <div class="invalid-feedback">{{ errors.courseCode }}</div>
            </div>
            <div class="mb-3">
              <label class="form-label fw-semibold">ชื่อวิชา <span class="text-danger">*</span></label>
              <input
                v-model="form.courseName"
                type="text"
                class="form-control"
                :class="{ 'is-invalid': errors.courseName }"
                placeholder="เช่น Introduction to Programming"
              />
              <div class="invalid-feedback">{{ errors.courseName }}</div>
            </div>
            <div class="row mb-3">
              <div class="col">
                <label class="form-label fw-semibold">หน่วยกิต <span class="text-danger">*</span></label>
                <select v-model.number="form.credits" class="form-select">
                  <option value="1">1</option>
                  <option value="2">2</option>
                  <option value="3">3</option>
                  <option value="4">4</option>
                </select>
              </div>
              <div class="col">
                <label class="form-label fw-semibold">เกรด <span class="text-danger">*</span></label>
                <select v-model="form.grade" class="form-select">
                  <option value="A">A</option>
                  <option value="B+">B+</option>
                  <option value="B">B</option>
                  <option value="C+">C+</option>
                  <option value="C">C</option>
                  <option value="D+">D+</option>
                  <option value="D">D</option>
                  <option value="F">F</option>
                  <option value="W">W</option>
                </select>
              </div>
            </div>
          </div>
          <div class="modal-footer">
            <button class="btn btn-secondary" @click="closeModal">
              <i class="bi bi-x me-1"></i>ยกเลิก
            </button>
            <button
              class="btn"
              :class="isEditMode ? 'btn-primary' : 'btn-success'"
              @click="saveCourse"
              :disabled="saving"
            >
              <span v-if="saving" class="spinner-border spinner-border-sm me-1"></span>
              <i v-else class="bi bi-check-lg me-1"></i>
              {{ isEditMode ? 'บันทึกการแก้ไข' : 'เพิ่มวิชา' }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </template>

  <script setup>
  import { ref, computed, onMounted } from 'vue'
  import axios from 'axios'

  const API = 'http://localhost:3000'

  const courses = ref([])
  const loading = ref(true)
  const saving = ref(false)
  const isEditMode = ref(false)
  const modalRef = ref(null)
  let bsModal = null

  const form = ref({ courseCode: '', courseName: '', credits: 3, grade: 'A' })
  const errors = ref({})

  // คำนวณหน่วยกิตรวม — Number() ป้องกัน NaN กรณี credits เป็น string
  const totalCredits = computed(() => courses.value.reduce((sum, c) => sum + Number(c.credits), 0))

  // สีเกรด
  function gradeClass(grade) {
    if (grade === 'A') return 'bg-success'
    if (grade === 'B+' || grade === 'B') return 'bg-primary'
    if (grade === 'C+' || grade === 'C') return 'bg-warning text-dark'
    if (grade === 'D+' || grade === 'D') return 'bg-danger'
    if (grade === 'F') return 'bg-dark'
    return 'bg-secondary'
  }

  // โหลดรายวิชา
  async function fetchCourses() {
    try {
      loading.value = true
      const res = await axios.get(`${API}/courses`)
      courses.value = res.data
    } catch (err) {
      console.error('โหลดข้อมูลวิชาไม่สำเร็จ:', err)
    } finally {
      loading.value = false
    }
  }

  // เปิด Modal
  function openAddModal() {
    isEditMode.value = false
    form.value = { courseCode: '', courseName: '', credits: 3, grade: 'A' }
    errors.value = {}
    getModal().show()
  }

  function openEditModal(course) {
    isEditMode.value = true
    form.value = { ...course }
    errors.value = {}
    getModal().show()
  }

  function closeModal() {
    getModal().hide()
  }

  function getModal() {
    if (!bsModal) {
      bsModal = new window.bootstrap.Modal(modalRef.value)
    }
    return bsModal
  }

  // Validate
  function validate() {
    errors.value = {}
    if (!form.value.courseCode.trim()) errors.value.courseCode = 'กรุณากรอกรหัสวิชา'
    if (!form.value.courseName.trim()) errors.value.courseName = 'กรุณากรอกชื่อวิชา'
    return Object.keys(errors.value).length === 0
  }

  // บันทึก (เพิ่ม หรือ แก้ไข)
  async function saveCourse() {
    if (!validate()) return
    try {
      saving.value = true
      if (isEditMode.value) {
        // PUT — แก้ไข
        const res = await axios.put(`${API}/courses/${form.value.id}`, form.value)
        const idx = courses.value.findIndex(c => c.id === form.value.id)
        if (idx !== -1) courses.value[idx] = res.data
      } else {
        // POST — เพิ่มใหม่
        const res = await axios.post(`${API}/courses`, form.value)
        courses.value.push(res.data)
      }
      closeModal()
    } catch (err) {
      alert('บันทึกไม่สำเร็จ: ' + err.message)
    } finally {
      saving.value = false
    }
  }

  // ลบวิชา
  async function deleteCourse(course) {
    if (!confirm(`ต้องการลบวิชา "${course.courseName}" ใช่หรือไม่?`)) return
    try {
      await axios.delete(`${API}/courses/${course.id}`)
      courses.value = courses.value.filter(c => c.id !== course.id)
    } catch (err) {
      alert('ลบไม่สำเร็จ: ' + err.message)
    }
  }

  onMounted(fetchCourses)
  </script>