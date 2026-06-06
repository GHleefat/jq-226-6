<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'

const props = defineProps({
  thrust: {
    type: Object,
    default: () => ({ x: 0, y: 0 })
  },
  rcsThrust: {
    type: Object,
    default: () => ({ left: false, right: false })
  },
  gameState: {
    type: String,
    default: 'playing'
  },
  sceneConfig: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['docked', 'crashed', 'update-stats', 'reset'])

const canvas = ref(null)
let ctx = null
let animationId = null
let lastTime = 0

const CANVAS_WIDTH = 800
const CANVAS_HEIGHT = 600

const DOCKING_DISTANCE = 30
const DOCKING_SPEED = 0.5
const DOCKING_ANGLE_TOLERANCE = 0.35
const CRASH_SPEED = 3.0
const MAX_SPEED = 8

const LINEAR_DAMPING = 0.995
const ANGULAR_DAMPING = 0.992
const THRUST_POWER = 0.08
const RCS_TORQUE_POWER = 0.0035

const MOMENT_OF_INERTIA = 1.0
const SHIP_MASS = 1.0

const GRAVITY_MU = 8000.0

const ship = ref({
  x: 0,
  y: 0,
  vx: 0,
  vy: 0,
  angle: 0,
  angularVelocity: 0,
  angularMomentum: 0,
  width: 30,
  height: 40
})

const station = ref({
  x: 0,
  y: 0,
  width: 120,
  height: 80,
  dockingPort: { x: 0, y: 0, width: 40, height: 10, angle: 0 }
})

const obstacles = ref([])

const stars = ref([])
const thrustParticles = ref([])
const rcsParticles = ref([])

function initStars() {
  stars.value = []
  for (let i = 0; i < 150; i++) {
    stars.value.push({
      x: Math.random() * CANVAS_WIDTH,
      y: Math.random() * CANVAS_HEIGHT,
      size: Math.random() * 2 + 0.5,
      brightness: Math.random() * 0.5 + 0.5
    })
  }
}

function applySceneConfig() {
  const cfg = props.sceneConfig
  if (!cfg) return

  if (cfg.station) {
    station.value.x = cfg.station.x ?? station.value.x
    station.value.y = cfg.station.y ?? station.value.y
    station.value.dockingPort.angle = cfg.station.dockingAngle ?? 0
  }

  if (cfg.ship) {
    ship.value.x = cfg.ship.x ?? ship.value.x
    ship.value.y = cfg.ship.y ?? ship.value.y
    ship.value.angle = cfg.ship.angle ?? ship.value.angle
    ship.value.vx = cfg.ship.vx ?? 0
    ship.value.vy = cfg.ship.vy ?? 0
    ship.value.angularVelocity = cfg.ship.angularVelocity ?? 0
    ship.value.angularMomentum = 0
  }

  if (cfg.obstacles) {
    obstacles.value = cfg.obstacles.map(o => ({ ...o }))
  }
}

function initGame() {
  station.value.x = CANVAS_WIDTH / 2
  station.value.y = CANVAS_HEIGHT / 2 - 50
  station.value.dockingPort.angle = 0

  const angle = Math.random() * Math.PI * 2
  const distance = 180 + Math.random() * 100
  ship.value.x = station.value.x + Math.cos(angle) * distance
  ship.value.y = station.value.y + Math.sin(angle) * distance
  ship.value.vx = (Math.random() - 0.5) * 1
  ship.value.vy = (Math.random() - 0.5) * 1
  ship.value.angle = Math.atan2(
    station.value.y - ship.value.y,
    station.value.x - ship.value.x
  ) + Math.PI / 2
  ship.value.angularVelocity = (Math.random() - 0.5) * 0.02
  ship.value.angularMomentum = 0

  obstacles.value = []
  thrustParticles.value = []
  rcsParticles.value = []

  applySceneConfig()

  const dpa = station.value.dockingPort.angle
  station.value.dockingPort.x = station.value.x + Math.sin(dpa) * (station.value.height / 2)
  station.value.dockingPort.y = station.value.y + Math.cos(dpa) * (station.value.height / 2)
}

function updatePhysics(dt) {
  if (props.gameState !== 'playing') return

  ship.value.vx += props.thrust.x * THRUST_POWER * dt
  ship.value.vy += props.thrust.y * THRUST_POWER * dt

  applyGravityGradient(dt)

  let torque = 0
  if (props.rcsThrust?.left) {
    torque += RCS_TORQUE_POWER * dt
    spawnRCSParticle(-1)
  }
  if (props.rcsThrust?.right) {
    torque -= RCS_TORQUE_POWER * dt
    spawnRCSParticle(1)
  }

  ship.value.angularMomentum += torque
  ship.value.angularVelocity = ship.value.angularMomentum / MOMENT_OF_INERTIA
  ship.value.angularVelocity *= ANGULAR_DAMPING
  ship.value.angularMomentum = ship.value.angularVelocity * MOMENT_OF_INERTIA
  ship.value.angle += ship.value.angularVelocity * dt

  ship.value.vx *= LINEAR_DAMPING
  ship.value.vy *= LINEAR_DAMPING

  const speed = Math.sqrt(ship.value.vx ** 2 + ship.value.vy ** 2)
  if (speed > MAX_SPEED) {
    ship.value.vx = (ship.value.vx / speed) * MAX_SPEED
    ship.value.vy = (ship.value.vy / speed) * MAX_SPEED
  }

  ship.value.x += ship.value.vx * dt
  ship.value.y += ship.value.vy * dt

  if (Math.abs(props.thrust.x) > 0.1 || Math.abs(props.thrust.y) > 0.1) {
    const thrustAngle = Math.atan2(props.thrust.y, props.thrust.x)
    ship.value.angle = thrustAngle + Math.PI / 2
    spawnThrustParticle()
  }

  if (ship.value.x < -50) ship.value.x = CANVAS_WIDTH + 50
  if (ship.value.x > CANVAS_WIDTH + 50) ship.value.x = -50
  if (ship.value.y < -50) ship.value.y = CANVAS_HEIGHT + 50
  if (ship.value.y > CANVAS_HEIGHT + 50) ship.value.y = -50

  checkCollisions()
  checkDocking()
  updateThrustParticles()
  updateRCSParticles()

  emit('update-stats', {
    x: ship.value.x,
    y: ship.value.y,
    vx: ship.value.vx,
    vy: ship.value.vy,
    speed: speed,
    angle: ship.value.angle,
    angularVelocity: ship.value.angularVelocity,
    angularMomentum: ship.value.angularMomentum,
    distance: getDistanceToPort(),
    dockingAngleDiff: getDockingAngleDiff()
  })
}

function applyGravityGradient(dt) {
  const dx = ship.value.x - station.value.x
  const dy = ship.value.y - station.value.y
  const r2 = dx * dx + dy * dy
  const r = Math.sqrt(r2)
  if (r < 1) return

  const a_mag = GRAVITY_MU / r2
  ship.value.vx -= (dx / r) * a_mag * dt * 0.01
  ship.value.vy -= (dy / r) * a_mag * dt * 0.01

  const shipForwardX = -Math.sin(ship.value.angle)
  const shipForwardY = Math.cos(ship.value.angle)
  const radialX = dx / r
  const radialY = dy / r

  const dot = shipForwardX * radialX + shipForwardY * radialY
  const perpX = shipForwardX - dot * radialX
  const perpY = shipForwardY - dot * radialY

  const gradientStrength = 0.00008
  const alignmentTorque = (dot - (dot > 0 ? 1 : -1)) * gradientStrength * r
  ship.value.angularMomentum += alignmentTorque * dt
}

function getDistanceToPort() {
  const dx = ship.value.x - station.value.dockingPort.x
  const dy = ship.value.y - station.value.dockingPort.y
  return Math.sqrt(dx * dx + dy * dy)
}

function getDockingAngleDiff() {
  const dpa = station.value.dockingPort.angle
  let diff = ship.value.angle - dpa
  while (diff > Math.PI) diff -= Math.PI * 2
  while (diff < -Math.PI) diff += Math.PI * 2
  return Math.abs(diff)
}

function checkDocking() {
  const dx = ship.value.x - station.value.dockingPort.x
  const dy = ship.value.y - station.value.dockingPort.y
  const distance = Math.sqrt(dx * dx + dy * dy)
  const speed = Math.sqrt(ship.value.vx ** 2 + ship.value.vy ** 2)
  const angleDiff = getDockingAngleDiff()

  if (distance < DOCKING_DISTANCE) {
    if (speed < DOCKING_SPEED && angleDiff < DOCKING_ANGLE_TOLERANCE) {
      const score = calculateScore(distance, speed, angleDiff)
      emit('docked', { score, distance, speed, angleDiff })
    } else if (speed > CRASH_SPEED) {
      emit('crashed', { speed, reason: 'speed' })
    } else if (angleDiff >= DOCKING_ANGLE_TOLERANCE) {
      emit('crashed', { speed, angleDiff, reason: 'angle' })
    }
  }
}

function checkCollisions() {
  const sh = ship.value
  for (const ob of obstacles.value) {
    if (ob.type === 'circle') {
      const dx = sh.x - ob.x
      const dy = sh.y - ob.y
      const dist = Math.sqrt(dx * dx + dy * dy)
      if (dist < ob.radius + 15) {
        emit('crashed', { reason: 'obstacle' })
        return
      }
    } else {
      if (
        sh.x > ob.x - ob.width / 2 - 15 &&
        sh.x < ob.x + ob.width / 2 + 15 &&
        sh.y > ob.y - ob.height / 2 - 15 &&
        sh.y < ob.y + ob.height / 2 + 15
      ) {
        emit('crashed', { reason: 'obstacle' })
        return
      }
    }
  }
}

function calculateScore(distance, speed, angleDiff) {
  const distanceScore = Math.max(0, 100 - distance * 2)
  const speedScore = Math.max(0, 100 - speed * 20)
  const angleScore = Math.max(0, 100 - angleDiff * 100)
  return Math.round((distanceScore + speedScore + angleScore) / 3)
}

function spawnThrustParticle() {
  const backAngle = ship.value.angle + Math.PI
  thrustParticles.value.push({
    x: ship.value.x + Math.cos(backAngle - Math.PI / 2) * 15,
    y: ship.value.y + Math.sin(backAngle - Math.PI / 2) * 15,
    vx: Math.cos(backAngle - Math.PI / 2) * (1 + Math.random() * 2) + (Math.random() - 0.5),
    vy: Math.sin(backAngle - Math.PI / 2) * (1 + Math.random() * 2) + (Math.random() - 0.5),
    life: 20 + Math.random() * 10,
    maxLife: 30,
    size: 2 + Math.random() * 3
  })
}

function spawnRCSParticle(side) {
  const off = side > 0 ? 1 : -1
  const rightAngle = ship.value.angle + Math.PI / 2
  rcsParticles.value.push({
    x: ship.value.x + Math.cos(ship.value.angle) * 10 + Math.cos(rightAngle) * off * 15,
    y: ship.value.y + Math.sin(ship.value.angle) * 10 + Math.sin(rightAngle) * off * 15,
    vx: Math.cos(rightAngle) * off * (1.5 + Math.random()) + (Math.random() - 0.5),
    vy: Math.sin(rightAngle) * off * (1.5 + Math.random()) + (Math.random() - 0.5),
    life: 12 + Math.random() * 6,
    maxLife: 18,
    size: 1.5 + Math.random() * 2
  })
}

function updateThrustParticles() {
  thrustParticles.value = thrustParticles.value.filter(p => {
    p.x += p.vx
    p.y += p.vy
    p.life--
    return p.life > 0
  })
}

function updateRCSParticles() {
  rcsParticles.value = rcsParticles.value.filter(p => {
    p.x += p.vx
    p.y += p.vy
    p.life--
    return p.life > 0
  })
}

function drawStars() {
  stars.value.forEach(star => {
    ctx.fillStyle = `rgba(255, 255, 255, ${star.brightness})`
    ctx.beginPath()
    ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2)
    ctx.fill()
  })
}

