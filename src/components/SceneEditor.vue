<script setup>
import { ref, reactive, computed, onMounted, onUnmounted, watch } from 'vue'

const props = defineProps({
  visible: { type: Boolean, default: false }
})

const emit = defineEmits(['close', 'apply'])

const CANVAS_W = 800
const CANVAS_H = 600
const SCALE = 0.42

const editorCanvas = ref(null)
let ctx = null

const shipStart = reactive({
  x: 200, y: 150, angle: 0, vx: 0, vy: 0, angularVelocity: 0
})

const station = reactive({
  x: 400, y: 250, dockingAngle: 0
})

const obstacles = ref([
  { id: 1, type: 'circle', x: 550, y: 180, radius: 28 },
  { id: 2, type: 'rect', x: 300, y: 400, width: 90, height: 35 }
])

const selectedTool = ref('ship')
const dragging = ref(null)
let nextObstacleId = 3

const sceneConfig = computed(() => ({
  ship: {
    x: shipStart.x, y: shipStart.y,
    angle: shipStart.angle * Math.PI / 180,
    vx: shipStart.vx, vy: shipStart.vy,
    angularVelocity: shipStart.angularVelocity * Math.PI / 180
  },
  station: {
    x: station.x, y: station.y,
    dockingAngle: station.dockingAngle * Math.PI / 180
  },
  obstacles: obstacles.value.map(o => ({ ...o }))
}))

