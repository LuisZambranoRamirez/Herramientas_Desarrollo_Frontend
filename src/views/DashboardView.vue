<template>
  <DashboardLayout>
    <div class="welcome-section">
      <div class="welcome-text">
        <h2>Bienvenido, {{ usuarioNombre }}</h2>
        <p class="date">
          Hoy es {{ today }}, tienes <strong>{{ citasHoyCount }} citas</strong> agendadas para hoy.
        </p>
      </div>
      <button type="button" class="uiverse-dash-btn" @click="router.push('/agenda')">
        <svg viewBox="0 0 20 20" fill="currentColor" class="btn-icon" aria-hidden="true">
          <path
            fill-rule="evenodd"
            d="M10 3a1 1 0 011 1v5h5a1 1 0 110 2h-5v5a1 1 0 11-2 0v-5H4a1 1 0 110-2h5V4a1 1 0 011-1z"
            clip-rule="evenodd"
          />
        </svg>
        <span>Ir a Agenda</span>
      </button>
    </div>

    <!-- Estado de carga / error -->
    <div v-if="loadError" class="dashboard-alert">
      <span>⚠️ {{ loadError }}</span>
      <button type="button" class="retry-btn" @click="cargarDashboard">Reintentar</button>
    </div>

    <DashboardStats :stats="statsData" />

    <div class="dashboard-grid">
      <DashboardAppointments :citas="citasData" />
      <DashboardActivity :actividades="actividadData" />
    </div>

    <!-- Stock Bajo -->
    <DashboardLowStock :insumos="stockData" />
  </DashboardLayout>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth.store'
import { citasService } from '@/services/citas.service'
import { pacientesService } from '@/services/pacientes.service'
import { tratamientosService } from '@/services/tratamientos.service'
import { insumosService } from '@/services/insumos.service'
import type { Cita as CitaApi, EstadoCita, Insumo, Paciente, TratamientoPaciente } from '@/types'
import DashboardLayout from '@/components/dashboard/DashboardLayout.vue'
import DashboardStats from '@/components/dashboard/DashboardStats.vue'
import DashboardAppointments from '@/components/dashboard/DashboardAppointments.vue'
import DashboardActivity from '@/components/dashboard/DashboardActivity.vue'
import DashboardLowStock from '@/components/dashboard/DashboardLowStock.vue'

interface StatItem {
  label: string
  value: number | string
  icon: string
  color: string
}

interface Cita {
  id: number
  paciente: string
  hora: string
  tratamiento: string
  estado: 'Confirmada' | 'En curso' | 'Pendiente' | 'Completada'
}

interface Actividad {
  texto: string
  tiempo: string
  color: string
}

interface InsumoStock {
  nombre: string
  cantidad: number
  unidad: string
  minimo: number
  porcentaje: number
}

const router = useRouter()
const authStore = useAuthStore()
const loadError = ref('')

const usuarioNombre = computed(() => {
  if (authStore.currentUser?.nombre_completo) {
    return authStore.currentUser.nombre_completo.split(' ')[0]
  }
  const username = authStore.currentUser?.username ?? 'Usuario'
  return username.split('@')[0]
})

const today = computed(() => {
  const date = new Date()
  const options: Intl.DateTimeFormatOptions = {
    weekday: 'long',
    year: 'numeric',
    month: 'long',
    day: 'numeric',
  }
  return date.toLocaleDateString('es-ES', options)
})

function getLocalTodayIso(): string {
  const now = new Date()
  const y = now.getFullYear()
  const m = String(now.getMonth() + 1).padStart(2, '0')
  const d = String(now.getDate()).padStart(2, '0')
  return `${y}-${m}-${d}`
}

function mapEstadoCita(estado: EstadoCita): Cita['estado'] {
  switch (estado) {
    case 'CONFIRMADA':
      return 'Confirmada'
    case 'EN_PROCESO':
      return 'En curso'
    case 'ATENDIDA':
      return 'Completada'
    default:
      return 'Pendiente'
  }
}

