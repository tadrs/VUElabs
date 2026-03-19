<template>
  <div class="min-h-screen bg-gray-100 flex flex-col mx-4 p-2">
    <AppHeader class="rounded-lg text-center"/>
    <div class="flex flex-1 m-5">
      <AppSidebar />
      <main class="flex-1 p-6 space-y-6">
        <StudentTable :students="students" @show-form="showForm = true" class="rounded-lg"/>

        <div v-if="showForm" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
          <div class="bg-white p-6 rounded shadow-lg w-96 relative">
            <button @click="showForm = false" class="absolute top-2 right-2 text-gray-500 hover:text-gray-700">&times;</button>
            <AddStudentForm @student-added="addStudent" />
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
      showForm: false
    }
  },
  methods: {
    addStudent(student) {
      this.students.push({ id: this.nextId++, name: student.name, city: student.city })
      this.showForm = false
    }
  }
}
</script>