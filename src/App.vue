<template>
  <div class="app">
    <header class="header">
      <div class="header-content">
        <div class="logo">
          <svg class="logo-icon" viewBox="0 0 40 40" xmlns="http://www.w3.org/2000/svg">
            <rect x="8" y="12" width="24" height="20" rx="2" fill="none" stroke="url(#gradient)" stroke-width="2.5"/>
            <path d="M 20 12 L 20 8 L 14 8 L 14 12" fill="none" stroke="url(#gradient)" stroke-width="2.5" stroke-linecap="round"/>
            <circle cx="20" cy="22" r="3" fill="url(#gradient)"/>
            <path d="M 12 18 L 16 18 M 24 18 L 28 18 M 12 26 L 16 26 M 24 26 L 28 26" stroke="url(#gradient)" stroke-width="2" stroke-linecap="round"/>
            <defs>
              <linearGradient id="gradient" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" style="stop-color:#667eea;stop-opacity:1" />
                <stop offset="100%" style="stop-color:#06b6d4;stop-opacity:1" />
              </linearGradient>
            </defs>
          </svg>
          <h1>NEXHOME</h1>
        </div>
        <div class="header-actions">
          <input type="text" v-model="searchQuery" placeholder="Search products..." class="search-input">
          <a href="https://wa.me/7306907602" target="_blank" class="whatsapp-btn">WhatsApp</a>
        </div>
      </div>
    </header>

    <div class="hero">
      <h2>Tomorrow's Home, Today</h2>
      <p>Smart appliances for modern living</p>
      <p class="brand-tag">A Mobile Hub Brand</p>
      <div class="features">
        <div class="feature">
          <span class="feature-icon">✓</span>
          <span>Free Delivery</span>
        </div>
        <div class="feature">
          <span class="feature-icon">✓</span>
          <span>1 Year Warranty</span>
        </div>
        <div class="feature">
          <span class="feature-icon">✓</span>
          <span>Easy Returns</span>
        </div>
      </div>
    </div>

    <div class="container">
      <aside class="filters" :class="{ active: showFilters }">
        <div class="filters-header">
          <h3>Filters</h3>
          <button class="close-filters" @click="showFilters = false">✕</button>
        </div>

        <div class="filter-section">
          <h4>Category</h4>
          <label v-for="cat in categories" :key="cat" class="filter-item">
            <input type="checkbox" :value="cat" v-model="selectedCategories">
            <span>{{ cat }}</span>
          </label>
        </div>

        <div class="filter-section">
          <h4>Brand</h4>
          <label v-for="brand in brands" :key="brand" class="filter-item">
            <input type="checkbox" :value="brand" v-model="selectedBrands">
            <span>{{ brand }}</span>
          </label>
        </div>

        <div class="filter-section">
          <h4>Price Range</h4>
          <div class="price-inputs">
            <input type="number" v-model.number="priceFrom" placeholder="Min">
            <input type="number" v-model.number="priceTo" placeholder="Max">
          </div>
        </div>

        <button class="clear-btn" @click="clearFilters" v-if="hasActiveFilters">
          Clear All
        </button>
      </aside>

      <main class="products">
        <div class="products-header">
          <h2>{{ filteredProducts.length }} <span>Products</span></h2>
          <select v-model="sortBy" class="sort-select">
            <option value="">Sort By</option>
            <option value="price-low">Price: Low to High</option>
            <option value="price-high">Price: High to Low</option>
            <option value="rating">Highest Rated</option>
          </select>
        </div>
        
        <div class="product-grid">
          <div v-for="product in filteredProducts" :key="product.id" class="product-card">
            <div class="product-image">
              <img :src="product.image" :alt="product.name">
              <span class="badge">{{ product.brand }}</span>
              <span class="discount-badge" v-if="product.discount">{{ product.discount }}% OFF</span>
              <span class="new-badge" v-if="product.isNew">NEW</span>
            </div>
            <div class="product-info">
              <h3>{{ product.name }}</h3>
              <p class="category">{{ product.category }}</p>
              <div class="rating" v-if="product.rating">
                <span class="stars">{{ '★'.repeat(Math.floor(product.rating)) }}{{ product.rating % 1 ? '☆' : '' }}</span>
                <span class="rating-text">({{ product.rating }})</span>
              </div>
              <p class="stock-status" v-if="product.stock <= 5">⚠️ Only {{ product.stock }} left!</p>
              <div class="product-footer">
                <div class="price-section">
                  <p class="price">₹{{ product.price.toLocaleString() }}</p>
                  <p class="original-price" v-if="product.originalPrice">₹{{ product.originalPrice.toLocaleString() }}</p>
                </div>
                <button class="view-btn">View</button>
              </div>
            </div>
          </div>
        </div>

        <div v-if="filteredProducts.length === 0" class="no-results">
          <div class="no-results-icon">🔍</div>
          <h3>No products found</h3>
          <p>Try adjusting your filters</p>
        </div>
      </main>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import productsData from './data/products.json'

