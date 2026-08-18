<script setup>
import { ref } from 'vue';

const field = ref('Form Element');
const participantName = ref('Text Input');
const studentID = ref('Text Input');
const email = ref('Email Input');
const event = ref('Select Dropdown');
const attendanceType = ref('Radio Button');
const confirmation = ref('Checkbox');
const purpose = ref('Textarea');

</script>

<template>
    <h2>COllEGE EVENT REGISTRATION</h2>

    <form @submit.prevent="submit">
        <input v-model="field" type="text" placeholder="Field" />
        <input v-model="participantName" type="text" placeholder="Participant Name" />
        <input v-model="studentID" type="text" placeholder="Student ID" />
        <input v-model="email" type="text" placeholder="Email" />
        <input v-model="event" type="text" placeholder="Event" />
        <input v-model="attendanceType" type="text" placeholder="Attendance type" />
        <input v-model="confirmation" type="text" placeholder="Confirmation" />
        <input v-model="purpose" type="text" placeholder="Purpose" />

    
        
    </form>
</template>