function formatHora(hora: string): string {
  const parts = hora.split(':')
  const hourNum = Number(parts[0])
  const min = parts[1] ?? '00'
  if (Number.isNaN(hourNum)) return hora
  const period = hourNum >= 12 ? 'PM' : 'AM'
  const h12 = hourNum % 12 || 12
  return `${String(h12).padStart(2, '0')}:${min} ${period}`
}

function formatRelativeTime(isoDate: string): string {
  const diffMs = Date.now() - new Date(isoDate).getTime()
  if (Number.isNaN(diffMs) || diffMs < 0) return 'Reciente'
  const mins = Math.floor(diffMs / 60000)
  if (mins < 60) return `Hace ${Math.max(1, mins)} min`
  const hours = Math.floor(mins / 60)
  if (hours < 24) return `Hace ${hours} h`
  const days = Math.floor(hours / 24)
  return `Hace ${days} d`
}

const citasHoyReal = ref(0)
const pacientesTotal = ref(0)
const tratamientosEnCurso = ref(0)
const stockData = ref<InsumoStock[]>([])
const citasData = ref<Cita[]>([])
const actividadData = ref<Actividad[]>([])

const citasHoyCount = computed(() => citasHoyReal.value)

const statsData = computed<StatItem[]>(() => [
  { label: 'Citas Hoy', value: citasHoyReal.value, icon: '📅', color: '#3498db' },
  { label: 'Pacientes Activos', value: pacientesTotal.value, icon: '👤', color: '#2ecc71' },
  { label: 'Tratamientos en Curso', value: tratamientosEnCurso.value, icon: '🏥', color: '#f39c12' },
  {
    label: 'Stock Bajo',
    value: `${stockData.value.length} ${stockData.value.length === 1 ? 'Insumo' : 'Insumos'}`,
    icon: '⚠️',
    color: '#e74c3c',
  },
])

async function cargarDashboard() {
  loadError.value = ''
  const [citasRes, pacientesRes, tratamientosRes, stockRes] = await Promise.allSettled([
    citasService.getAll(),
    pacientesService.getAll(),
    tratamientosService.getAll(),
    insumosService.getStockBajo(),
  ])

  const allFailed =
    citasRes.status === 'rejected' &&
    pacientesRes.status === 'rejected' &&
    tratamientosRes.status === 'rejected' &&
    stockRes.status === 'rejected'

  if (allFailed) {
    loadError.value = 'No se pudieron cargar los datos del panel en este momento.'
    return
  }

  const citas: CitaApi[] = citasRes.status === 'fulfilled' ? citasRes.value : []
  const pacientes: Paciente[] = pacientesRes.status === 'fulfilled' ? pacientesRes.value : []
  const tratamientos: TratamientoPaciente[] =
    tratamientosRes.status === 'fulfilled' ? tratamientosRes.value : []
  const lowStock: Insumo[] = stockRes.status === 'fulfilled' ? stockRes.value : []

  const hoyIso = getLocalTodayIso()
  citasHoyReal.value = citas.filter(
    (c) => c.fecha.startsWith(hoyIso) && c.estado !== 'CANCELADA',
  ).length
  pacientesTotal.value = pacientes.length
  tratamientosEnCurso.value = tratamientos.filter(
    (t) => t.estado === 'INICIADO' || t.estado === 'EN_PROCESO',
  ).length

  const pacientesMap = new Map<string, string>()
  for (const p of pacientes) {
    pacientesMap.set(p.dni, `${p.nombres} ${p.apellidos}`.trim())
  }

  citasData.value = citas
    .filter((c) => c.estado !== 'CANCELADA')
    .sort((a, b) => `${a.fecha} ${a.hora}`.localeCompare(`${b.fecha} ${b.hora}`))
    .slice(0, 5)
    .map((c, index) => {
      const pacienteNombre = c.paciente
        ? `${c.paciente.nombres} ${c.paciente.apellidos}`.trim()
        : pacientesMap.get(c.dni_paciente) || c.dni_paciente
      return {
        id: index + 1,
        paciente: pacienteNombre,
        hora: formatHora(c.hora),
        tratamiento: c.motivo_consulta || 'Consulta Odontológica',
        estado: mapEstadoCita(c.estado),
      }
    })

  stockData.value = lowStock.map((item) => ({
    nombre: item.nombre,
    cantidad: item.stock,
    unidad: 'uds.',
    minimo: item.stock_minimo,
    porcentaje:
      item.stock_minimo > 0 ? Math.min(100, Math.round((item.stock / item.stock_minimo) * 100)) : 0,
  }))

  const actividades: Actividad[] = []
  const recentCitas = [...citas]
    .sort((a, b) => (b.fecha_registro || '').localeCompare(a.fecha_registro || ''))
    .slice(0, 3)

  for (const c of recentCitas) {
    const pacienteNombre = c.paciente
      ? `${c.paciente.nombres} ${c.paciente.apellidos}`.trim()
      : pacientesMap.get(c.dni_paciente) || c.dni_paciente
    actividades.push({
      texto: `Cita (${mapEstadoCita(c.estado).toLowerCase()}) para <strong>${pacienteNombre}</strong> — ${c.motivo_consulta}.`,
      tiempo: formatRelativeTime(c.fecha_registro || c.fecha),
      color: '#3498db',
    })
  }

  for (const item of lowStock.slice(0, 2)) {
    actividades.push({
      texto: `Stock bajo detectado en <strong>${item.nombre}</strong> (${item.stock} uds.).`,
      tiempo: 'Alerta activa',
      color: '#e74c3c',
    })
  }

  actividadData.value =
    actividades.length > 0
      ? actividades
      : [{ texto: 'Sin actividad reciente registrada.', tiempo: 'Hoy', color: '#94a3b8' }]
}