function drawObstacles() {
  obstacles.value.forEach(ob => {
    ctx.save()
    ctx.translate(ob.x, ob.y)

    if (ob.type === 'circle') {
      const grad = ctx.createRadialGradient(0, 0, 0, 0, 0, ob.radius)
      grad.addColorStop(0, '#9b2c2c')
      grad.addColorStop(1, '#5a1e1e')
      ctx.fillStyle = grad
      ctx.beginPath()
      ctx.arc(0, 0, ob.radius, 0, Math.PI * 2)
      ctx.fill()
      ctx.strokeStyle = '#f56565'
      ctx.lineWidth = 2
      ctx.stroke()
    } else {
      const grad = ctx.createLinearGradient(-ob.width / 2, 0, ob.width / 2, 0)
      grad.addColorStop(0, '#9b2c2c')
      grad.addColorStop(0.5, '#c53030')
      grad.addColorStop(1, '#9b2c2c')
      ctx.fillStyle = grad
      ctx.strokeStyle = '#f56565'
      ctx.lineWidth = 2
      ctx.beginPath()
      ctx.roundRect(-ob.width / 2, -ob.height / 2, ob.width, ob.height, 4)
      ctx.fill()
      ctx.stroke()
    }

    ctx.fillStyle = 'rgba(245, 101, 101, 0.6)'
    ctx.shadowColor = '#f56565'
    ctx.shadowBlur = 10
    ctx.font = 'bold 10px monospace'
    ctx.textAlign = 'center'
    ctx.fillText('!', 0, 4)
    ctx.shadowBlur = 0
    ctx.restore()
  })
}