function drawEditor() {
  if (!ctx) return
  ctx.clearRect(0, 0, CANVAS_W, CANVAS_H)

  ctx.fillStyle = '#0a0a1a'
  ctx.fillRect(0, 0, CANVAS_W, CANVAS_H)

  ctx.fillStyle = '#1a1a2e'
  ctx.strokeStyle = '#2d3748'
  ctx.lineWidth = 1
  for (let gx = 0; gx <= CANVAS_W; gx += 40) {
    ctx.beginPath()
    ctx.moveTo(gx, 0); ctx.lineTo(gx, CANVAS_H)
    ctx.stroke()
  }
  for (let gy = 0; gy <= CANVAS_H; gy += 40) {
    ctx.beginPath()
    ctx.moveTo(0, gy); ctx.lineTo(CANVAS_W, gy)
    ctx.stroke()
  }

  ctx.fillStyle = 'rgba(255,255,255,0.7)'
  for (let i = 0; i < 60; i++) {
    const sx = (i * 137) % CANVAS_W
    const sy = (i * 211) % CANVAS_H
    ctx.fillRect(sx, sy, 1, 1)
  }

  ctx.save()
  ctx.translate(station.x, station.y)
  ctx.rotate(station.dockingAngle * Math.PI / 180)

  const sgrad = ctx.createLinearGradient(-60, 0, 60, 0)
  sgrad.addColorStop(0, '#4a5568')
  sgrad.addColorStop(0.5, '#718096')
  sgrad.addColorStop(1, '#4a5568')
  ctx.fillStyle = sgrad
  ctx.strokeStyle = '#2d3748'
  ctx.lineWidth = 2
  ctx.beginPath()
  ctx.roundRect(-60, -40, 120, 80, 6)
  ctx.fill(); ctx.stroke()

  ctx.fillStyle = '#63b3ed'
  ctx.strokeStyle = '#2b6cb0'
  for (let i = -1; i <= 1; i += 2) {
    ctx.beginPath()
    ctx.roundRect(i * (60 + 5), -12, 25, 24, 3)
    ctx.fill(); ctx.stroke()
  }

  const glow = 0.5 + Math.sin(Date.now() / 300) * 0.2
  ctx.fillStyle = `rgba(72, 187, 120, ${0.6 + glow})`
  ctx.shadowColor = '#48bb78'
  ctx.shadowBlur = 12
  ctx.beginPath()
  ctx.roundRect(-20, 40 - 5, 40, 10, 2)
  ctx.fill()
  ctx.shadowBlur = 0

  ctx.strokeStyle = `rgba(72, 187, 120, 0.35)`
  ctx.lineWidth = 2
  ctx.setLineDash([4, 4])
  ctx.beginPath()
  ctx.moveTo(0, 40); ctx.lineTo(0, 95)
  ctx.stroke()
  ctx.setLineDash([])

  ctx.fillStyle = '#fff'
  ctx.font = 'bold 9px monospace'
  ctx.textAlign = 'center'
  ctx.fillText('ISS', 0, 4)
  ctx.restore()

  obstacles.value.forEach(ob => {
    ctx.save()
    ctx.translate(ob.x, ob.y)
    if (ob.type === 'circle') {
      const og = ctx.createRadialGradient(0, 0, 0, 0, 0, ob.radius)
      og.addColorStop(0, '#9b2c2c'); og.addColorStop(1, '#5a1e1e')
      ctx.fillStyle = og
      ctx.strokeStyle = '#f56565'
      ctx.lineWidth = 2
      ctx.beginPath()
      ctx.arc(0, 0, ob.radius, 0, Math.PI * 2)
      ctx.fill(); ctx.stroke()
    } else {
      const og = ctx.createLinearGradient(-ob.width / 2, 0, ob.width / 2, 0)
      og.addColorStop(0, '#9b2c2c'); og.addColorStop(0.5, '#c53030'); og.addColorStop(1, '#9b2c2c')
      ctx.fillStyle = og
      ctx.strokeStyle = '#f56565'
      ctx.lineWidth = 2
      ctx.beginPath()
      ctx.roundRect(-ob.width / 2, -ob.height / 2, ob.width, ob.height, 3)
      ctx.fill(); ctx.stroke()
    }
    ctx.fillStyle = 'rgba(245, 101, 101, 0.8)'
    ctx.font = 'bold 12px monospace'
    ctx.textAlign = 'center'
    ctx.fillText('!', 0, 5)
    ctx.restore()
  })

  ctx.save()
  ctx.translate(shipStart.x, shipStart.y)
  ctx.rotate(shipStart.angle * Math.PI / 180)

  ctx.fillStyle = '#e2e8f0'
  ctx.strokeStyle = '#718096'
  ctx.lineWidth = 2
  ctx.beginPath()
  ctx.moveTo(0, -20)
  ctx.lineTo(15, 13)
  ctx.lineTo(10, 20)
  ctx.lineTo(-10, 20)
  ctx.lineTo(-15, 13)
  ctx.closePath()
  ctx.fill(); ctx.stroke()

  ctx.fillStyle = '#63b3ed'
  ctx.strokeStyle = '#2b6cb0'
  ctx.lineWidth = 1.2
  ctx.beginPath()
  ctx.ellipse(0, -6, 7, 8, 0, 0, Math.PI * 2)
  ctx.fill(); ctx.stroke()

  ctx.fillStyle = '#ed8936'
  ctx.beginPath()
  ctx.roundRect(-20, 10, 6, 10, 1); ctx.fill()
  ctx.beginPath()
  ctx.roundRect(14, 10, 6, 10, 1); ctx.fill()
  ctx.restore()

  ctx.strokeStyle = 'rgba(99, 179, 237, 0.6)'
  ctx.lineWidth = 1
  ctx.setLineDash([3, 3])
  ctx.beginPath()
  ctx.arc(shipStart.x, shipStart.y, 8, 0, Math.PI * 2)
  ctx.stroke()
  ctx.setLineDash([])
}

function getCanvasPos(e) {
  const rect = editorCanvas.value.getBoundingClientRect()
  const cx = (e.touches ? e.touches[0].clientX : e.clientX) - rect.left
  const cy = (e.touches ? e.touches[0].clientY : e.clientY) - rect.top
  const scaleX = CANVAS_W / rect.width
  const scaleY = CANVAS_H / rect.height
  return { x: cx * scaleX, y: cy * scaleY }
}

function hitObstacle(p) {
  for (let i = obstacles.value.length - 1; i >= 0; i--) {
    const ob = obstacles.value[i]
    if (ob.type === 'circle') {
      const dx = p.x - ob.x, dy = p.y - ob.y
      if (Math.sqrt(dx * dx + dy * dy) <= ob.radius) return { type: 'obstacle', index: i }
    } else {
      if (p.x >= ob.x - ob.width / 2 && p.x <= ob.x + ob.width / 2 &&
          p.y >= ob.y - ob.height / 2 && p.y <= ob.y + ob.height / 2) {
        return { type: 'obstacle', index: i }
      }
    }
  }
  return null
}

