<template>
  <div class="bg-black shadow rounded p-4">
    <div class="flex justify-between items-center mb-4">
      <h2 class="text-xl font-bold">Students</h2>
      <button @click="$emit('show-form')"
              class="bg-blue-900 text-white px-4 py-2 rounded hover:bg-blue-600">
        Add Student
      </button>
    </div>

    <table class="min-w-full bg-white border rounded shadow">
      <thead>
        <tr class="bg-gray-200 text-center">
          <th class="border px-4 py-2">ID</th>
          <th class="border px-4 py-2">Name</th>
          <th class="border px-4 py-2">City</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="student in students" :key="student.id" class="text-center">
          <td class="border px-4 py-2">{{ student.id }}</td>
          <td class="border px-4 py-2">{{ student.name }}</td>
          <td class="border px-4 py-2">{{ student.city }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  name: "StudentTable",
  props: {
    students: Array
  }
}
</script>