<template>
  <div id="app">
    <h1>IronContacts</h1>

    <div class="actions">
      <button @click="addRandomContact">Add Random Contact</button>
      <button @click="sortByPopularity">Sort by popularity</button>
      <button @click="sortByName">Sort by name</button>
    </div>

    <table>
      <thead>
        <tr>
          <th>Picture</th>
          <th>Name</th>
          <th>Popularity</th>
          <th>Won an Oscar</th>
          <th>Won an Emmy</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="contact in contacts" :key="contact.id">
          <td>
            <img :src="contact.pictureUrl" :alt="contact.name" width="80" />
          </td>
          <td>{{ contact.name }}</td>
          <td>{{ contact.popularity.toFixed(2) }}</td>
          <td>{{ contact.wonOscar ? '🏆' : '' }}</td>
          <td>{{ contact.wonEmmy ? '🏆' : '' }}</td>
          <td>
            <button @click="deleteContact(contact.id)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import contactsData from './contacts.json';

const contacts = ref(contactsData.slice(0, 5));

const addRandomContact = () => {
  const remainingContacts = contactsData.filter(
    (contact) => !contacts.value.some((existing) => existing.id === contact.id)
  );

  if (remainingContacts.length === 0) return;

  const randomIndex = Math.floor(Math.random() * remainingContacts.length);
  contacts.value.push(remainingContacts[randomIndex]);
};

const sortByPopularity = () => {
  contacts.value.sort((a, b) => b.popularity - a.popularity);
};

const sortByName = () => {
  contacts.value.sort((a, b) => a.name.localeCompare(b.name));
};

// Eliminar contacto filtrando por su id
const deleteContact = (contactId) => {
  contacts.value = contacts.value.filter((contact) => contact.id !== contactId);
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  text-align: center;
  margin-top: 40px;
}

.actions {
  display: flex;
  justify-content: center;
  gap: 12px;
  margin-bottom: 20px;
}

button {
  padding: 10px 16px;
  cursor: pointer;
}

table {
  margin: 0 auto;
  border-collapse: collapse;
}

th, td {
  padding: 12px 20px;
}
</style>