const products = ref(productsData)
const showFilters = ref(false)
const selectedCategories = ref([])
const selectedBrands = ref([])
const priceFrom = ref(null)
const priceTo = ref(null)
const searchQuery = ref('')
const sortBy = ref('')

const categories = computed(() => [...new Set(products.value.map(p => p.category))])
const brands = computed(() => [...new Set(products.value.map(p => p.brand))])

const filteredProducts = computed(() => {
  let filtered = products.value.filter(product => {
    const categoryMatch = selectedCategories.value.length === 0 || selectedCategories.value.includes(product.category)
    const brandMatch = selectedBrands.value.length === 0 || selectedBrands.value.includes(product.brand)
    const priceMatch = (!priceFrom.value || product.price >= priceFrom.value) && (!priceTo.value || product.price <= priceTo.value)
    const searchMatch = !searchQuery.value || product.name.toLowerCase().includes(searchQuery.value.toLowerCase()) || product.category.toLowerCase().includes(searchQuery.value.toLowerCase())
    return categoryMatch && brandMatch && priceMatch && searchMatch
  })

  if (sortBy.value === 'price-low') {
    filtered.sort((a, b) => a.price - b.price)
  } else if (sortBy.value === 'price-high') {
    filtered.sort((a, b) => b.price - a.price)
  } else if (sortBy.value === 'rating') {
    filtered.sort((a, b) => (b.rating || 0) - (a.rating || 0))
  }

  return filtered
})

const hasActiveFilters = computed(() => {
  return selectedCategories.value.length > 0 || selectedBrands.value.length > 0 || priceFrom.value || priceTo.value
})

const clearFilters = () => {
  selectedCategories.value = []
  selectedBrands.value = []
  priceFrom.value = null
  priceTo.value = null
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  background: linear-gradient(135deg, #f0f4ff 0%, #e0f7fa 100%);
}

.header {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.05);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 1rem 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 2rem;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex: 1;
  max-width: 600px;
}

.search-input {
  flex: 1;
  padding: 0.625rem 1rem;
  border: 2px solid #e2e8f0;
  border-radius: 50px;
  font-size: 0.9rem;
  transition: border-color 0.2s;
}

.search-input:focus {
  outline: none;
  border-color: #667eea;
}

.whatsapp-btn {
  background: #25d366;
  color: white;
  padding: 0.625rem 1.25rem;
  border-radius: 50px;
  text-decoration: none;
  font-size: 0.9rem;
  font-weight: 600;
  white-space: nowrap;
  transition: all 0.3s;
}

.whatsapp-btn:hover {
  background: #20ba5a;
  transform: scale(1.05);
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.logo-icon {
  width: 40px;
  height: 40px;
  flex-shrink: 0;
}

.logo h1 {
  font-size: 1.75rem;
  background: linear-gradient(135deg, #667eea 0%, #06b6d4 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 800;
  letter-spacing: 1px;
}

.filter-toggle {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border: none;
  color: white;
  padding: 0.75rem 1.25rem;
  border-radius: 50px;
  cursor: pointer;
  font-size: 1.25rem;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
  transition: all 0.3s;
}

.filter-toggle:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.hero {
  text-align: center;
  padding: 3rem 1.5rem;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.08) 0%, rgba(6, 182, 212, 0.08) 100%);
}

.hero h2 {
  font-size: 2.5rem;
  color: #2d3748;
  margin-bottom: 0.5rem;
  font-weight: 800;
}

.hero p {
  font-size: 1.25rem;
  color: #718096;
  margin-bottom: 0.5rem;
}

.brand-tag {
  font-size: 0.875rem;
  color: #a0aec0;
  font-weight: 500;
  margin-bottom: 2rem;
}

.features {
  display: flex;
  justify-content: center;
  gap: 3rem;
  flex-wrap: wrap;
}

.feature {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1rem;
  color: #4a5568;
  font-weight: 500;
}

.feature-icon {
  background: linear-gradient(135deg, #06b6d4 0%, #0891b2 100%);
  color: white;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.875rem;
  font-weight: bold;
}

.container {
  display: flex;
  gap: 2rem;
  padding: 2rem 1.5rem;
  max-width: 1400px;
  margin: 0 auto;
}

.filters {
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.06);
  width: 280px;
  flex-shrink: 0;
  height: fit-content;
  position: sticky;
  top: 100px;
}

.filters-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #e2e8f0;
}

.filters-header h3 {
  font-size: 1.1rem;
  color: #2d3748;
  font-weight: 600;
}

.close-filters {
  display: none;
  background: transparent;
  border: none;
  cursor: pointer;
  font-size: 1.5rem;
  color: #718096;
}

.filter-section {
  margin-bottom: 1.75rem;
}

.filter-section h4 {
  margin-bottom: 0.75rem;
  color: #4a5568;
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.filter-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
  cursor: pointer;
  font-size: 0.9rem;
  color: #4a5568;
}

