<script setup lang="ts">
	/** The three live actions; the click counter highlights the one being shown. */
	defineProps<{ step: number }>();

	const actions = [
		{
			kind: 'grant',
			title: 'Conceder',
			text: 'El colaborador gana un permiso que su perfil no tiene.',
		},
		{
			kind: 'revoke',
			title: 'Revocar',
			text: 'Pierde un permiso que su perfil sí da. La revocación gana.',
		},
		{
			kind: 'expire',
			title: 'Vencer',
			text: 'La excepción llega a su hora y el permiso desaparece solo.',
		},
	] as const;
</script>

<template>
	<div class="actions mt-5 grid grid-cols-3 gap-4">
		<div
			v-for="(action, i) in actions"
			:key="action.kind"
			class="anim-fade-up"
			:style="{ animationDelay: `${i * 0.25}s` }"
		>
			<div
				class="card action flex h-60 flex-col items-center p-4 text-center"
				:class="{ on: step === i + 1, off: step > 0 && step !== i + 1 }"
			>
				<svg
					viewBox="0 0 80 80"
					class="h-24 w-24 shrink-0"
					aria-hidden="true"
				>
					<circle cx="40" cy="40" r="32" class="track" />
					<circle
						cx="40"
						cy="40"
						r="32"
						class="ring"
						:class="action.kind"
					/>
					<path
						v-if="action.kind === 'grant'"
						d="M40 26 v28 M26 40 h28"
						class="glyph pop"
					/>
					<path
						v-else-if="action.kind === 'revoke'"
						d="M29 29 l22 22 M51 29 l-22 22"
						class="glyph pop"
					/>
					<path
						v-else
						d="M30 25 h20 l-20 30 h20 l-20 -30"
						class="glyph flip"
					/>
				</svg>
				<div class="mt-2 text-xl font-bold text-ink">
					{{ i + 1 }} · {{ action.title }}
				</div>
				<div class="mt-1 text-sm text-ink/80">{{ action.text }}</div>
			</div>
		</div>
	</div>
</template>

<style scoped>
	.action {
		transition: all 0.5s ease;
	}

	.action.on {
		transform: scale(1.05);
		outline: 3px solid var(--inacap-red);
	}

	.action.off {
		opacity: 0.4;
	}

	.action.off:hover {
		opacity: 1;
	}

	.track,
	.ring,
	.glyph {
		fill: none;
		stroke-width: 6;
		stroke-linecap: round;
		stroke-linejoin: round;
	}

	.track {
		stroke: color-mix(in srgb, var(--inacap-navy) 12%, transparent);
	}

	.ring {
		stroke: var(--inacap-red);
		stroke-dasharray: 202;
		transform-origin: 40px 40px;
		transform: rotate(-90deg);
	}

	.action:is(.on, :hover) .ring.grant {
		animation: fill-up 2.6s ease-in-out infinite;
	}

	.action:is(.on, :hover) .ring.revoke {
		animation: fill-up 2.6s ease-in-out infinite reverse;
	}

	.action:is(.on, :hover) .ring.expire {
		animation: fill-up 5s linear infinite reverse;
	}

	.glyph {
		stroke: var(--inacap-navy);
	}

	.pop,
	.flip {
		transform-origin: 40px 40px;
	}

	.action:is(.on, :hover) .pop {
		animation: beat 2.6s ease-in-out infinite;
	}

	.action:is(.on, :hover) .flip {
		animation: flip 2.5s ease-in-out infinite;
	}

	/* With the pointer over a card, the others stop even if a click marked one. */
	.actions:has(.action:hover) .action:not(:hover) :is(.ring, .pop, .flip) {
		animation: none;
	}

	@keyframes fill-up {
		from {
			stroke-dashoffset: 202;
		}

		to {
			stroke-dashoffset: 0;
		}
	}

	@keyframes beat {
		50% {
			transform: scale(1.2);
		}
	}

	@keyframes flip {
		0%,
		60% {
			transform: rotate(0);
		}

		100% {
			transform: rotate(180deg);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.action :is(.ring, .pop, .flip) {
			animation: none !important;
		}

		.action {
			transition: none;
		}
	}
</style>
