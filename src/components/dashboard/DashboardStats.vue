<template>
  <div class="stats-grid">
    <div
      v-for="stat in stats"
      :key="stat.label"
      class="stat-card"
      :style="{ '--stat-accent': stat.color }"
    >
      <div class="stat-icon" :style="{ background: stat.color }">
        <span>{{ stat.icon }}</span>
      </div>
      <div class="stat-content">
        <h3>{{ stat.label }}</h3>
        <p class="stat-number">{{ stat.value }}</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
interface StatItem {
  label: string
  value: number | string
  icon: string
  color: string
}

defineProps<{
  stats: StatItem[]
}>()
</script>

<style scoped>
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.stat-card {
  position: relative;
  background: var(--bg-card);
  border: 1px solid var(--border-light);
  padding: 22px 20px;
  border-radius: 18px;
  box-shadow: var(--shadow-card);
  display: flex;
  align-items: center;
  gap: 16px;
  overflow: hidden;
  transition:
    transform 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275),
    background-color 0.3s ease,
    border-color 0.3s ease,
    box-shadow 0.3s ease;
}

.stat-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: var(--stat-accent, var(--primary-purple));
  opacity: 0;
  transition: opacity 0.25s ease;
}

.stat-card:hover {
  transform: translateY(-5px);
  border-color: rgba(79, 70, 229, 0.3);
  box-shadow: 0 14px 28px -8px rgba(15, 23, 42, 0.12);
}

.stat-card:hover::before {
  opacity: 1;
}

.stat-icon {
  width: 52px;
  height: 52px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 22px;
  flex-shrink: 0;
  box-shadow: 0 6px 14px -4px rgba(0, 0, 0, 0.2);
  transition: transform 0.25s ease;
}

.stat-card:hover .stat-icon {
  transform: scale(1.06);
}

.stat-content h3 {
  color: var(--text-muted);
  font-size: 13px;
  font-weight: 500;
  margin: 0 0 4px 0;
  transition: color 0.3s ease;
}

.stat-number {
  font-size: 26px;
  font-weight: 700;
  color: var(--text-main);
  margin: 0;
  transition: color 0.3s ease;
}
</style>