.filter-item input[type="checkbox"] {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #667eea;
}

.filter-item:hover {
  color: #667eea;
}

.price-inputs {
  display: flex;
  gap: 0.5rem;
}

.price-inputs input {
  width: 100%;
  padding: 0.625rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  font-size: 0.875rem;
  transition: border-color 0.2s;
}

.price-inputs input:focus {
  outline: none;
  border-color: #667eea;
}

.clear-btn {
  width: 100%;
  padding: 0.625rem;
  background: linear-gradient(135deg, #667eea 0%, #06b6d4 100%);
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.875rem;
  font-weight: 500;
  transition: all 0.3s;
}

.clear-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}

.products {
  flex: 1;
}

.products-header h2 {
  color: #2d3748;
  font-size: 1.75rem;
  font-weight: 700;
}

.products-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.sort-select {
  padding: 0.625rem 1rem;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 0.9rem;
  cursor: pointer;
  background: white;
  transition: border-color 0.2s;
}

.sort-select:focus {
  outline: none;
  border-color: #667eea;
}

.products-header span {
  color: #a0aec0;
  font-weight: 400;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 2rem;
}

.product-card {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  transition: all 0.3s;
  cursor: pointer;
}

.product-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
}

.product-image {
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #f7fafc 0%, #edf2f7 100%);
}

.product-image img {
  width: 100%;
  height: 220px;
  object-fit: cover;
  transition: transform 0.3s;
}

.product-card:hover .product-image img {
  transform: scale(1.1);
}

.badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  padding: 0.375rem 0.875rem;
  border-radius: 50px;
  font-size: 0.75rem;
  font-weight: 700;
  background: linear-gradient(135deg, #667eea 0%, #06b6d4 100%);
  color: white;
  box-shadow: 0 2px 10px rgba(102, 126, 234, 0.3);
}

.discount-badge {
  position: absolute;
  top: 1rem;
  left: 1rem;
  background: #f56565;
  color: white;
  padding: 0.375rem 0.75rem;
  border-radius: 8px;
  font-size: 0.75rem;
  font-weight: 700;
  box-shadow: 0 2px 10px rgba(245, 101, 101, 0.3);
}

.new-badge {
  position: absolute;
  top: 3.5rem;
  left: 1rem;
  background: linear-gradient(135deg, #06b6d4 0%, #0891b2 100%);
  color: white;
  padding: 0.375rem 0.75rem;
  border-radius: 8px;
  font-size: 0.75rem;
  font-weight: 700;
  box-shadow: 0 2px 10px rgba(6, 182, 212, 0.3);
}

.product-info {
  padding: 1.25rem;
}

.product-info h3 {
  font-size: 1.1rem;
  margin-bottom: 0.5rem;
  color: #2d3748;
  font-weight: 600;
}

.category {
  color: #a0aec0;
  font-size: 0.875rem;
  margin-bottom: 0.75rem;
}

.rating {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.stars {
  color: #fbbf24;
  font-size: 0.875rem;
  letter-spacing: 2px;
}

.rating-text {
  color: #718096;
  font-size: 0.875rem;
}

.stock-status {
  color: #f56565;
  font-size: 0.875rem;
  font-weight: 600;
  margin-bottom: 0.75rem;
}

.product-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1rem;
}

.price-section {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.price {
  font-size: 1.5rem;
  font-weight: 800;
  background: linear-gradient(135deg, #667eea 0%, #06b6d4 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.original-price {
  font-size: 0.875rem;
  color: #a0aec0;
  text-decoration: line-through;
}

.view-btn {
  background: linear-gradient(135deg, #667eea 0%, #06b6d4 100%);
  color: white;
  border: none;
  padding: 0.5rem 1.25rem;
  border-radius: 50px;
  cursor: pointer;
  font-size: 0.875rem;
  font-weight: 600;
  transition: all 0.3s;
}

.view-btn:hover {
  transform: scale(1.05);
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.no-results {
  text-align: center;
  padding: 4rem 2rem;
  background: white;
  border-radius: 20px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.no-results-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.no-results h3 {
  color: #2d3748;
  margin-bottom: 0.5rem;
  font-size: 1.5rem;
}

.no-results p {
  color: #a0aec0;
}

@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    gap: 1rem;
  }

  .header-actions {
    width: 100%;
    max-width: 100%;
  }

  .hero h2 {
    font-size: 1.75rem;
  }

  .hero p {
    font-size: 1rem;
  }

  .container {
    flex-direction: column;
    padding: 1rem;
  }

  .filters {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    width: 100%;
    height: 100vh;
    z-index: 200;
    transform: translateX(-100%);
    transition: transform 0.3s;
    overflow-y: auto;
    border-radius: 0;
  }

  .filters.active {
    transform: translateX(0);
  }

  .close-filters {
    display: block;
  }

  .product-grid {
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 1rem;
  }

  .product-image img {
    height: 160px;
  }

  .logo h1 {
    font-size: 1.5rem;
  }
}
</style>
