<template>
  <div class="rounded-lg">
    <h3 class="text-lg font-bold mb-4">{{ editStudent ? 'Edit Student' : 'Add Student' }}</h3>
    <form @submit.prevent="submitStudent" class="space-y-3">
      <input type="text" placeholder="Name" v-model="name" class="w-full border p-2 rounded" required>
      <input type="text" placeholder="City" v-model="city" class="w-full border p-2 rounded" required>
      <button type="submit" class="w-full bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600 rounded-lg">
        {{ editStudent ? 'Update Student' : 'Add Student' }}
      </button>
    </form>
  </div>
</template>

<script>
export default {
  name: "AddStudentForm",
  props: {
    editStudent: {
      type: Object,
      default: null
    }
  },
  emits: ['student-added', 'student-updated'],
  data() {
    return {
      name: "",
      city: ""
    }
  },
  watch: {
    editStudent: {
      immediate: true,
      handler(student) {
        if (student) {
          this.name = student.name
          this.city = student.city
        } else {
          this.name = ""
          this.city = ""
        }
      }
    }
  },
  methods: {
    submitStudent() {
      if (this.name && this.city) {
        if (this.editStudent) {
          this.$emit("student-updated", { id: this.editStudent.id, name: this.name, city: this.city })
        } else {
          this.$emit("student-added", { name: this.name, city: this.city })
        }
        this.name = ""
        this.city = ""
      }
    }
  }
}
</script>