<template>
  <aside class="dashboard-sidebar">
    
    <div class="profile-header">
      <div class="avatar-circle">
        <svg width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="#ccc" stroke-width="1.5"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>
      </div>
      
      <h3 class="user-name">Ömer Faruk Ateş</h3>
      <p class="user-email">farukordu0@gmail.com</p>
      
      <button class="account-btn">
        <span class="hamburger">☰</span> Hesabım
      </button>
    </div>

    <nav class="sidebar-menu">
      <ul>
        <li class="menu-item active">
          <div class="icon-bg">
            <img :src="personIcon" class="menu-icon" />
          </div>
          <span>KİŞİSEL BİLGİLERİM</span>
        </li>
        
        <li class="menu-item">
          <div class="msg-wrapper">
             <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path><polyline points="22,6 12,13 2,6"></polyline></svg>
             <span class="badge">0</span>
          </div>
          <span>MESAJLARIM</span>
        </li>
        
        <li class="menu-item logout">
          <img :src="logoutIcon" class="menu-icon" />
          <span>ÇIKIŞ</span>
        </li>
      </ul>
    </nav>
  </aside>
</template>

<script setup>
import personIcon from '@/assets/person-icon.png'
import logoutIcon from '@/assets/logout-icon.png'
</script>

<style scoped>
.dashboard-sidebar {
  width: 210px;
  background: #fff;
  border: 1px solid #eee;
  border-radius: 6px;
  flex-shrink: 0;
}

.profile-header {
  position: relative; 
  background-color: #F2F2F2;
  padding: 30px 20px 40px 20px; 
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;

}

.avatar-circle {
  width: 80px;
  height: 80px;
  background: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 4px solid #fff;
  box-shadow: 0 2px 5px rgba(0,0,0,0.05);
  margin-bottom: 15px;
}

.user-name {
  font-size: 16px;
  font-weight: bold;
  color: #333;
  margin-bottom: 5px;
}

.user-email {
  font-size: 13px;
  color: #E35205;
  margin-bottom: 0;
}


.account-btn {
  position: absolute; /* Akıştan çıkar */
  bottom: 0;          /* Header'ın en altına yapış */
  left: 50%;          /* Ortala */
  transform: translate(-50%, 50%); /* X ekseninde ortala, Y ekseninde %50 aşağı kaydır */
  
  background: #fff;
  border: 1px solid #ddd;
  padding: 8px 25px;
  border-radius: 4px;
  font-size: 13px;
  font-weight: bold;
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  z-index: 10; /* Menünün üstünde dursun */
  box-shadow: 0 2px 4px rgba(0,0,0,0.05); /* Hafif gölge */
}

.sidebar-menu {
  /* Butonun yarısı buraya taştığı için üstten boşluk bırakıyoruz */
  padding-top: 30px; 
}

.sidebar-menu ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.menu-item {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 10px 20px;
  border-bottom: 1px solid #f9f9f9;
  font-size: 13px;
  font-weight: bold;
  color: #000;
  cursor: pointer;
  transition: background 0.2s;
  min-height: 60px;
}

.menu-item:hover { background: #f9f9f9; }
.menu-item.active { background: #fff; }

/* İkon Arka Planı */
.icon-bg {
  width: 36px;
  height: 36px;
  background-color: #F2F2F2;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.menu-icon {
  width: 18px;
  height: 18px;
  object-fit: contain;
}

.msg-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
}

.badge {
  position: absolute;
  top: -5px;
  right: -5px;
  background: #00c853;
  color: white;
  font-size: 10px;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #fff;
}

.logout {
  margin-top: 10px;
  border-top: 1px solid #eee;
  justify-content: center;
}
</style>