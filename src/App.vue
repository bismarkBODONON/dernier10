<script setup>
// ============================================
// IMPORTS
// ============================================
import { ref, computed } from 'vue'

// ============================================
// DONNÉES EN LOCAL
// ============================================
const users = ref([
  { 
    id: 1, 
    name: 'Leanne Graham', 
    email: 'leanne@example.com',
    address: { city: 'Paris' },
    company: { name: 'Romaguera-Crona' }
  },
  { 
    id: 2, 
    name: 'Ervin Howell', 
    email: 'ervin@example.com',
    address: { city: 'Lyon' },
    company: { name: 'Deckow-Crist' }
  },
  { 
    id: 3, 
    name: 'Clementine Bauch', 
    email: 'clementine@example.com',
    address: { city: 'Paris' },
    company: { name: 'Romaguera-Jacobson' }
  },
  { 
    id: 4, 
    name: 'Patricia Lebsack', 
    email: 'patricia@example.com',
    address: { city: 'Marseille' },
    company: { name: 'Robel-Corkery' }
  },
  { 
    id: 5, 
    name: 'Chelsey Dietrich', 
    email: 'chelsey@example.com',
    address: { city: 'Lyon' },
    company: { name: 'Keebler LLC' }
  },
  { 
    id: 6, 
    name: 'Mrs. Dennis Schulist', 
    email: 'dennis@example.com',
    address: { city: 'Paris' },
    company: { name: 'Considine-Lockman' }
  },
  { 
    id: 7, 
    name: 'Kurtis Weissnat', 
    email: 'kurtis@example.com',
    address: { city: 'Bordeaux' },
    company: { name: 'Johns Group' }
  },
  { 
    id: 8, 
    name: 'Nicholas Runolfsdottir', 
    email: 'nicholas@example.com',
    address: { city: 'Lyon' },
    company: { name: 'Abernathy Group' }
  },
  { 
    id: 9, 
    name: 'Glenna Reichert', 
    email: 'glenna@example.com',
    address: { city: 'Marseille' },
    company: { name: 'Yost and Sons' }
  },
  { 
    id: 10, 
    name: 'Clement DuBuque', 
    email: 'clement@example.com',
    address: { city: 'Bordeaux' },
    company: { name: 'Hoeger LLC' }
  }
])

const loading = ref(false)
const selectedCity = ref('all')
const searchQuery = ref('')

// ============================================
// CALCULS
// ============================================
const cities = computed(() => {
  const cityList = users.value.map(user => user.address.city)
  return [...new Set(cityList)].sort()
})

const filteredUsers = computed(() => {
  let result = users.value

  if (selectedCity.value !== 'all') {
    result = result.filter(user => user.address.city === selectedCity.value)
  }

  if (searchQuery.value.trim()) {
    const q = searchQuery.value.toLowerCase().trim()
    result = result.filter(user => 
      user.name.toLowerCase().includes(q) ||
      user.email.toLowerCase().includes(q)
    )
  }

  return result
})

const stats = computed(() => {
  return {
    total: filteredUsers.value.length,
    cities: cities.value.length,
    companies: new Set(filteredUsers.value.map(u => u.company.name)).size
  }
})

// ============================================
// FONCTIONS
// ============================================
const getInitials = (name) => {
  return name.split(' ').map(w => w[0]).join('').toUpperCase().slice(0, 2)
}

const resetFilters = () => {
  selectedCity.value = 'all'
  searchQuery.value = ''
}
</script>

