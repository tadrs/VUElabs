<template>
  <div class="min-h-screen bg-gray-100 flex flex-col mx-4 p-2">
    <AppHeader class="rounded-lg text-center"/>
    <div class="flex flex-1 m-5">
      <AppSidebar />
      <main class="flex-1 p-6 space-y-6">
        <StudentTable
          :students="students"
          @show-form="openAddForm"
          @edit-student="openEditForm"
          @delete-student="deleteStudent"
          class="rounded-lg"
        />

        <div v-if="showForm" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
          <div class="bg-white p-6 rounded shadow-lg w-96 relative">
            <button @click="closeForm" class="absolute top-2 right-2 text-gray-500 hover:text-gray-700">&times;</button>
            <AddStudentForm
              :editStudent="studentToEdit"
              @student-added="addStudent"
              @student-updated="updateStudent"
            />
          </div>
        </div>
      </main>
    </div>
    <AppFooter class="rounded-lg text-center"/>
  </div>
</template>

<script>
import AppHeader from './components/header.vue'
import AppSidebar from './components/sidebar.vue'
import AppFooter from './components/footer.vue'
import StudentTable from './components/table.vue'
import AddStudentForm from './components/AddStudent.vue'

export default {
  name: "App",
  components: { AppHeader, AppSidebar, AppFooter, StudentTable, AddStudentForm },
  data() {
    return {
      students: [],
      nextId: 1,
      showForm: false,
      studentToEdit: null   // null = add mode, object = edit mode
    }
  },
  methods: {
    openAddForm() {
      this.studentToEdit = null
      this.showForm = true
    },
    openEditForm(student) {
      this.studentToEdit = { ...student }   // copy so we don't mutate directly
      this.showForm = true
    },
    closeForm() {
      this.showForm = false
      this.studentToEdit = null
    },
    addStudent(student) {
      this.students.push({ id: this.nextId++, name: student.name, city: student.city })
      this.closeForm()
    },
    updateStudent(updated) {
      const index = this.students.findIndex(s => s.id === updated.id)
      if (index !== -1) {
        this.students.splice(index, 1, updated)
      }
      this.closeForm()
    },
    deleteStudent(id) {
      this.students = this.students.filter(s => s.id !== id)
    }
  }
}
</script>