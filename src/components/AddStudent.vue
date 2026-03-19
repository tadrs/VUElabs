<template>
  <div class="rounded-lg">
    <h3 class="text-lg font-bold mb-4">Add Student</h3>
    <form @submit.prevent="submitStudent" class="space-y-3">
      <input type="text" placeholder="Name" v-model="name" class="w-full border p-2 rounded" required>
      <input type="text" placeholder="City" v-model="city" class="w-full border p-2 rounded" required>
      <button type="submit" class="w-full bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600 rounded-lg">
        Add Student
      </button>
    </form>
  </div>
</template>

<script>
export default {
  name: "AddStudentForm",
  data() {
    return {
      name: "",
      city: ""
    }
  },
  methods: {
    submitStudent() {
      if (this.name && this.city) {
        this.$emit("student-added", { name: this.name, city: this.city })
        this.name = ""
        this.city = ""
      }
    }
  }
}
</script>