function drawStation() {
  const s = station.value
  const dpa = s.dockingPort.angle

  ctx.save()
  ctx.translate(s.x, s.y)
  ctx.rotate(dpa)

  const gradient = ctx.createLinearGradient(-s.width / 2, 0, s.width / 2, 0)
  gradient.addColorStop(0, '#4a5568')
  gradient.addColorStop(0.5, '#718096')
  gradient.addColorStop(1, '#4a5568')

  ctx.fillStyle = gradient
  ctx.strokeStyle = '#2d3748'
  ctx.lineWidth = 2

  ctx.beginPath()
  ctx.roundRect(-s.width / 2, -s.height / 2, s.width, s.height, 8)
  ctx.fill()
  ctx.stroke()

  ctx.fillStyle = '#63b3ed'
  ctx.strokeStyle = '#2b6cb0'
  ctx.lineWidth = 2
  for (let i = -1; i <= 1; i += 2) {
    ctx.beginPath()
    ctx.roundRect(i * (s.width / 2 + 30), -15, 30, 30, 4)
    ctx.fill()
    ctx.stroke()
    ctx.strokeStyle = '#2b6cb0'
    ctx.beginPath()
    ctx.moveTo(i * (s.width / 2 + 15), -15)
    ctx.lineTo(i * (s.width / 2 + 15), 15)
    ctx.moveTo(i * (s.width / 2 + 30), 0)
    ctx.lineTo(i * (s.width / 2 + 60), 0)
    ctx.stroke()
  }

  ctx.fillStyle = '#1a202c'
  for (let i = 0; i < 4; i++) {
    for (let j = 0; j < 2; j++) {
      ctx.beginPath()
      ctx.roundRect(-s.width / 2 + 12 + i * 25, -s.height / 2 + 12 + j * 28, 15, 20, 2)
      ctx.fill()
    }
  }

  const portGlow = props.gameState === 'playing' ? 0.5 + Math.sin(Date.now() / 200) * 0.3 : 0
  ctx.fillStyle = `rgba(72, 187, 120, ${0.6 + portGlow})`
  ctx.shadowColor = '#48bb78'
  ctx.shadowBlur = 15
  ctx.beginPath()
  ctx.roundRect(-s.dockingPort.width / 2, s.height / 2 - 5, s.dockingPort.width, s.dockingPort.height, 3)
  ctx.fill()
  ctx.shadowBlur = 0

  ctx.strokeStyle = `rgba(72, 187, 120, 0.4)`
  ctx.lineWidth = 2
  ctx.setLineDash([4, 4])
  ctx.beginPath()
  ctx.moveTo(0, s.height / 2)
  ctx.lineTo(0, s.height / 2 + 60)
  ctx.stroke()
  ctx.setLineDash([])

  ctx.fillStyle = '#fff'
  ctx.font = 'bold 10px monospace'
  ctx.textAlign = 'center'
  ctx.fillText('ISS', 0, 5)

  ctx.restore()
}