onMounted(cargarDashboard)
</script>

<style scoped>
.welcome-section {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
  margin-bottom: 30px;
}

.uiverse-dash-btn {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 20px;
  border-radius: 9999px;
  border: none;
  background: linear-gradient(135deg, #4f46e5 0%, #6366f1 100%);
  color: #ffffff;
  font-family: inherit;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  overflow: hidden;
  box-shadow: 0 6px 18px rgba(79, 70, 229, 0.32);
  transition: transform 0.25s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.25s ease;
}

.uiverse-dash-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 60%;
  height: 100%;
  background: linear-gradient(120deg, transparent, rgba(255, 255, 255, 0.32), transparent);
  transition: left 0.5s ease;
}

.uiverse-dash-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 24px rgba(79, 70, 229, 0.42);
}

.uiverse-dash-btn:hover::before {
  left: 130%;
}

.uiverse-dash-btn:active {
  transform: translateY(0);
}

.uiverse-dash-btn .btn-icon {
  width: 16px;
  height: 16px;
}

.welcome-section h2 {
  font-size: 24px;
  font-weight: 700;
  color: var(--text-main);
  margin: 0 0 6px 0;
  transition: color 0.3s ease;
}

.welcome-section .date {
  color: var(--text-muted);
  margin: 0;
  font-size: 15px;
  transition: color 0.3s ease;
}

.welcome-section .date strong {
  color: var(--text-main);
}

.dashboard-alert {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 18px;
  margin-bottom: 20px;
  border-radius: 12px;
  background: rgba(239, 68, 68, 0.12);
  border: 1px solid rgba(239, 68, 68, 0.3);
  color: #dc2626;
  font-size: 14px;
  font-weight: 500;
}

.retry-btn {
  padding: 6px 14px;
  border-radius: 9999px;
  border: none;
  background: #dc2626;
  color: #ffffff;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
}

.dashboard-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 24px;
  margin-bottom: 30px;
}

@media (max-width: 900px) {
  .dashboard-grid {
    grid-template-columns: 1fr;
  }
}
</style>