function onMouseDown(e) {
  const p = getCanvasPos(e)
  const shipHit = Math.hypot(p.x - shipStart.x, p.y - shipStart.y) < 25
  const stationHit = Math.hypot(p.x - station.x, p.y - station.y) < 60

  if (selectedTool.value === 'circle' || selectedTool.value === 'rect') {
    if (selectedTool.value === 'circle') {
      obstacles.value.push({ id: nextObstacleId++, type: 'circle', x: p.x, y: p.y, radius: 25 })
    } else {
      obstacles.value.push({ id: nextObstacleId++, type: 'rect', x: p.x, y: p.y, width: 80, height: 30 })
    }
    selectedTool.value = 'ship'
    return
  }

  const obHit = hitObstacle(p)
  if (obHit) { dragging.value = obHit; return }
  if (shipHit) { dragging.value = { type: 'ship' }; return }
  if (stationHit) { dragging.value = { type: 'station' }; return }
}

function onMouseMove(e) {
  if (!dragging.value) return
  const p = getCanvasPos(e)
  if (dragging.value.type === 'ship') {
    shipStart.x = Math.max(20, Math.min(CANVAS_W - 20, p.x))
    shipStart.y = Math.max(20, Math.min(CANVAS_H - 20, p.y))
  } else if (dragging.value.type === 'station') {
    station.x = Math.max(60, Math.min(CANVAS_W - 60, p.x))
    station.y = Math.max(40, Math.min(CANVAS_H - 40, p.y))
  } else if (dragging.value.type === 'obstacle') {
    const ob = obstacles.value[dragging.value.index]
    if (ob) {
      ob.x = Math.max(20, Math.min(CANVAS_W - 20, p.x))
      ob.y = Math.max(20, Math.min(CANVAS_H - 20, p.y))
    }
  }
}

function onMouseUp() { dragging.value = null }

function removeObstacle(idx) { obstacles.value.splice(idx, 1) }
function clearObstacles() { obstacles.value = [] }

function resetToDefault() {
  shipStart.x = 200; shipStart.y = 150; shipStart.angle = 0
  shipStart.vx = 0; shipStart.vy = 0; shipStart.angularVelocity = 0
  station.x = 400; station.y = 250; station.dockingAngle = 0
  obstacles.value = [
    { id: 1, type: 'circle', x: 550, y: 180, radius: 28 },
    { id: 2, type: 'rect', x: 300, y: 400, width: 90, height: 35 }
  ]
  nextObstacleId = 3
}

function applyScene() {
  emit('apply', sceneConfig.value)
  emit('close')
}

let drawLoop = null
watch(() => props.visible, (v) => {
  if (v) {
    onMountedRun()
  } else {
    if (drawLoop) { cancelAnimationFrame(drawLoop); drawLoop = null }
  }
})

function onMountedRun() {
  if (editorCanvas.value) {
    ctx = editorCanvas.value.getContext('2d')
    const loop = () => { drawEditor(); drawLoop = requestAnimationFrame(loop) }
    loop()
  }
}

onMounted(() => { if (props.visible) onMountedRun() })
onUnmounted(() => { if (drawLoop) cancelAnimationFrame(drawLoop) })
</script>

