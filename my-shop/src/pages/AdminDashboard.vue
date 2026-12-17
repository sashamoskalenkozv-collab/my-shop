<template>
  <div class="dashboard">
    <header class="header">
      <router-link to="/admin/products" class="brand" aria-label="На головну">
        <span class="brand-mark">M</span>
        <span class="brand-name">My Shop</span>
      </router-link>

      <nav>
      <router-link to="/admin/products" active-class="active-link">Головна</router-link>
      <router-link to="/admin/reviews" active-class="active-link">Відгуки</router-link>
      <router-link to="/login" active-class="active-link">Особистий кабінет</router-link>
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
  flex: 1;
  background: transparent;
}

.header {
  position: sticky;
  top: 0;
  z-index: 20;
  height: 76px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 5%;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  background: rgba(20, 20, 20, 0.96);
  backdrop-filter: blur(14px);
  color: #fff;
  box-shadow: 0 8px 30px rgba(20, 20, 20, 0.16);
}

.brand {
  display: flex;
  align-items: center;
  gap: 11px;
  color: #fff;
  font-size: 20px;
  font-weight: 800;
  text-decoration: none;
}

.brand-mark {
  display: grid;
  width: 42px;
  height: 42px;
  place-items: center;
  border-radius: 13px;
  background: linear-gradient(135deg, #ef4444, #991b1b);
  box-shadow: 0 8px 20px rgba(185, 28, 28, 0.32);
}

.navigation {
  display: flex;
  gap: 8px;
}

.nav-link {
  padding: 10px 15px;
  border-radius: 10px;
  color: #d4d4d4;
  font-weight: 700;
  text-decoration: none;
  transition: 0.2s ease;
}

.nav-link:hover {
  color: #fff;
  background: rgba(255, 255, 255, 0.08);
}

.nav-link.router-link-active {
  background: #b91c1c;
  color: #fff;
  box-shadow: 0 8px 18px rgba(185, 28, 28, 0.28);
}

.dashboard-content {
  width: min(1180px, calc(100% - 32px));
  margin: 0 auto;
  padding: 34px 0 48px;
}

@media (max-width: 600px) {
  .header {
    height: auto;
    min-height: 68px;
    padding: 10px 16px;
  }

  .brand-name {
    display: none;
  }

  .navigation {
    gap: 4px;
  }

  .nav-link {
    padding: 9px 11px;
    font-size: 14px;
  }

  .dashboard-content {
    width: min(100% - 24px, 1180px);
    padding-top: 24px;
  }
}
</style>
