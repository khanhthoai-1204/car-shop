<script setup>
import { ref, onMounted } from 'vue'
const API = "http://localhost:5000/api/products"
const products = ref([])
const form = ref({ code:'', name:'', price:'' })

const load = async () => {
  const res = await fetch(API)
  products.value = await res.json()
}

const add = async () => {
  await fetch(API, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(form.value)
  })
  form.value = { code:'', name:'', price:'' }
  load()
}

const del = async (id) => {
  await fetch(`${API}/${id}`, { method: 'DELETE' })
  load()
}

onMounted(load)
</script>

<template>
  <h1>🚗 Car Shop</h1>
  <input v-model="form.code" placeholder="Code"/>
  <input v-model="form.name" placeholder="Name"/>
  <input v-model="form.price" placeholder="Price"/>
  <button @click="add">Add</button>

  <div v-for="p in products" :key="p.id">
    <h3>{{p.name}} ({{p.code}})</h3>
    <p>{{p.price}}</p>
    <button @click="del(p.id)">Delete</button>
  </div>
</template>
