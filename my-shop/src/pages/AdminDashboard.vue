<template>
  <div class="dashboard">
    <header class="header">
      <div class="brand">
        <span class="brand-mark">M</span>
        <span>My Shop</span>
      </div>

      <nav class="navigation" aria-label="Адміністрування">
        <router-link to="/admin/products" class="nav-link">
          Головна
        </router-link>
        <router-link to="/admin/reviews" class="nav-link">
          Відгуки
        </router-link>
      </nav>
    </header>

    <main class="dashboard-content">
      <router-view />
    </main>
  </div>
</template>

<script>
export default {
  name: 'AdminDashboard',
}
</script>

<style scoped>
.dashboard {
  min-height: calc(100vh - 81px);
  background: #f4f7fb;
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 72px;
  padding: 0 32px;
  box-sizing: border-box;
  background: #172033;
  color: white;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 20px;
  font-weight: 700;
}

.brand-mark {
  display: grid;
  width: 38px;
  height: 38px;
  place-items: center;
  border-radius: 10px;
  background: #6c63ff;
}

.navigation {
  display: flex;
  align-items: center;
  gap: 8px;
}

.nav-link {
  padding: 10px 16px;
  border-radius: 8px;
  color: #cbd5e1;
  text-decoration: none;
  transition: 0.2s ease;
}

.nav-link:hover,
.nav-link.router-link-active {
  background: #6c63ff;
  color: white;
}

.dashboard-content {
  padding: 32px;
  box-sizing: border-box;
}

@media (max-width: 700px) {
  .header {
    height: auto;
    padding: 12px;
  }

  .dashboard-content {
    padding: 20px 12px;
  }
}
</style>
