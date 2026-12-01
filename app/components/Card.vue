<template>
	<a
		:style="{
			animationDelay: `${delay}ms`,
		}"
		:href="url"
		target="_blank"
		rel="noopener noreferrer"
		:aria-label="`${title}: ${description}`"
		@mousemove="updateGlow"
		@mouseleave="resetGlow"
		class="card-enter card motion-reduce:animate-none motion-reduce:opacity-100 block rounded-3xl text-center focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-[#302C80]/30"
	>
		<div aria-hidden="true" class="card-rim absolute inset-0 rounded-3xl bg-[#ddd6ff]"></div>
		<div class="card-content relative z-10 flex h-full flex-col items-center overflow-hidden rounded-3xl bg-white p-7 pb-8">
			<div
				class="card-glow pointer-events-none absolute inset-0"
				:style="glowStyle"
			></div>

			<img
				:src="image"
				:alt="title"
				class="card-logo relative z-10 mb-4 h-28 w-28 select-none object-contain"
			/>

			<h3 class="card-title relative z-10 mb-4 text-2xl font-semibold" :style="{ color: '#302C80' }">
				{{ title }}
			</h3>

			<div class="fade-line relative z-10 mb-4 h-px w-full"></div>

			<p class="card-description relative z-10 text-base leading-snug" :style="{ color: '#545569' }">
				{{ description }}
			</p>
		</div>
	</a>
</template>

<script setup lang="ts">
const props = withDefaults(defineProps<{
	image: string
	title: string
	description: string
	url: string
	delay?: number
}>(), {
	delay: 0,
})

const glowX = ref(50)
const glowY = ref(50)
let targetX = 50
let targetY = 50
let animationFrame: number | undefined

const glowStyle = computed(() => ({
	animationDelay: `${props.delay}ms`,
	'--glow-x': `${glowX.value}%`,
	'--glow-y': `${glowY.value}%`,
}))

function animateGlow() {
	const smoothing = 0.18
	glowX.value += (targetX - glowX.value) * smoothing
	glowY.value += (targetY - glowY.value) * smoothing

	if (Math.abs(targetX - glowX.value) > 0.1 || Math.abs(targetY - glowY.value) > 0.1) {
		animationFrame = requestAnimationFrame(animateGlow)
		return
	}

	glowX.value = targetX
	glowY.value = targetY
	animationFrame = undefined
}

function updateGlow(event: MouseEvent) {
	const { left, top, width, height } = event.currentTarget.getBoundingClientRect()
	targetX = ((event.clientX - left) / width) * 100
	targetY = ((event.clientY - top) / height) * 100

	if (!animationFrame) {
		animationFrame = requestAnimationFrame(animateGlow)
	}
}

function resetGlow() {
	targetX = 50
	targetY = 50
}

onBeforeUnmount(() => {
	if (animationFrame) {
		cancelAnimationFrame(animationFrame)
	}
})
</script>

<style scoped>
.card-enter {
	animation: card-enter 0.6s cubic-bezier(0.4, 0, 0.2, 1) backwards;
}

.card {
	position: relative;
	box-shadow: 0 12px 24px -20px rgb(48 44 128 / 45%);
	isolation: isolate;
	transition:
		transform 280ms cubic-bezier(0.22, 1, 0.36, 1),
		box-shadow 280ms cubic-bezier(0.22, 1, 0.36, 1);
	will-change: transform;
}

.card:hover,
.card:focus-visible {
	transform: translate3d(0, -6px, 0);
	box-shadow: 0 22px 34px -20px rgb(48 44 128 / 55%);
}

.card-rim {
	transform: translateY(4px);
	transition: transform 280ms cubic-bezier(0.22, 1, 0.36, 1);
}

.card:hover .card-rim,
.card:focus-visible .card-rim {
	transform: translateY(7px);
}

.card-glow {
	opacity: 0;
	background:
		radial-gradient(
			ellipse 105% 85% at var(--glow-x) var(--glow-y),
			rgb(215 205 255 / 70%) 0%,
			rgb(232 226 255 / 42%) 42%,
			transparent 76%
		),
		radial-gradient(
			ellipse 70% 70% at calc(var(--glow-x) - 24%) calc(var(--glow-y) + 30%),
			rgb(245 243 255 / 75%) 0%,
			transparent 72%
		),
		linear-gradient(135deg, rgb(247 245 255 / 55%), transparent 62%);
	transition: opacity 220ms ease;
}

.card:hover .card-glow,
.card:focus-visible .card-glow {
	opacity: 1;
}

.card-logo,
.card-title,
.card-description,
.fade-line {
	transition: transform 280ms cubic-bezier(0.22, 1, 0.36, 1);
}

.card:hover .card-logo,
.card:focus-visible .card-logo {
	transform: translateY(-3px) scale(1.055) rotate(1.5deg);
}

.card:hover .card-title,
.card:focus-visible .card-title {
	transform: translateY(-2px);
}

.card:hover .fade-line,
.card:focus-visible .fade-line {
	transform: scaleX(0.9);
}

.card:hover .card-description,
.card:focus-visible .card-description {
	transform: translateY(1px);
}

@media (prefers-reduced-motion: reduce) {
	.card,
	.card-glow,
	.card-rim,
	.card-logo,
	.card-title,
	.card-description,
	.fade-line {
		transition: none;
	}
}

@keyframes card-enter {
	from {
		opacity: 0;
		transform: translateY(20px);
	}

	to {
		opacity: 1;
		transform: translateY(0);
	}
}

.fade-line {
	background: linear-gradient(
		to right,
		transparent,
		#ddd6ff 25%,
		#ddd6ff 75%,
		transparent
	);
}
</style>
