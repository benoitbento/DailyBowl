<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import './style.css'

const canvas = ref(null)
const namesInput = ref('Membre 1\nMembre 2\nMembre 3\nMembre 4\nMembre 5')
const players = ref([])
const plushes = ref([])
const results = ref([])
const busy = ref(false)
const soundOn = ref(true)
const hint = ref('Choisissez vos joueurs, puis tentez votre chance !')
const soundStatus = ref('')
const bannerMessage = ref('')
const bannerVisible = ref(false)
const launchDisabled = computed(() => busy.value || (players.value.length > 0 && plushes.value.length === 0))
const counter = computed(() => {
	if (!results.value.length) return 'Personne n’a encore été tiré au sort.'
	const plural = players.value.length === 1 ? '' : 's'
	return `${results.value.length} / ${players.value.length} personne${plural} passée${plural}`
})

const W = 900
const H = 560
const floorY = 480
const colors = ['#ff86ae', '#ffd45e', '#79dcea', '#a98bea', '#8ee0a4', '#ff9e67', '#f59ee8', '#83a9ff']
const soundsUrl = 'https://api.github.com/repos/2ec0b4/kaamelott-soundboard/contents/sounds'

let ctx
let audio = null
let kaamelottSoundsReady
let kaamelottQueue = []
let kaamelottAudio = null
let lastKaamelottSoundUrl = null
let claw = { x: 170, y: 115 }
let phase = 'idle'
let target = null
let prize = null
let failures = 0
let phaseAt = 0
let particles = []
let bannerTimer
let animationFrame = 0
let lastFrame = 0

const rand = (min, max) => min + Math.random() * (max - min)

function layout() {
	const sorted = players.value.filter(player => !player.won)
	const cols = 9
	sorted.forEach((player, index) => {
		const row = Math.floor(index / cols)
		const col = index % cols
		player.x = 115 + col * 83 + (row % 2 ? 25 : 0)
		player.y = floorY - 37 - row * 69
		player.r = 34
		player.fallV = 0
		player.falling = false
	})
	plushes.value = sorted
}

function setPlayers() {
	if (busy.value) return
	const list = [...new Set(namesInput.value.split(/\r?\n/).map(name => name.trim()).filter(Boolean))]
	players.value = list.map((name, index) => ({
		name,
		color: colors[index % colors.length],
		won: false,
		x: 0,
		y: 0,
		r: 34,
		falling: false
	}))
	results.value = []
	failures = 0
	layout()
	hint.value = list.length ? 'La pince n’attend que vous…' : 'Ajoutez au moins un prénom pour jouer.'
	draw()
}

function audioContext() {
	if (!audio) audio = new (window.AudioContext || window.webkitAudioContext)()
	if (audio.state === 'suspended') audio.resume()
	return audio
}

function tone(freq, duration = 0.09, type = 'square', volume = 0.035, when = 0) {
	if (!soundOn.value) return
	try {
		const context = audioContext()
		const oscillator = context.createOscillator()
		const gain = context.createGain()
		oscillator.type = type
		oscillator.frequency.setValueAtTime(freq, context.currentTime + when)
		gain.gain.setValueAtTime(volume, context.currentTime + when)
		gain.gain.exponentialRampToValueAtTime(0.001, context.currentTime + when + duration)
		oscillator.connect(gain)
		gain.connect(context.destination)
		oscillator.start(context.currentTime + when)
		oscillator.stop(context.currentTime + when + duration)
	} catch (error) {
		console.error('Impossible de jouer le son de la pince.', error)
	}
}

async function getSounds() {
	const response = await fetch(soundsUrl)
	if (!response.ok) throw new Error(`GitHub API responded with ${response.status}`)
	const files = await response.json()
	if (!Array.isArray(files)) throw new Error('GitHub API returned an invalid sounds list')
	return files
		.filter(file => typeof file.name === 'string' && file.name.endsWith('.mp3') && typeof file.download_url === 'string')
		.map(file => ({ name: file.name, url: file.download_url }))
}

function playNextKaamelott() {
	if (!soundOn.value || kaamelottAudio || !kaamelottQueue.length) return
	const sound = kaamelottQueue.shift()
	const player = new Audio(sound.url)
	kaamelottAudio = player
	const finish = error => {
		if (kaamelottAudio !== player) return
		if (error) {
			console.error(`Unable to play Kaamelott sound "${sound.name}"`, error)
			soundStatus.value = 'Un extrait Kaamelott n’a pas pu être lu. Vérifiez votre connexion audio.'
		}
		kaamelottAudio = null
		playNextKaamelott()
	}
	player.addEventListener('ended', () => finish(), { once: true })
	player.addEventListener('error', () => finish(player.error || new Error('Audio playback failed')), { once: true })
	player.play().catch(error => finish(error))
}

