<script setup lang="ts">
	/** Small looping illustration for each daily pain. */
	defineProps<{ kind: 'boxes' | 'password' | 'revoke' | 'windows' }>();
</script>

<template>
	<svg viewBox="0 0 120 80" class="h-20 w-30 shrink-0" aria-hidden="true">
		<template v-if="kind === 'boxes'">
			<g v-for="n in 12" :key="n">
				<rect
					:x="10 + ((n - 1) % 4) * 27"
					:y="6 + Math.floor((n - 1) / 4) * 25"
					width="18"
					height="18"
					rx="4"
					class="frame"
				/>
				<path
					:d="`M${14 + ((n - 1) % 4) * 27} ${15 + Math.floor((n - 1) / 4) * 25} l4 4 l7 -8`"
					class="tick"
					:style="{ animationDelay: `${n * 0.28}s` }"
				/>
			</g>
		</template>
		<template v-else-if="kind === 'windows'">
			<g class="win-left">
				<rect
					x="6"
					y="10"
					width="52"
					height="48"
					rx="6"
					class="frame"
				/>
				<path d="M6 23 h52 M14 35 h34 M14 45 h24" class="frame" />
			</g>
			<g class="win-right">
				<rect
					x="62"
					y="10"
					width="52"
					height="48"
					rx="6"
					class="frame"
				/>
				<path d="M62 23 h52 M70 35 h24 M70 45 h36" class="frame" />
			</g>
			<circle cx="60" cy="70" r="6" class="eye" />
		</template>
		<template v-else-if="kind === 'revoke'">
			<circle cx="60" cy="40" r="32" class="frame" />
			<line x1="60" y1="40" x2="60" y2="18" class="hand" />
			<line x1="60" y1="40" x2="74" y2="46" class="frame" />
			<text x="102" y="24" class="mark">?</text>
		</template>
		<template v-else>
			<rect x="4" y="24" width="112" height="32" rx="8" class="frame" />
			<text x="60" y="45" class="secret hidden-text">••••••••••</text>
			<text x="60" y="45" class="secret plain-text">juan.perez</text>
		</template>
	</svg>
</template>

<style scoped>
	.frame {
		fill: none;
		stroke: var(--inacap-navy);
		stroke-width: 2;
		stroke-linecap: round;
	}

	.tick,
	.hand {
		fill: none;
		stroke: var(--inacap-red);
		stroke-width: 3;
		stroke-linecap: round;
		stroke-linejoin: round;
	}

	.tick {
		stroke-dasharray: 20;
		animation: draw 4.6s ease infinite both;
	}

	.hand {
		transform-origin: 60px 40px;
		animation: spin 3s linear infinite;
	}

	.mark {
		font-size: 24px;
		font-weight: 800;
		fill: var(--inacap-red);
	}

	.eye {
		fill: var(--inacap-red);
		animation: scan 2.4s ease-in-out infinite;
	}

	.win-left {
		animation: nudge-right 2.4s ease-in-out infinite;
	}

	.win-right {
		animation: nudge-left 2.4s ease-in-out infinite;
	}

	.secret {
		text-anchor: middle;
		font-size: 16px;
		font-weight: 700;
		font-family: ui-monospace, monospace;
		fill: var(--inacap-red-dark);
	}

	.hidden-text {
		animation: swap-out 3.6s steps(1) infinite;
	}

	.plain-text {
		animation: swap-in 3.6s steps(1) infinite;
	}

	@keyframes draw {
		0% {
			stroke-dashoffset: 20;
			opacity: 0;
		}

		8% {
			stroke-dashoffset: 0;
			opacity: 1;
		}

		85% {
			opacity: 1;
		}

		100% {
			stroke-dashoffset: 0;
			opacity: 0;
		}
	}

	@keyframes spin {
		to {
			transform: rotate(360deg);
		}
	}

	@keyframes scan {
		0%,
		100% {
			transform: translateX(-28px);
		}

		50% {
			transform: translateX(28px);
		}
	}

	@keyframes nudge-right {
		50% {
			transform: translateX(3px);
		}
	}

	@keyframes nudge-left {
		50% {
			transform: translateX(-3px);
		}
	}

	@keyframes swap-out {
		0% {
			opacity: 1;
		}

		50% {
			opacity: 0;
		}
	}

	@keyframes swap-in {
		0% {
			opacity: 0;
		}

		50% {
			opacity: 1;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.tick,
		.hand,
		.eye,
		.win-left,
		.win-right,
		.hidden-text,
		.plain-text {
			animation: none;
		}

		.plain-text {
			opacity: 0;
		}
	}
</style>
