<template>
  <div
    class="drop-zone"
    @dragover.prevent="$emit('drag-over', zoneId)"
    @drop="$emit('drop', zoneId)"
  >
    <h2 v-if="title">{{ title }}</h2>

    <div v-if="items.length === 0" class="empty">
      (Suelta elementos aquí)
    </div>

    <div
      v-for="item in items"
      :key="item.id"
      class="item-wrapper"
    >
      <!-- Título tipo <h2> del ejemplo original -->
      <h2
        v-if="item.type === 'title'"
        class="dragable"
        draggable="true"
        @dragstart="$emit('drag-start', item.id)"
      >
        {{ item.label }}
      </h2>

      <!-- Caja azul del ejemplo original -->
      <div
        v-else-if="item.type === 'box'"
        class="dragable box"
        draggable="true"
        @dragstart="$emit('drag-start', item.id)"
      ></div>

      <!-- Cualquier otro item "tipo etiqueta" -->
      <div
        v-else
        class="dragable pill"
        draggable="true"
        @dragstart="$emit('drag-start', item.id)"
      >
        {{ item.label }}
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  zoneId: {
    type: String,
    required: true
  },
  title: {
    type: String,
    default: ''
  },
  items: {
    type: Array,
    required: true
  }
})

defineEmits(['drag-start', 'drag-over', 'drop'])
</script>

<style scoped>
.drop-zone {
  min-height: 260px;
  padding: 1.25rem;
  border-radius: 18px;
  border: 1px dashed rgba(148, 163, 184, 0.9);
  background: #ffffff;
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  transition: border-color 0.25s ease, transform 0.25s ease, box-shadow 0.25s ease;
  box-shadow: 0 12px 30px rgba(15, 23, 42, 0.05);
}

.drop-zone:hover {
  border-color: #818cf8;
  transform: translateY(-4px);
  box-shadow: 0 18px 40px rgba(15, 23, 42, 0.12);
}

.drop-zone h2 {
  margin: 0;
  font-size: 1rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #475569;
}

.empty {
  font-size: 0.9rem;
  font-style: italic;
  color: #94a3b8;
}

.item-wrapper + .item-wrapper {
  margin-top: 0.6rem;
}

.dragable {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  border-radius: 12px;
  cursor: grab;
  border: 1px solid rgba(15, 23, 42, 0.08);
  background: #f8f9ff;
  color: #0f172a;
  padding: 0.85rem 1rem;
  font-weight: 500;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
}

.dragable:active {
  cursor: grabbing;
  transform: scale(0.98);
}

.box {
  height: 90px;
  border-radius: 18px;
  background: linear-gradient(135deg, #4f46e5, #7c3aed);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.35);
}

.pill {
  justify-content: flex-start;
  gap: 0.4rem;
  background: rgba(79, 70, 229, 0.08);
  border: 1px solid rgba(79, 70, 229, 0.25);
}

.drop-zone--outside {
  background: rgba(15, 23, 42, 0.04);
}

.drop-zone--container {
  background: #101827;
  color: #f8f9ff;
  border-color: rgba(255, 255, 255, 0.25);
}

.drop-zone--container h2 {
  color: rgba(248, 249, 255, 0.8);
}

.drop-zone--container .dragable {
  background: rgba(248, 249, 255, 0.08);
  color: #f8f9ff;
  border-color: rgba(248, 249, 255, 0.18);
}

.drop-zone--container .pill {
  background: rgba(248, 249, 255, 0.12);
  border-color: rgba(248, 249, 255, 0.25);
}
</style>