<template>
  <div class="app">
    
    <!-- HEADER -->
    <header class="header">
      <h1>Tableau de Bord</h1>
      <p>{{ users.length }} utilisateurs</p>
    </header>

    <!-- CHARGEMENT -->
    <div v-if="loading" class="loading">
      <div class="spinner"></div>
    </div>

    <!-- CONTENU -->
    <div v-else>
      
      <!-- FILTRES -->
      <div class="filters">
        <div class="filter-group">
          <label>Ville</label>
          <select v-model="selectedCity" class="select-custom">
            <option value="all">Toutes les villes</option>
            <option v-for="city in cities" :key="city" :value="city">
              {{ city }}
            </option>
          </select>
        </div>

        <div class="filter-group">
          <label>Recherche</label>
          <input 
            type="text" 
            v-model="searchQuery" 
            placeholder="Nom ou email..."
            class="input-custom"
          />
        </div>

        <button @click="resetFilters" class="btn-reset">
          Réinitialiser
        </button>
      </div>

      <!-- STATISTIQUES -->
      <div class="stats">
        <div class="stat-card">
          <span class="stat-number">{{ stats.total }}</span>
          <span class="stat-label">Utilisateurs</span>
        </div>
        <div class="stat-card">
          <span class="stat-number">{{ stats.cities }}</span>
          <span class="stat-label">Villes</span>
        </div>
        <div class="stat-card">
          <span class="stat-number">{{ stats.companies }}</span>
          <span class="stat-label">Entreprises</span>
        </div>
      </div>

      <!-- TABLEAU -->
      <div class="table-container">
        <h2>Liste des utilisateurs</h2>
        
        <table>
          <thead>
            <tr>
              <th>Nom</th>
              <th>Email</th>
              <th>Ville</th>
              <th>Entreprise</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="filteredUsers.length === 0">
              <td colspan="4" class="empty">Aucun résultat</td>
            </tr>
            <tr v-for="user in filteredUsers" :key="user.id">
              <td>
                <span class="avatar">{{ getInitials(user.name) }}</span>
                {{ user.name }}
              </td>
              <td>{{ user.email }}</td>
              <td>{{ user.address.city }}</td>
              <td>{{ user.company.name }}</td>
            </tr>
          </tbody>
        </table>
      </div>

    </div>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #f5f5f5;
}

.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

/* HEADER */
.header {
  background: #2c3e50;
  color: white;
  padding: 20px 30px;
  border-radius: 8px;
  margin-bottom: 20px;
}

.header h1 {
  font-size: 24px;
}

.header p {
  color: #bdc3c7;
  font-size: 14px;
  margin-top: 5px;
}

/* LOADING */
.loading {
  text-align: center;
  padding: 50px;
}

.spinner {
  display: inline-block;
  width: 40px;
  height: 40px;
  border: 4px solid #ddd;
  border-top: 4px solid #3498db;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* FILTRES */
.filters {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  background: white;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 20px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.filter-group {
  display: flex;
  flex-direction: column;
  gap: 5px;
  flex: 1;
  min-width: 150px;
}

.filter-group label {
  font-size: 13px;
  font-weight: bold;
  color: #333;
}

.select-custom,
.input-custom {
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  background: white;
  color: #333;
  width: 100%;
}

.select-custom:focus,
.input-custom:focus {
  outline: none;
  border-color: #3498db;
  box-shadow: 0 0 0 2px rgba(52,152,219,0.2);
}

.btn-reset {
  padding: 10px 24px;
  background: #ecf0f1;
  border: 1px solid #ccc;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  align-self: flex-end;
  color: #333;
}

.btn-reset:hover {
  background: #d5dbdb;
}

/* STATISTIQUES */
.stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
  margin-bottom: 20px;
}

.stat-card {
  background: white;
  padding: 20px;
  border-radius: 8px;
  text-align: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.stat-number {
  display: block;
  font-size: 30px;
  font-weight: bold;
  color: #2c3e50;
}

.stat-label {
  display: block;
  font-size: 14px;
  color: #7f8c8d;
  margin-top: 5px;
}

/* TABLEAU */
.table-container {
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.table-container h2 {
  font-size: 18px;
  margin-bottom: 15px;
  color: #2c3e50;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: #f8f9fa;
}

th {
  text-align: left;
  padding: 12px 15px;
  font-size: 13px;
  font-weight: bold;
  color: #555;
  border-bottom: 2px solid #ddd;
}

td {
  padding: 12px 15px;
  border-bottom: 1px solid #eee;
}

tr:hover td {
  background: #f8f9fa;
}

.avatar {
  display: inline-block;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background: #3498db;
  color: white;
  text-align: center;
  line-height: 30px;
  font-size: 12px;
  font-weight: bold;
  margin-right: 10px;
}

.empty {
  text-align: center;
  color: #95a5a6;
  padding: 30px !important;
}

/* RESPONSIVE */
@media (max-width: 768px) {
  .filters {
    flex-direction: column;
  }
  
  .filter-group {
    min-width: unset;
  }
  
  .btn-reset {
    width: 100%;
  }
  
  .stats {
    grid-template-columns: 1fr;
  }
  
  table {
    font-size: 13px;
  }
  
  th, td {
    padding: 8px 10px;
  }
}
</style>