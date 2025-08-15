<template>
  <v-container>
    <v-card>
      <v-card-title>User Profile</v-card-title>
      <v-card-text>
        <VerticalTable :headers="profileHeaders" v-model:values="userData" />
      </v-card-text>
    </v-card>
  </v-container>
</template>

<script setup>
import { ref } from 'vue';
import VerticalTable from '~/components/VerticalTable.vue';

const profileHeaders = ref([
  { title: 'Name', key: 'name', type: 'text' },
  { title: 'Email', key: 'email', type: 'text' },
  { title: 'Subscribed to Newsletter', key: 'isSubscribed', type: 'boolean' },
  { title: 'Date of Birth', key: 'dob', type: 'datepicker' },
]);

const userData = ref({
  name: 'Test Name',
  email: 'test@email.com',
  isSubscribed: true,
  dob: '1990-05-15',
});
</script>