<script setup lang="ts">
	import { computed } from 'vue';

	/** An account travelling between states; each click applies one rule. */
	const props = defineProps<{ step: number }>();

	const rules = [
		{
			icon: 'i-mdi-domain',
			text: 'Active Directory informa una salida: baja y cierre de sesión.',
		},
		{
			icon: 'i-mdi-restore',
			text: 'Informa que volvió: revive solo lo que dio de baja el directorio.',
		},
		{
			icon: 'i-mdi-hand-back-right-outline',
			text: 'Baja manual: pide motivo y no se revierte sola.',
		},
		{
			icon: 'i-mdi-shield-lock-outline',
			text: 'Cuentas protegidas y lotes sospechosos: no se aplican.',
		},
	];

	const state = computed(() => {
		if (props.step === 1) return 'ad';
		return props.step === 3 ? 'manual' : 'active';
	});
	const positions = { active: 140, ad: 480, manual: 780 };
</script>

<template>
	<svg
		viewBox="0 0 920 150"
		class="w-full"
		role="img"
		aria-label="Estados de una cuenta: activa, baja por directorio y baja manual"
	>
		<path d="M230 56 H390" class="wire" />
		<path d="M390 90 H230" class="wire" />
		<path d="M140 34 C 300 -4, 620 -4, 780 34" class="wire" />
		<g :class="{ lit: state === 'active' }" class="node">
			<rect x="50" y="34" width="180" height="76" rx="16" />
			<text x="140" y="80">Activa</text>
		</g>
		<g :class="{ lit: state === 'ad' }" class="node">
			<rect x="390" y="34" width="180" height="76" rx="16" />
			<text x="480" y="80">Baja por AD</text>
		</g>
		<g :class="{ lit: state === 'manual' }" class="node">
			<rect x="690" y="34" width="180" height="76" rx="16" />
			<text x="780" y="80">Baja manual</text>
		</g>
		<g
			class="token"
			:style="{ transform: `translateX(${positions[state]}px)` }"
		>
			<circle cx="0" cy="130" r="11" />
			<circle cx="0" cy="130" r="11" class="halo" />
		</g>
	</svg>
	<div class="mt-2 grid grid-cols-2 gap-3">
		<div
			v-for="(rule, i) in rules"
			:key="rule.text"
			class="card rule flex items-center gap-3 p-3 text-sm"
			:class="{ on: step >= i + 1, current: step === i + 1 }"
		>
			<div :class="rule.icon" class="shrink-0 text-2xl text-brand-red" />
			<span class="text-ink">{{ rule.text }}</span>
		</div>
	</div>
	<div
		class="note mt-3 text-center text-xs font-semibold text-brand-red-dark"
		:class="{ on: step >= 4 }"
	>
		Protegidas: súper administrador y último administrador. Lote sospechoso:
		más de 50 bajas, o 10 o más sobre el 10 % de las activas, o más de 100
		en 10 minutos.
	</div>
</template>

<style scoped>
	.wire {
		fill: none;
		stroke: color-mix(in srgb, var(--inacap-navy) 40%, transparent);
		stroke-width: 2.5;
		stroke-dasharray: 7 7;
		animation: march 1s linear infinite;
	}

	.node rect {
		fill: var(--surface-base);
		stroke: var(--inacap-navy);
		stroke-width: 2;
		transition: fill 0.5s ease;
	}

	.node text {
		text-anchor: middle;
		font-size: 22px;
		font-weight: 700;
		fill: var(--inacap-navy);
	}

	.node.lit rect {
		fill: var(--inacap-red);
		stroke: var(--inacap-red);
	}

	.node.lit text {
		fill: white;
	}

	.token {
		transition: transform 0.9s cubic-bezier(0.5, 0, 0.2, 1);
	}

	.token circle {
		fill: var(--inacap-red-dark);
	}

	.token .halo {
		fill: none;
		stroke: var(--inacap-red);
		stroke-width: 3;
		transform-origin: 0 130px;
		animation: halo 1.6s ease-out infinite;
	}

	.rule,
	.note {
		opacity: 0.18;
		transition: all 0.5s ease;
	}

	.note {
		opacity: 0;
	}

	.rule.on,
	.note.on {
		opacity: 1;
	}

	.rule.current {
		outline: 2px solid var(--inacap-red);
	}

	@keyframes march {
		to {
			stroke-dashoffset: -14;
		}
	}

	@keyframes halo {
		to {
			transform: scale(2.2);
			opacity: 0;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.wire,
		.token .halo {
			animation: none;
		}

		.token,
		.rule,
		.note,
		.node rect {
			transition: none;
		}
	}
</style>
