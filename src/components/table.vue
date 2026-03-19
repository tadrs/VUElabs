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
          <th class="border px-4 py-2">Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="student in students" :key="student.id" class="text-center">
          <td class="border px-4 py-2">{{ student.id }}</td>
          <td class="border px-4 py-2">{{ student.name }}</td>
          <td class="border px-4 py-2">{{ student.city }}</td>
          <td class="border px-4 py-2 space-x-2">
            <button
              @click="$emit('edit-student', student)"
              class="bg-yellow-400 text-white px-3 py-1 rounded hover:bg-yellow-500 text-sm"
            >
              Edit
            </button>
            <button
              @click="$emit('delete-student', student.id)"
              class="bg-red-500 text-white px-3 py-1 rounded hover:bg-red-600 text-sm"
            >
              Delete
            </button>
          </td>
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
  },
  emits: ['show-form', 'edit-student', 'delete-student']
}
</script>