function drawShip() {
  const sh = ship.value

  thrustParticles.value.forEach(p => {
    const alpha = p.life / p.maxLife
    ctx.fillStyle = `rgba(255, ${150 + Math.random() * 50}, 50, ${alpha})`
    ctx.beginPath()
    ctx.arc(p.x, p.y, p.size * alpha, 0, Math.PI * 2)
    ctx.fill()
  })

  rcsParticles.value.forEach(p => {
    const alpha = p.life / p.maxLife
    ctx.fillStyle = `rgba(120, 200, 255, ${alpha})`
    ctx.beginPath()
    ctx.arc(p.x, p.y, p.size * alpha, 0, Math.PI * 2)
    ctx.fill()
  })

  ctx.save()
  ctx.translate(sh.x, sh.y)
  ctx.rotate(sh.angle)

  const bodyGradient = ctx.createLinearGradient(-sh.width / 2, 0, sh.width / 2, 0)
  bodyGradient.addColorStop(0, '#e2e8f0')
  bodyGradient.addColorStop(0.5, '#f7fafc')
  bodyGradient.addColorStop(1, '#e2e8f0')

  ctx.fillStyle = bodyGradient
  ctx.strokeStyle = '#718096'
  ctx.lineWidth = 2

  ctx.beginPath()
  ctx.moveTo(0, -sh.height / 2)
  ctx.lineTo(sh.width / 2, sh.height / 3)
  ctx.lineTo(sh.width / 3, sh.height / 2)
  ctx.lineTo(-sh.width / 3, sh.height / 2)
  ctx.lineTo(-sh.width / 2, sh.height / 3)
  ctx.closePath()
  ctx.fill()
  ctx.stroke()

  ctx.fillStyle = '#63b3ed'
  ctx.strokeStyle = '#2b6cb0'
  ctx.lineWidth = 1.5
  ctx.beginPath()
  ctx.ellipse(0, -sh.height / 6, sh.width / 4, sh.height / 5, 0, 0, Math.PI * 2)
  ctx.fill()
  ctx.stroke()

  ctx.fillStyle = '#ed8936'
  ctx.strokeStyle = '#c05621'
  ctx.beginPath()
  ctx.roundRect(-sh.width / 2 - 5, sh.height / 4, 8, 12, 2)
  ctx.fill()
  ctx.stroke()
  ctx.beginPath()
  ctx.roundRect(sh.width / 2 - 3, sh.height / 4, 8, 12, 2)
  ctx.fill()
  ctx.stroke()

  ctx.fillStyle = '#4fd1c5'
  ctx.strokeStyle = '#2c7a7b'
  ctx.beginPath()
  ctx.arc(-sh.width / 2, 0, 3, 0, Math.PI * 2)
  ctx.fill()
  ctx.stroke()
  ctx.beginPath()
  ctx.arc(sh.width / 2, 0, 3, 0, Math.PI * 2)
  ctx.fill()
  ctx.stroke()

  ctx.restore()

  if (props.gameState === 'playing') {
    drawDockingGuide()
  }
}

