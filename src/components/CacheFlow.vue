<script setup lang="ts">
	import { computed } from 'vue';

	/** Where a permission request travels; each click shows one situation. */
	const props = defineProps<{ step: number }>();

	const scenes = [
		{
			path: 'M170 90 H380',
			dead: false,
			text: 'Una aplicación satélite pregunta por un permiso, con su propia clave.',
		},
		{
			path: 'M170 90 H480 V165 H740',
			dead: false,
			text: 'La primera vez se calcula en SQL Server y se guarda en Redis.',
		},
		{
			path: 'M170 90 H480 V35 H740',
			dead: false,
			text: 'Las siguientes salen de Redis: máximo 5 minutos o hasta el primer vencimiento.',
		},
		{
			path: 'M170 90 H480 V165 H740',
			dead: false,
			text: 'Si cambia un perfil, sube la versión: lo guardado ya no sirve y se recalcula.',
		},
		{
			path: 'M170 90 H480 V165 H740',
			dead: true,
			text: 'Si Redis no responde, se consulta SQL Server y todo sigue funcionando.',
		},
	];

	const scene = computed(
		() => scenes[Math.min(props.step, scenes.length - 1)],
	);
</script>

<template>
	<svg
		viewBox="0 0 860 200"
		class="mt-4 w-full"
		role="img"
		:aria-label="scene.text"
	>
		<path
			d="M170 90 H380 M460 90 H480 V35 H640 M480 90 V165 H640"
			class="wire"
		/>
		<circle :key="step" r="9" class="packet">
			<animateMotion
				:path="scene.path"
				dur="1.6s"
				repeatCount="indefinite"
			/>
		</circle>
		<g class="node">
			<rect x="10" y="60" width="160" height="60" rx="14" />
			<text x="90" y="96">Aplicación</text>
		</g>
		<g class="node">
			<rect x="300" y="60" width="160" height="60" rx="14" />
			<text x="380" y="96">API</text>
		</g>
		<g class="node" :class="{ lit: step === 2, dead: scene.dead }">
			<rect x="640" y="6" width="200" height="58" rx="14" />
			<text x="740" y="41">
				{{ scene.dead ? 'Redis ✕' : 'Redis (caché)' }}
			</text>
		</g>
		<g class="node" :class="{ lit: step === 1 || step >= 3 }">
			<rect x="640" y="136" width="200" height="58" rx="14" />
			<text x="740" y="171">SQL Server</text>
		</g>
		<g v-if="step === 3" class="version">
			<text x="570" y="96">versión 7 → 8</text>
		</g>
	</svg>
	<div
		:key="`text-${step}`"
		class="anim-fade-up mt-4 rounded-xl bg-brand-navy px-5 py-3 text-center text-base font-semibold text-white"
	>
		{{ scene.text }}
	</div>
</template>

<style scoped>
	.wire {
		fill: none;
		stroke: color-mix(in srgb, var(--inacap-navy) 35%, transparent);
		stroke-width: 3;
		stroke-dasharray: 8 8;
		animation: march 1s linear infinite;
	}

	.node rect {
		fill: var(--surface-base);
		stroke: var(--inacap-navy);
		stroke-width: 2;
		transition: all 0.4s ease;
	}

	.node text {
		text-anchor: middle;
		font-size: 18px;
		font-weight: 700;
		fill: var(--inacap-navy);
	}

	.node.lit rect {
		fill: color-mix(in srgb, var(--inacap-red) 16%, var(--surface-base));
		stroke: var(--inacap-red);
		stroke-width: 3;
	}

	.node.dead rect {
		stroke: var(--inacap-red-dark);
		stroke-dasharray: 8 6;
		opacity: 0.55;
	}

	.node.dead text {
		fill: var(--inacap-red-dark);
	}

	.packet {
		fill: var(--inacap-red);
	}

	.version text {
		font-size: 17px;
		font-weight: 800;
		fill: var(--inacap-red-dark);
		animation: inacap-fade-in 0.5s ease both;
	}

	@keyframes march {
		to {
			stroke-dashoffset: -16;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.wire,
		.version text {
			animation: none;
		}

		.packet {
			display: none;
		}
	}
</style>
