<template>
  <div class="playground">
    <section class="hero-card">
      <p class="eyebrow">Demostración interactiva</p>
      <h1>Organiza tus bloques</h1>
      <p class="lede">
        Toma cualquiera de los elementos disponibles y suéltalo dentro del contenedor para ir armando tu propia composición.
      </p>
      <ul class="steps">
        <li>1. Mantén pulsado un bloque para tomarlo.</li>
        <li>2. Arrástralo hasta la zona objetivo.</li>
        <li>3. Suelta cuando veas que la zona resalta.</li>
      </ul>
    </section>

    <section class="workspace">
      <div class="zones">
        <DropZone
          class="drop-zone--outside"
          zone-id="outside"
          title="Zona libre"
          :items="itemsByZone('outside')"
          @drag-start="onDragStart"
          @drag-over="onDragOver"
          @drop="onDrop"
        />

        <DropZone
          class="drop-zone--container"
          zone-id="container"
          title="Contenedor"
          :items="itemsByZone('container')"
          @drag-start="onDragStart"
          @drag-over="onDragOver"
          @drop="onDrop"
        />
      </div>

      <div class="status-card" aria-live="polite">
        <span class="status-label">Estado en tiempo real</span>
        <p class="status-message">{{ statusText }}</p>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import DropZone from './DropZone.vue'

// Elementos arrastrables
const items = ref([
  {
    id: 'title',
    label: 'Ejemplo de Drag and Drop',
    type: 'title',
    zone: 'outside'
  },
  {
    id: 'box',
    label: '',
    type: 'box',
    zone: 'outside'
  },
  {
    id: 'tag1',
    label: 'Elemento extra 1',
    type: 'tag',
    zone: 'outside'
  },
  {
    id: 'tag2',
    label: 'Elemento extra 2',
    type: 'tag',
    zone: 'outside'
  }
])

// Id del elemento que se está arrastrando
const draggedItemId = ref(null)

// Mensaje tipo #p1 del ejemplo original
const message = ref('')
const statusText = computed(() => message.value || 'Selecciona un elemento y arrástralo para empezar.')

// Devuelve los items que están en una zona concreta
const itemsByZone = (zone) => {
  return items.value.filter(item => item.zone === zone)
}

// Handlers de drag & drop (los llaman los DropZone)
const onDragStart = (itemId) => {
  draggedItemId.value = itemId
  message.value = 'Elemento tomado. Muévelo hasta la zona que prefieras.'
}

const onDragOver = () => {
  if (draggedItemId.value) {
    message.value = 'Zona detectada. Suelta para colocarlo.'
  }
}

const onDrop = (zoneId) => {
  if (!draggedItemId.value) return

  const item = items.value.find(i => i.id === draggedItemId.value)
  if (item) {
    item.zone = zoneId
  }

  message.value = 'Elemento colocado correctamente.'
  draggedItemId.value = null
}
</script>

<style scoped>
.playground {
  display: grid;
  gap: 1.75rem;
}

.hero-card {
  background: #101827;
  color: #f4f6ff;
  border-radius: 18px;
  padding: 2rem;
  box-shadow: 0 20px 50px rgba(16, 24, 39, 0.35);
  overflow: hidden;
  position: relative;
  z-index: 0;
  isolation: isolate;
}

.hero-card::after {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  pointer-events: none;
  background: radial-gradient(circle at 20% 20%, rgba(255, 255, 255, 0.08), transparent 45%);
  z-index: -1;
}

.hero-card h1 {
  margin: 0.4rem 0 0.6rem;
  font-size: clamp(2rem, 4vw, 3rem);
  line-height: 1.1;
}

.eyebrow {
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: rgba(244, 246, 255, 0.72);
}

.lede {
  max-width: 46ch;
  margin-bottom: 1.4rem;
  color: rgba(244, 246, 255, 0.85);
}

.steps {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
}

.steps li {
  flex: 1 1 160px;
  padding: 0.8rem 1rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
  font-size: 0.95rem;
}

.workspace {
  display: grid;
  gap: 1.5rem;
}

.zones {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1rem;
}

.status-card {
  background: #ffffff;
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 0 15px 35px rgba(15, 23, 42, 0.12);
  border: 1px solid rgba(15, 23, 42, 0.08);
}

.status-label {
  font-size: 0.8rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: #64748b;
}

.status-message {
  margin: 0.4rem 0 0;
  font-size: 1.1rem;
  color: #0f172a;
}

@media (min-width: 960px) {
  .playground {
    grid-template-columns: 0.95fr 1.2fr;
    align-items: start;
  }
}

@media (max-width: 600px) {
  .hero-card,
  .status-card {
    padding: 1.5rem;
  }
}
</style>