function drawDockingGuide() {
  const sh = ship.value
  const port = station.value.dockingPort
  const distance = getDistanceToPort()
  const angleDiff = getDockingAngleDiff()

  if (distance < 150) {
    const alpha = 1 - distance / 150
    ctx.strokeStyle = angleDiff < DOCKING_ANGLE_TOLERANCE
      ? `rgba(72, 187, 120, ${alpha})`
      : `rgba(237, 137, 54, ${alpha})`
    ctx.lineWidth = 1
    ctx.setLineDash([5, 5])
    ctx.beginPath()
    ctx.moveTo(sh.x, sh.y)
    ctx.lineTo(port.x, port.y)
    ctx.stroke()
    ctx.setLineDash([])
  }
}

function drawHUD() {
  const speed = Math.sqrt(ship.value.vx ** 2 + ship.value.vy ** 2)
  const distance = getDistanceToPort()
  const angleDeg = (ship.value.angle * 180 / Math.PI).toFixed(0)
  const angVel = (ship.value.angularVelocity * 180 / Math.PI).toFixed(2)
  const angleDiff = getDockingAngleDiff()
  const angleDiffDeg = (angleDiff * 180 / Math.PI).toFixed(1)

  ctx.fillStyle = 'rgba(0, 0, 0, 0.6)'
  ctx.fillRect(10, 10, 200, 160)
  ctx.strokeStyle = '#4a5568'
  ctx.lineWidth = 1
  ctx.strokeRect(10, 10, 200, 160)

  ctx.fillStyle = '#e2e8f0'
  ctx.font = 'bold 12px monospace'
  ctx.textAlign = 'left'
  ctx.fillText(`速度: ${speed.toFixed(2)} u/s`, 20, 32)
  ctx.fillText(`距离: ${distance.toFixed(1)} px`, 20, 52)
  ctx.fillText(`姿态: ${angleDeg}°`, 20, 72)
  ctx.fillText(`角速度: ${angVel} °/s`, 20, 92)
  ctx.fillText(`角度偏差: ${angleDiffDeg}°`, 20, 112)

  let speedColor = '#48bb78'
  if (speed > DOCKING_SPEED && speed < CRASH_SPEED) speedColor = '#ecc94b'
  if (speed >= CRASH_SPEED) speedColor = '#f56565'
  ctx.fillStyle = speedColor
  ctx.fillRect(20, 122, Math.min(speed / MAX_SPEED * 170, 170), 8)
  ctx.strokeStyle = '#4a5568'
  ctx.strokeRect(20, 122, 170, 8)

  let angleColor = angleDiff < DOCKING_ANGLE_TOLERANCE ? '#48bb78' : '#ecc94b'
  ctx.fillStyle = angleColor
  ctx.fillRect(20, 140, Math.min(angleDiff / Math.PI * 170, 170), 8)
  ctx.strokeStyle = '#4a5568'
  ctx.strokeRect(20, 140, 170, 8)

  ctx.fillStyle = '#e2e8f0'
  ctx.font = '10px monospace'
  ctx.fillText('对接', 22, 133)
  ctx.fillText('撞击', 180, 133)
  ctx.fillText('对齐', 22, 158)
  ctx.fillText('失控', 180, 158)

  ctx.fillStyle = '#718096'
  ctx.textAlign = 'right'
  ctx.fillText('↑↓←→/WASD 推进  Q/E RCS 旋转', CANVAS_WIDTH - 15, CANVAS_HEIGHT - 15)
}