<template>
  <Teleport to="body">
    <div v-if="visible" class="modal-overlay" @click.self="$emit('close')">
      <div class="modal">
        <div class="modal-header">
          <h2>🛰️ 自定义场景编辑器</h2>
          <button class="close-btn" @click="$emit('close')">✕</button>
        </div>

        <div class="modal-body">
          <div class="left-panel">
            <div class="tools-section">
              <h4>工具</h4>
              <div class="tool-buttons">
                <button
                  :class="{ active: selectedTool === 'ship' }"
                  @click="selectedTool = 'ship'"
                >✋ 选择/拖动</button>
                <button
                  :class="{ active: selectedTool === 'circle' }"
                  @click="selectedTool = 'circle'"
                >⭕ 圆形障碍</button>
                <button
                  :class="{ active: selectedTool === 'rect' }"
                  @click="selectedTool = 'rect'"
                >▭ 矩形障碍</button>
              </div>
              <p class="tool-hint">
                点击画布放置障碍物。拖动飞船、空间站、障碍物可改变位置。
              </p>
            </div>

            <div class="params-section">
              <h4>飞船起始参数</h4>
              <div class="param-grid">
                <label>X: <input type="number" v-model.number="shipStart.x" min="0" :max="CANVAS_W" step="1" /></label>
                <label>Y: <input type="number" v-model.number="shipStart.y" min="0" :max="CANVAS_H" step="1" /></label>
                <label>角度°: <input type="number" v-model.number="shipStart.angle" step="5" /></label>
                <label>角速度°/s: <input type="number" v-model.number="shipStart.angularVelocity" step="1" /></label>
                <label>Vx: <input type="number" v-model.number="shipStart.vx" step="0.1" /></label>
                <label>Vy: <input type="number" v-model.number="shipStart.vy" step="0.1" /></label>
              </div>
            </div>

            <div class="params-section">
              <h4>空间站参数</h4>
              <div class="param-grid">
                <label>X: <input type="number" v-model.number="station.x" min="60" :max="CANVAS_W-60" step="1" /></label>
                <label>Y: <input type="number" v-model.number="station.y" min="40" :max="CANVAS_H-40" step="1" /></label>
                <label class="span-2">对接口角度°: <input type="number" v-model.number="station.dockingAngle" step="5" /></label>
              </div>
            </div>

            <div class="params-section">
              <h4>障碍物 ({{ obstacles.length }})</h4>
              <div class="obstacle-list" v-if="obstacles.length">
                <div v-for="(ob, idx) in obstacles" :key="ob.id" class="obstacle-item">
                  <span>{{ ob.type === 'circle' ? '⭕' : '▭' }} #{{ idx + 1 }} ({{ Math.round(ob.x) }}, {{ Math.round(ob.y) }})</span>
                  <div class="ob-actions">
                    <template v-if="ob.type === 'circle'">
                      <label class="mini-label">R<input type="number" v-model.number="ob.radius" min="8" max="80" step="1" /></label>
                    </template>
                    <template v-else>
                      <label class="mini-label">W<input type="number" v-model.number="ob.width" min="15" max="250" step="1" /></label>
                      <label class="mini-label">H<input type="number" v-model.number="ob.height" min="10" max="200" step="1" /></label>
                    </template>
                    <button class="del-btn" @click="removeObstacle(idx)">✕</button>
                  </div>
                </div>
              </div>
              <p v-else class="empty-hint">暂无障碍物</p>
              <button class="small-btn danger" @click="clearObstacles" v-if="obstacles.length">清空障碍物</button>
            </div>
          </div>

          <div class="right-panel">
            <h4>场景预览</h4>
            <canvas
              ref="editorCanvas"
              :width="CANVAS_W"
              :height="CANVAS_H"
              class="editor-canvas"
              @mousedown="onMouseDown"
              @mousemove="onMouseMove"
              @mouseup="onMouseUp"
              @mouseleave="onMouseUp"
              @touchstart.prevent="onMouseDown"
              @touchmove.prevent="onMouseMove"
              @touchend.prevent="onMouseUp"
            />
          </div>
        </div>

        <div class="modal-footer">
          <button class="secondary-btn" @click="resetToDefault">↺ 恢复默认</button>
          <div class="spacer"></div>
          <button class="secondary-btn" @click="$emit('close')">取消</button>
          <button class="primary-btn" @click="applyScene">✓ 应用场景</button>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0, 0, 0, 0.75);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
  backdrop-filter: blur(4px);
}

