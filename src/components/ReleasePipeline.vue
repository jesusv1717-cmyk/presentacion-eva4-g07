<script setup lang="ts">
	/** From a published release to the live site, with a dot running through the stages. */
	const stages = [
		{ icon: 'i-mdi-tag-outline', name: 'Nueva versión' },
		{ icon: 'i-mdi-cog-outline', name: 'Compila' },
		{ icon: 'i-mdi-test-tube', name: 'Prueba' },
		{ icon: 'i-mdi-server', name: 'Publica en IIS' },
		{ icon: 'i-mdi-web', name: 'Sitio en línea' },
	];
</script>

<template>
	<div class="relative mt-5">
		<div
			class="track absolute left-[10%] right-[10%] top-6 h-1 rounded-full"
		>
			<div class="runner" />
		</div>
		<div class="relative grid grid-cols-5">
			<div
				v-for="(stage, i) in stages"
				:key="stage.name"
				class="anim-scale-in flex flex-col items-center gap-2"
				:style="{
					animationDelay: `${i * 0.45}s`,
					animationDuration: '1.1s',
				}"
			>
				<div
					class="step flex-center h-13 w-13 rounded-full text-2xl"
					:style="{ animationDelay: `${i * 2.25}s` }"
				>
					<div :class="stage.icon" />
				</div>
				<span class="text-sm font-semibold text-ink">
					{{ stage.name }}
				</span>
			</div>
		</div>
	</div>
</template>

<style scoped>
	.track {
		background: color-mix(in srgb, var(--inacap-navy) 15%, transparent);
	}

	.runner {
		position: absolute;
		top: -5px;
		width: 14px;
		height: 14px;
		margin-left: -7px;
		border-radius: 50%;
		background: var(--inacap-red);
		animation: run 9s linear infinite;
	}

	.step {
		background: var(--surface-base);
		border: 2px solid var(--inacap-navy);
		color: var(--inacap-navy);
		animation: light 9s linear infinite;
	}

	@keyframes run {
		from {
			left: 0;
		}

		to {
			left: 100%;
		}
	}

	@keyframes light {
		0%,
		12% {
			background: var(--inacap-red);
			border-color: var(--inacap-red);
			color: white;
		}

		25%,
		100% {
			background: var(--surface-base);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.runner,
		.step {
			animation: none;
		}
	}
</style>