function draw(timestamp) {
  if (!ctx) return

  const dt = Math.min((timestamp - lastTime) / 16.67, 2)
  lastTime = timestamp

  updatePhysics(dt)

  ctx.fillStyle = '#0a0a1a'
  ctx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT)

  const nebulaGradient = ctx.createRadialGradient(
    CANVAS_WIDTH / 2, CANVAS_HEIGHT / 2, 0,
    CANVAS_WIDTH / 2, CANVAS_HEIGHT / 2, 400
  )
  nebulaGradient.addColorStop(0, 'rgba(50, 20, 80, 0.3)')
  nebulaGradient.addColorStop(1, 'rgba(10, 10, 26, 0)')
  ctx.fillStyle = nebulaGradient
  ctx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT)

  drawStars()
  drawObstacles()
  drawStation()
  drawShip()

  if (props.gameState === 'playing') {
    drawHUD()
  }

  animationId = requestAnimationFrame(draw)
}

watch(() => props.gameState, (newState, oldState) => {
  if (oldState !== 'playing' && newState === 'playing') {
    initGame()
  }
})

watch(() => props.sceneConfig, () => {
  if (props.gameState === 'playing') {
    initGame()
  }
}, { deep: true })

defineExpose({ initGame })

onMounted(() => {
  ctx = canvas.value.getContext('2d')
  initStars()
  initGame()
  lastTime = performance.now()
  animationId = requestAnimationFrame(draw)
})

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
})
</script>

<template>
  <canvas
    ref="canvas"
    :width="CANVAS_WIDTH"
    :height="CANVAS_HEIGHT"
    class="game-canvas"
  />
</template>

<style scoped>
.game-canvas {
  display: block;
  border: 2px solid #2d3748;
  border-radius: 12px;
  box-shadow: 0 0 40px rgba(99, 179, 237, 0.15), inset 0 0 60px rgba(0, 0, 0, 0.5);
}
</style>