async function playRandomKaamelott() {
	if (!soundOn.value) return
	const sounds = await kaamelottSoundsReady
	if (!soundOn.value || !sounds.length) return
	const choices = sounds.length > 1
		? sounds.filter(sound => sound.url !== lastKaamelottSoundUrl)
		: sounds
	const sound = choices[Math.floor(Math.random() * choices.length)]
	lastKaamelottSoundUrl = sound.url
	kaamelottQueue.push(sound)
	playNextKaamelott()
}

function soundMove() {
	tone(480, 0.045, 'square', 0.018)
}

function victorySound() {
	;[523, 659, 784, 1047].forEach((note, index) => tone(note, 0.22, 'triangle', 0.045, index * 0.13))
}

function roundRect(x, y, width, height, radius, fill, stroke) {
	ctx.beginPath()
	ctx.roundRect(x, y, width, height, radius)
	if (fill) {
		ctx.fillStyle = fill
		ctx.fill()
	}
	if (stroke) {
		ctx.strokeStyle = stroke
		ctx.lineWidth = 3
		ctx.stroke()
	}
}

function drawMachine() {
	const gradient = ctx.createLinearGradient(0, 0, 0, H)
	gradient.addColorStop(0, '#e9ffff')
	gradient.addColorStop(1, '#b4edf4')
	ctx.fillStyle = gradient
	ctx.fillRect(0, 0, W, H)

	roundRect(29, 23, 842, 475, 25, '#ffffff8a', '#ffffff')
	ctx.fillStyle = '#ffe9f2'
	ctx.fillRect(40, 40, 820, 18)
	for (let x = 58; x < 855; x += 38) {
		ctx.fillStyle = x % 76 ? '#ff8ab5' : '#ffd765'
		ctx.beginPath()
		ctx.arc(x, 49, 5, 0, Math.PI * 2)
		ctx.fill()
	}
	ctx.fillStyle = '#fff'
	ctx.fillRect(43, 65, 814, 404)
	ctx.fillStyle = '#d9f7fa'
	ctx.fillRect(45, 68, 810, 398)

	roundRect(737, 383, 105, 82, 12, '#8762b5', '#68429b')
	roundRect(749, 393, 81, 62, 8, '#38294e')
	ctx.fillStyle = '#b49ae0'
	ctx.fillRect(745, 461, 88, 9)
	ctx.fillStyle = '#fff5bf'
	ctx.font = 'bold 14px Trebuchet MS'
	ctx.textAlign = 'center'
	ctx.fillText('SORTIE ✨', 789, 379)

	ctx.fillStyle = '#7852a5'
	ctx.fillRect(80, 76, 670, 10)
	ctx.fillStyle = '#b99be2'
	ctx.fillRect(80, 76, 670, 3)
	ctx.fillStyle = '#ff82ae'
	ctx.fillRect(30, 497, 840, 48)
	ctx.fillStyle = '#ffb6d0'
	ctx.fillRect(43, 501, 814, 8)
	ctx.fillStyle = '#fff'
	ctx.font = '900 20px Trebuchet MS'
	ctx.fillText('★  DAILY SCRUM PRIZE ★', 450, 529)
	ctx.fillStyle = '#ffd75e'
	ctx.beginPath()
	ctx.arc(800, 520, 8, 0, Math.PI * 2)
	ctx.fill()
	ctx.fillStyle = '#7be1ea'
	ctx.beginPath()
	ctx.arc(824, 520, 8, 0, Math.PI * 2)
	ctx.fill()
}

