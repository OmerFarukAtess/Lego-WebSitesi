<template>
  <div class="tracking-box">
    <h3 class="box-title">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="box-icon"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"></path><polyline points="3.27 6.96 12 12.01 20.73 6.96"></polyline><line x1="12" y1="22.08" x2="12" y2="12"></line></svg>
      SİPARİŞ TAKİP
    </h3>
    
    <div class="search-group">
      <input type="text" placeholder="Sipariş Numarası :" class="tracking-input" />
      <button class="search-btn">ARA</button>
    </div>
  </div>
</template>

<style scoped>
.tracking-box {
  background-color: #F2F2F2; 
  padding: 25px;
  border-radius: 6px;
  margin-bottom: 20px;
}

.box-title {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 16px;
  font-weight: bold;
  margin-bottom: 15px;
  color: #000;
}

.search-group {
  display: flex;
  height: 40px;
}

.tracking-input {
  flex: 1;
  border: 1px solid #ccc;
  border-right: none;
  padding: 0 15px;
  font-size: 14px;
  outline: none;
  border-top-left-radius: 4px;
  border-bottom-left-radius: 4px;
}

.search-btn {
  background-color: #1F1532;
  color: #fff;
  border: none;
  padding: 0 25px;
  font-weight: bold;
  font-size: 13px;
  cursor: pointer;
  border-top-right-radius: 4px;
  border-bottom-right-radius: 4px;
}
</style>