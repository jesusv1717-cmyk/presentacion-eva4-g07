<script setup lang="ts">
	/** Permissions living in three places, with data wandering between them and one person. */
	const sources = [
		{ x: 110, label: 'Active Directory' },
		{ x: 434, label: 'MSC.Security' },
		{ x: 758, label: 'APIs' },
	];
</script>

<template>
	<svg
		viewBox="0 0 868 190"
		class="w-full"
		role="img"
		aria-label="Los permisos de una persona están repartidos entre Active Directory, MSC.Security y las APIs"
	>
		<g v-for="(source, index) in sources" :key="source.label">
			<path
				:id="`wire-${index}`"
				:d="`M434 148 C 434 100, ${source.x} 110, ${source.x} 58`"
				class="wire"
			/>
			<circle r="5" class="packet">
				<animateMotion
					:dur="`${9 + index}s`"
					repeatCount="indefinite"
					keyPoints="0;1;0"
					keyTimes="0;0.5;1"
					calcMode="linear"
				>
					<mpath :href="`#wire-${index}`" />
				</animateMotion>
			</circle>
			<g
				class="node"
				:style="{ animationDelay: `${0.3 + index * 0.25}s` }"
			>
				<rect
					:x="source.x - 92"
					y="14"
					width="184"
					height="44"
					rx="12"
				/>
				<text :x="source.x" y="42">{{ source.label }}</text>
			</g>
			<text
				:x="
					(source.x + 434) / 2 +
					(index - 1) * 14 +
					(index === 1 ? 18 : 0)
				"
				y="104"
				class="doubt"
			>
				?
			</text>
		</g>
		<g class="person">
			<circle cx="434" cy="162" r="24" />
			<circle cx="434" cy="155" r="7" class="head" />
			<path d="M421 176 c 2 -16, 24 -16, 26 0 z" class="head" />
		</g>
		<text x="472" y="168" class="caption">¿Qué puede hacer hoy?</text>
	</svg>
</template>

<style scoped>
	.wire {
		fill: none;
		stroke: color-mix(in srgb, var(--inacap-navy) 35%, transparent);
		stroke-width: 2;
		stroke-dasharray: 6 7;
		animation: march 3.5s linear infinite;
	}

	.packet {
		fill: var(--inacap-red);
	}

	.node,
	.person {
		animation: inacap-fade-in 0.6s ease both;
	}

	.node rect {
		fill: var(--surface-base);
		stroke: var(--inacap-navy);
		stroke-width: 1.5;
	}

	.node text {
		text-anchor: middle;
		font-size: 16px;
		font-weight: 700;
		fill: var(--inacap-navy);
	}

	.person circle {
		fill: color-mix(in srgb, var(--inacap-red) 14%, var(--surface-base));
		stroke: var(--inacap-red);
		stroke-width: 2;
	}

	.person .head {
		fill: var(--inacap-red-dark);
		stroke: none;
	}

	.caption {
		font-size: 15px;
		font-weight: 600;
		fill: var(--inacap-ink);
	}

	.doubt {
		font-size: 30px;
		font-weight: 800;
		fill: var(--inacap-red);
		text-anchor: middle;
	}

	@keyframes march {
		to {
			stroke-dashoffset: -13;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.wire,
		.node,
		.person {
			animation: none;
		}

		.packet {
			display: none;
		}
	}
</style>
