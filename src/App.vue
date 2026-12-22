<script setup>
import { computed, ref } from 'vue'
import allContacts from './contacts.json'

const contacts = ref(allContacts.slice(0, 5))

const remaining = computed(() => {
  const visibleIds = new Set(contacts.value.map(contact => contact.id))
  return allContacts.filter(contact => !visibleIds.has(contact.id))
})

function addRandomContact() {
  if (!remaining.value.length) return
  const index = Math.floor(Math.random() * remaining.value.length)
  contacts.value.push(remaining.value[index])
}

function sortByName() {
  contacts.value.sort((a, b) => a.name.localeCompare(b.name))
}

function sortByPopularity() {
  contacts.value.sort((a, b) => b.popularity - a.popularity)
}

function deleteContact(id) {
  contacts.value = contacts.value.filter(contact => contact.id !== id)
}
</script>

<template>
  <main>
    <header>
      <h1>Iron<span>Contacts</span></h1>
      <strong aria-live="polite">{{ contacts.length }} / {{ allContacts.length }} contacts</strong>
    </header>

    <div class="toolbar">
      <button class="add" :disabled="!remaining.length" @click="addRandomContact">
        Add Random Contact
      </button>
      <button @click="sortByName">Sort by Name</button>
      <button @click="sortByPopularity">Sort by Popularity</button>
    </div>

    <div class="directory">
      <table aria-label="Film contacts">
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
              <img :src="contact.pictureUrl" :alt="contact.name" />
            </td>
            <th scope="row">{{ contact.name }}</th>
            <td>{{ contact.popularity.toFixed(2) }}</td>
            <td><span v-if="contact.wonOscar" role="img" aria-label="Oscar winner">&#127942;</span></td>
            <td><span v-if="contact.wonEmmy" role="img" aria-label="Emmy winner">&#127942;</span></td>
            <td>
              <button class="delete" :aria-label="'Delete ' + contact.name" @click="deleteContact(contact.id)">
                Delete
              </button>
            </td>
          </tr>
          <tr v-if="!contacts.length">
            <td colspan="6">No contacts yet. Add a random contact to get started.</td>
          </tr>
        </tbody>
      </table>
    </div>
  </main>
</template>

<style>
body {
  margin: 0;
  background: #10131d;
  color: #f7f7ff;
  font: 16px/1.5 system-ui, sans-serif;
}
main { width: min(94%, 1000px); margin: 5vh auto; }
header, .toolbar { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; }
header { justify-content: space-between; }
h1 { margin: 0; font-size: clamp(2rem, 6vw, 3.5rem); letter-spacing: -0.05em; }
h1 span { color: #ffcd67; }
strong, thead { color: #c3ccdf; font-size: 0.88rem; }
.toolbar { margin: 24px 0; }
button {
  background: #252c40;
  color: inherit;
  border: 1px solid #414a61;
  border-radius: 9px;
  padding: 11px 16px;
  font: 600 0.9rem system-ui;
  cursor: pointer;
}
button:hover:enabled { filter: brightness(1.25); }
button:disabled { opacity: 0.5; cursor: default; }
.add { background: #ffcd67; color: #191724; border-color: transparent; margin-right: auto; }
.delete { background: #39232f; color: #ffafba; border-color: #673543; padding: 8px 14px; }
.directory { overflow-x: auto; border: 1px solid #343b50; border-radius: 16px; }
table { width: 100%; border-collapse: collapse; background: #191e2d; text-align: center; }
thead { background: #252c40; }
th, td { padding: 14px; white-space: nowrap; font-variant-numeric: tabular-nums; }
th:nth-child(2) { text-align: left; }
tbody tr { border-top: 1px solid #343b50; }
tbody tr:hover { background: #202739; }
img { display: block; width: 56px; height: 70px; margin: auto; object-fit: cover; border-radius: 8px; }
[role="img"] { font-size: 1.4rem; }
</style>