function drawPlush(player) {
	ctx.save()
	ctx.translate(player.x, player.y)
	ctx.fillStyle = '#523c6930'
	ctx.beginPath()
	ctx.ellipse(0, player.r + 1, player.r * 0.86, 7, 0, 0, Math.PI * 2)
	ctx.fill()
	ctx.fillStyle = player.color
	ctx.beginPath()
	ctx.arc(-player.r * 0.58, -player.r * 0.64, player.r * 0.32, 0, Math.PI * 2)
	ctx.arc(player.r * 0.58, -player.r * 0.64, player.r * 0.32, 0, Math.PI * 2)
	ctx.fill()
	ctx.beginPath()
	ctx.arc(0, 0, player.r, 0, Math.PI * 2)
	ctx.fill()
	ctx.lineWidth = 3
	ctx.strokeStyle = '#ffffff'
	ctx.stroke()
	ctx.fillStyle = '#ffffff55'
	ctx.beginPath()
	ctx.ellipse(-11, -15, 8, 5, -0.5, 0, Math.PI * 2)
	ctx.fill()
	ctx.fillStyle = '#39234d'
	ctx.beginPath()
	ctx.arc(-10, -2, 3, 0, Math.PI * 2)
	ctx.arc(10, -2, 3, 0, Math.PI * 2)
	ctx.fill()
	ctx.strokeStyle = '#39234d'
	ctx.lineWidth = 2
	ctx.beginPath()
	ctx.arc(0, 5, 6, 0.2, Math.PI - 0.2)
	ctx.stroke()

	const label = player.name.length > 12 ? `${player.name.slice(0, 11)}…` : player.name
	ctx.font = 'bold 11px Trebuchet MS'
	const labelWidth = Math.max(42, ctx.measureText(label).width + 12)
	roundRect(-labelWidth / 2, player.r - 8, labelWidth, 17, 7, '#fff')
	ctx.fillStyle = '#4b315e'
	ctx.textAlign = 'center'
	ctx.textBaseline = 'middle'
	ctx.fillText(label, 0, player.r + 0.5)
	ctx.restore()
}

function drawClaw() {
	const { x, y } = claw
	ctx.strokeStyle = '#674392'
	ctx.lineWidth = 6
	ctx.lineCap = 'round'
	ctx.beginPath()
	ctx.moveTo(x, 84)
	ctx.lineTo(x, y)
	ctx.stroke()
	ctx.fillStyle = '#f8c849'
	ctx.beginPath()
	ctx.arc(x, 85, 11, 0, Math.PI * 2)
	ctx.fill()
	ctx.strokeStyle = '#674392'
	ctx.lineWidth = 3
	ctx.stroke()
	ctx.fillStyle = '#ffb9d1'
	ctx.beginPath()
	ctx.roundRect(x - 22, y - 4, 44, 17, 7)
	ctx.fill()
	ctx.strokeStyle = '#674392'
	ctx.lineWidth = 3
	ctx.stroke()

	const open = ['lower', 'position', 'idle', 'deliverDrop'].includes(phase)
	ctx.strokeStyle = '#674392'
	ctx.lineWidth = 5
	ctx.beginPath()
	ctx.moveTo(x - 15, y + 8)
	ctx.quadraticCurveTo(x - 26, y + 20, x + (open ? -30 : -12), y + 32)
	ctx.moveTo(x + 15, y + 8)
	ctx.quadraticCurveTo(x + 26, y + 20, x + (open ? 30 : 12), y + 32)
	ctx.stroke()
	if (target && ['lift', 'fakeLift', 'deliverMove', 'deliverLower'].includes(phase)) {
		drawPlush({ ...target, x, y: y + 36, r: 27 })
	}
}

function drawParticles() {
	particles = particles.filter(particle => particle.life > 0)
	particles.forEach(particle => {
		particle.x += particle.vx
		particle.y += particle.vy
		particle.vy += particle.g
		particle.rot += particle.vr
		particle.life--
		ctx.save()
		ctx.translate(particle.x, particle.y)
		ctx.rotate(particle.rot)
		ctx.fillStyle = particle.color
		ctx.fillRect(-particle.size / 2, -particle.size / 2, particle.size, particle.size * 0.65)
		ctx.restore()
	})
}

function draw() {
	if (!ctx) return
	ctx.clearRect(0, 0, W, H)
	drawMachine()
	const carried = ['lift', 'fakeLift', 'deliverMove', 'deliverLower'].includes(phase)
	plushes.value.filter(player => !(player === target && carried) && player !== prize).forEach(drawPlush)
	if (prize) drawPlush(prize)
	drawClaw()
	drawParticles()
}

function showBanner(text) {
	bannerMessage.value = text
	bannerVisible.value = true
	clearTimeout(bannerTimer)
	bannerTimer = setTimeout(() => {
		bannerVisible.value = false
	}, 2800)
}

function confetti() {
	for (let index = 0; index < 115; index++) {
		particles.push({
			x: rand(340, 570),
			y: rand(110, 280),
			vx: rand(-5, 5),
			vy: rand(-8, -2),
			g: rand(0.12, 0.22),
			life: rand(65, 110),
			size: rand(4, 9),
			color: colors[index % colors.length],
			rot: rand(0, 6),
			vr: rand(-0.15, 0.15)
		})
	}
}