.modal {
  width: min(1100px, 96vw);
  max-height: 92vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(145deg, #1a1a2e, #16213e);
  border: 1px solid #2d3748;
  border-radius: 16px;
  box-shadow: 0 10px 50px rgba(0, 0, 0, 0.7);
  overflow: hidden;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 20px;
  border-bottom: 1px solid #2d3748;
  background: rgba(0, 0, 0, 0.25);
}

.modal-header h2 {
  margin: 0;
  font-size: 18px;
  color: #e2e8f0;
}

.close-btn {
  width: 32px; height: 32px;
  background: transparent;
  color: #a0aec0;
  border: 1px solid #4a5568;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.15s;
}
.close-btn:hover { color: #fff; border-color: #f56565; background: rgba(245,101,101,0.1); }

.modal-body {
  display: flex;
  gap: 16px;
  padding: 16px;
  overflow: auto;
  flex: 1;
}

.left-panel {
  width: 360px;
  display: flex;
  flex-direction: column;
  gap: 14px;
  flex-shrink: 0;
}

.right-panel {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8px;
  min-width: 0;
}

.right-panel h4 { margin: 0 0 4px; font-size: 13px; color: #63b3ed; }

.tools-section, .params-section {
  background: rgba(45, 55, 72, 0.35);
  border: 1px solid #2d3748;
  border-radius: 10px;
  padding: 12px;
}

.tools-section h4, .params-section h4 {
  margin: 0 0 10px;
  font-size: 13px;
  color: #63b3ed;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.tool-buttons {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.tool-buttons button {
  padding: 8px 12px;
  background: rgba(45, 55, 72, 0.6);
  color: #cbd5e0;
  border: 1px solid #4a5568;
  border-radius: 7px;
  cursor: pointer;
  font-size: 13px;
  text-align: left;
  transition: all 0.15s;
}
.tool-buttons button:hover { border-color: #63b3ed; color: #fff; }
.tool-buttons button.active {
  background: linear-gradient(145deg, #3182ce, #2c5282);
  border-color: #63b3ed;
  color: #fff;
  box-shadow: 0 0 12px rgba(99, 179, 237, 0.4);
}

.tool-hint {
  margin: 10px 0 0;
  font-size: 11px;
  color: #718096;
  line-height: 1.5;
}

.param-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}

.param-grid label {
  display: flex;
  flex-direction: column;
  gap: 3px;
  font-size: 11px;
  color: #a0aec0;
}

.param-grid label.span-2 { grid-column: span 2; }

.param-grid input {
  padding: 5px 8px;
  background: #1a202c;
  color: #e2e8f0;
  border: 1px solid #4a5568;
  border-radius: 5px;
  font-family: 'Courier New', monospace;
  font-size: 12px;
}
.param-grid input:focus { outline: none; border-color: #63b3ed; }

.obstacle-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
  max-height: 160px;
  overflow: auto;
}

.obstacle-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 6px 8px;
  background: rgba(245, 101, 101, 0.1);
  border: 1px solid rgba(245, 101, 101, 0.3);
  border-radius: 6px;
  font-size: 12px;
  color: #e2e8f0;
}

.ob-actions {
  display: flex;
  align-items: center;
  gap: 4px;
}

.mini-label {
  display: inline-flex;
  gap: 2px;
  align-items: center;
  font-size: 10px !important;
  color: #a0aec0 !important;
}
.mini-label input {
  width: 42px;
  padding: 2px 4px;
  background: #1a202c;
  color: #e2e8f0;
  border: 1px solid #4a5568;
  border-radius: 3px;
  font-family: 'Courier New', monospace;
  font-size: 11px;
}

.del-btn {
  width: 22px; height: 22px;
  background: rgba(245, 101, 101, 0.2);
  color: #f56565;
  border: 1px solid #f56565;
  border-radius: 4px;
  cursor: pointer;
  font-size: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.del-btn:hover { background: rgba(245, 101, 101, 0.4); color: #fff; }

.empty-hint {
  margin: 0;
  font-size: 11px;
  color: #718096;
  padding: 8px 0;
}

.small-btn {
  margin-top: 8px;
  padding: 5px 10px;
  background: rgba(45, 55, 72, 0.6);
  color: #cbd5e0;
  border: 1px solid #4a5568;
  border-radius: 5px;
  cursor: pointer;
  font-size: 11px;
}
.small-btn:hover { border-color: #63b3ed; }
.small-btn.danger:hover { border-color: #f56565; color: #f56565; }

.editor-canvas {
  width: 100%;
  aspect-ratio: 800 / 600;
  border: 2px solid #2d3748;
  border-radius: 10px;
  box-shadow: 0 0 30px rgba(99, 179, 237, 0.1);
  cursor: crosshair;
  touch-action: none;
}

.modal-footer {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 14px 20px;
  border-top: 1px solid #2d3748;
  background: rgba(0, 0, 0, 0.25);
}

.spacer { flex: 1; }

.primary-btn, .secondary-btn {
  padding: 10px 18px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 13px;
  font-weight: 600;
  transition: all 0.15s;
  border: none;
}

.primary-btn {
  background: linear-gradient(145deg, #48bb78, #38a169);
  color: #fff;
  box-shadow: 0 2px 10px rgba(72, 187, 120, 0.3);
}
.primary-btn:hover { transform: translateY(-1px); box-shadow: 0 4px 16px rgba(72, 187, 120, 0.5); }

.secondary-btn {
  background: rgba(45, 55, 72, 0.6);
  color: #cbd5e0;
  border: 1px solid #4a5568;
}
.secondary-btn:hover { border-color: #63b3ed; color: #fff; }
</style>
