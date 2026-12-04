<template>
  <div class="stock-container">
    <div class="stock-header">
      <div class="stock-title-group">
        <h2>Insumos con Stock Bajo</h2>
        <span class="stock-warning">⚠️ Atención</span>
      </div>
      <button type="button" class="view-inventory-btn" @click="router.push('/inventario')">
        <span>Ver inventario</span>
        <svg viewBox="0 0 20 20" fill="currentColor" class="arrow-icon" aria-hidden="true">
          <path
            fill-rule="evenodd"
            d="M3 10a.75.75 0 01.75-.75h10.638L10.23 5.29a.75.75 0 111.04-1.08l5.5 5.25a.75.75 0 010 1.08l-5.5 5.25a.75.75 0 11-1.04-1.08l4.158-3.96H3.75A.75.75 0 013 10z"
            clip-rule="evenodd"
          />
        </svg>
      </button>
    </div>
    <div v-if="insumos.length === 0" class="empty-state">
      <p>✅ Todos los insumos tienen stock suficiente</p>
    </div>
    <div v-else class="stock-list">
      <div v-for="insumo in insumos" :key="insumo.nombre" class="stock-item">
        <div class="stock-info">
          <p class="stock-name">{{ insumo.nombre }}</p>
          <p class="stock-detail">
            Quedan <strong>{{ insumo.cantidad }}</strong> {{ insumo.unidad }}
          </p>
        </div>
        <div class="stock-bar-container">
          <div
            class="stock-bar"
            :style="{
              width: Math.min(100, Math.max(0, insumo.porcentaje)) + '%',
              background: insumo.porcentaje < 20 ? '#ef4444' : '#f59e0b',
            }"
          ></div>
        </div>
        <p class="stock-min">Mínimo: {{ insumo.minimo }}</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router'

interface InsumoStock {
  nombre: string
  cantidad: number
  unidad: string
  minimo: number
  porcentaje: number
}

defineProps<{
  insumos: InsumoStock[]
}>()

const router = useRouter()
</script>

<style scoped>
.stock-container {
  background: var(--bg-card);
  border: 1px solid var(--border-light);
  padding: 24px;
  border-radius: 18px;
  box-shadow: var(--shadow-card);
  margin-top: 30px;
  transition: background-color 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
}

.stock-container:hover {
  box-shadow: var(--shadow-lg);
}

.stock-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 20px;
}

.stock-title-group {
  display: flex;
  align-items: center;
  gap: 12px;
}

.view-inventory-btn {
  background: var(--bg-page);
  border: 1px solid var(--border-light);
  color: var(--primary-purple);
  cursor: pointer;
  font-size: 13px;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 7px 14px;
  border-radius: 9999px;
  transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}

.view-inventory-btn:hover {
  background-color: var(--primary-purple);
  border-color: var(--primary-purple);
  color: #ffffff;
  transform: translateY(-1px);
  box-shadow: 0 6px 14px rgba(79, 70, 229, 0.25);
}

.view-inventory-btn .arrow-icon {
  width: 16px;
  height: 16px;
  transition: transform 0.2s ease;
}

.view-inventory-btn:hover .arrow-icon {
  transform: translateX(3px);
}

.stock-header h2 {
  color: var(--text-main);
  font-size: 1.15rem;
  font-weight: 700;
  margin: 0;
  transition: color 0.3s ease;
}

.stock-warning {
  background: rgba(245, 158, 11, 0.14);
  color: #d97706;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600;
}

:global(html.dark .stock-warning) {
  color: #fbbf24;
}

.empty-state {
  text-align: center;
  padding: 20px;
  color: #10b981;
  font-weight: 500;
}

.stock-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.stock-item {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 12px 0;
  border-bottom: 1px solid var(--border-light);
  transition: border-color 0.3s ease;
}

.stock-item:last-child {
  border-bottom: none;
}

.stock-info {
  flex: 1;
}

.stock-name {
  font-weight: 600;
  color: var(--text-main);
  margin: 0;
  font-size: 14px;
  transition: color 0.3s ease;
}

.stock-detail {
  margin: 3px 0 0 0;
  font-size: 13px;
  color: var(--text-muted);
  transition: color 0.3s ease;
}

.stock-detail strong {
  color: var(--text-main);
}

.stock-bar-container {
  flex: 2;
  height: 8px;
  background: var(--bg-disabled);
  border-radius: 4px;
  overflow: hidden;
  transition: background-color 0.3s ease;
}

.stock-bar {
  height: 100%;
  border-radius: 4px;
  transition: width 0.3s ease;
}

.stock-min {
  font-size: 12px;
  color: var(--text-muted);
  margin: 0;
  min-width: 80px;
  text-align: right;
  transition: color 0.3s ease;
}
</style>