function start() {
	if (busy.value) return
	if (!players.value.length) {
		hint.value = 'Ajoutez au moins un prénom pour lancer la pince !'
		return
	}
	if (!plushes.value.length) {
		hint.value = 'Tout le monde est passé ! Faites Reset pour rejouer.'
		return
	}
	prize = null
	busy.value = true
	failures = 0
	hint.value = 'La pince cherche sa victime… 🕵️'
	pickTarget()
}

function pickTarget() {
	if (!plushes.value.length) {
		finishGame()
		return
	}
	target = plushes.value[Math.floor(Math.random() * plushes.value.length)]
	phase = 'move'
	phaseAt = performance.now()
	claw.dest = target.x
	soundMove()
}

function finishGame() {
	busy.value = false
	phase = 'idle'
	target = null
	hint.value = 'Tout le monde est passé : bravo l’équipe !'
}

function fakeDrop() {
	phase = 'fakeLift'
	phaseAt = performance.now()
	hint.value = ['Oups, elle a glissé ! 😱', 'Trop lourd, on recommence ! 💦', 'La pince a les mains moites… 😅'][Math.floor(Math.random() * 3)]
	tone(180, 0.2, 'sawtooth', 0.04)
}

function success(winner) {
	playRandomKaamelott()
	winner.won = true
	plushes.value = plushes.value.filter(player => player !== winner)
	results.value.push({ name: winner.name, score: Math.floor(rand(10, 101)) })
	phase = 'celebrate'
	phaseAt = performance.now()
	claw.y = 115
	claw.x = 790
	confetti()
	victorySound()
	showBanner(`🎉 C’est au tour de ${winner.name} ! 🎉`)
	hint.value = 'Le suspense était insoutenable !'
}

function update(now, dt) {
	if (phase === 'move') {
		const dx = claw.dest - claw.x
		claw.x += Math.sign(dx) * Math.min(Math.abs(dx), dt * 0.34)
		if (Math.abs(dx) < 4) {
			phase = 'position'
			phaseAt = now
		}
	} else if (phase === 'position' && now - phaseAt > 360) {
		phase = 'lower'
		phaseAt = now
		tone(260, 0.16, 'triangle', 0.04)
	} else if (phase === 'lower') {
		claw.y = Math.min(target.y - 36, claw.y + dt * 0.22)
		if (claw.y >= target.y - 36) {
			phase = 'grab'
			phaseAt = now
		}
	} else if (phase === 'grab' && now - phaseAt > 520) {
		const fails = Math.random() < 0.36 && failures < 2
		if (fails) {
			failures++
			phase = 'lift'
			claw.y = Math.max(115, claw.y - dt * 0.24)
			if (claw.y <= 116) fakeDrop()
		} else {
			phase = 'lift'
		}
	} else if (phase === 'lift') {
		claw.y = Math.max(115, claw.y - dt * 0.23)
		if (claw.y <= 115) {
			if (failures < 2 && Math.random() < 0.36) {
				failures++
				fakeDrop()
			} else {
				phase = 'deliverMove'
				claw.dest = 789
			}
		}
	} else if (phase === 'deliverMove') {
		const dx = claw.dest - claw.x
		claw.x += Math.sign(dx) * Math.min(Math.abs(dx), dt * 0.34)
		if (Math.abs(dx) < 4) phase = 'deliverLower'
	} else if (phase === 'deliverLower') {
		claw.y = Math.min(388, claw.y + dt * 0.22)
		if (claw.y >= 388) {
			phase = 'deliverDrop'
			phaseAt = now
			prize = target
			prize.x = claw.x
			prize.y = claw.y + 36
			prize.r = 27
			prize.fallV = 0
			target = null
			tone(360, 0.12, 'triangle', 0.04)
		}
	} else if (phase === 'deliverDrop') {
		prize.fallV += 0.45
		prize.y += prize.fallV
		if (prize.y >= 430) {
			prize.y = 430
			prize.fallV = 0
			success(prize)
		}
	} else if (phase === 'fakeLift') {
		if (now - phaseAt > 250) {
			const droppedPlayer = target
			droppedPlayer.falling = true
			droppedPlayer.fallV = 1
			droppedPlayer.y = Math.max(droppedPlayer.y, claw.y + 36)
			target = null
			phase = 'drop'
			phaseAt = now
			tone(120, 0.18, 'triangle', 0.05)
		}
	} else if (phase === 'drop') {
		const droppedPlayer = plushes.value.find(player => player.falling)
		if (droppedPlayer) {
			droppedPlayer.fallV += 0.75
			droppedPlayer.y += droppedPlayer.fallV
			if (droppedPlayer.y >= floorY - droppedPlayer.r) {
				droppedPlayer.y = floorY - droppedPlayer.r
				droppedPlayer.fallV *= -0.42
				if (Math.abs(droppedPlayer.fallV) < 2) {
					droppedPlayer.fallV = 0
					droppedPlayer.falling = false
					layout()
					phase = 'retry'
					phaseAt = now
				}
			}
		} else {
			phase = 'retry'
			phaseAt = now
		}
	} else if (phase === 'retry' && now - phaseAt > 420) {
		claw.y = 115
		pickTarget()
	} else if (phase === 'celebrate' && now - phaseAt > 2100) {
		if (plushes.value.length) {
			phase = 'idle'
			target = null
			busy.value = false
			hint.value = 'Prêt·e pour le prochain tour ?'
		} else {
			finishGame()
		}
	}
}

function loop(now) {
	const dt = Math.min(now - lastFrame, 34)
	lastFrame = now
	if (busy.value) update(now, dt)
	draw()
	animationFrame = requestAnimationFrame(loop)
}

function reset() {
	busy.value = false
	phase = 'idle'
	target = null
	prize = null
	claw = { x: 170, y: 115 }
	failures = 0
	bannerVisible.value = false
	clearTimeout(bannerTimer)
	setPlayers()
}

function toggleSound() {
	soundOn.value = !soundOn.value
	if (soundOn.value) {
		tone(650, 0.1, 'triangle')
	} else {
		kaamelottQueue = []
		if (kaamelottAudio) {
			kaamelottAudio.pause()
			kaamelottAudio = null
		}
	}
}

onMounted(() => {
	ctx = canvas.value?.getContext('2d')
	if (!ctx) throw new Error('The game canvas is not available')
	setPlayers()
	lastFrame = performance.now()
	animationFrame = requestAnimationFrame(loop)
	kaamelottSoundsReady = getSounds()
		.then(sounds => {
			if (!sounds.length) throw new Error('GitHub API returned no MP3 sounds')
			return sounds
		})
		.catch(error => {
			console.error('Unable to load Kaamelott sounds from GitHub', error)
			soundStatus.value = 'Impossible de charger les extraits Kaamelott. La partie reste disponible sans eux.'
			return []
		})
})

onBeforeUnmount(() => {
	cancelAnimationFrame(animationFrame)
	clearTimeout(bannerTimer)
	if (kaamelottAudio) kaamelottAudio.pause()
})
</script>

<template>
	<main class="app">
		<header class="top">
			<div class="brand">
				<h1>🎀 La pince à Scrum !</h1>
				<p>Le Daily commence… qui va parler en premier ?</p>
			</div>
			<div class="pill">🧸 Arcade du Daily</div>
		</header>

		<div class="layout">
			<section class="machine-card" aria-label="Machine à pince">
				<div class="machine-frame">
					<div class="canvas-wrap">
						<canvas id="game" ref="canvas" width="900" height="560" aria-label="Machine à pince avec les peluches de l’équipe"></canvas>
					</div>
				</div>
				<div class="machine-controls">
					<button id="launch" class="btn" :disabled="launchDisabled" @click="start">🕹️ LANCER LA PINCE !</button>
					<button id="sound" class="btn sound" :aria-pressed="soundOn" @click="toggleSound">
						{{ soundOn ? '🔊 Son : ON' : '🔇 Son : OFF' }}
					</button>
					<button id="reset" class="btn secondary" @click="reset">↻ Reset</button>
				</div>
				<p class="hint" id="hint">{{ hint }}</p>
				<p v-if="soundStatus" id="sound-status" class="sound-status" role="status" aria-live="polite">{{ soundStatus }}</p>
			</section>

			<aside class="panel">
				<h2>👯 Les joueurs</h2>
				<p>Un prénom par ligne. Modifiez la liste avant de lancer la partie.</p>
				<textarea id="names" v-model="namesInput" aria-label="Prénoms de l'équipe"></textarea>
				<div class="row">
					<button id="apply" class="btn secondary" @click="setPlayers">Mettre à jour</button>
				</div>
				<div class="divider"></div>
				<h2>🏆 Ordre de passage</h2>
				<p id="counter">{{ counter }}</p>
				<ol id="results" class="results">
					<li v-if="!results.length" class="empty">Les heureux élus apparaîtront ici…</li>
					<li v-for="(result, index) in results" :key="`${result.name}-${index}`">
						<span class="rank">{{ index + 1 }}</span>
						<span>{{ result.name }}</span>
						<span class="score">⭐ {{ result.score }} pts</span>
					</li>
				</ol>
			</aside>
		</div>
	</main>
	<div id="banner" class="banner" :class="{ show: bannerVisible }" role="status" aria-live="polite">{{ bannerMessage }}</div>
</template>
