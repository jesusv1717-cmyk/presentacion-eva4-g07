<script setup lang="ts">
	/** Real screens of the portal; each click moves the tour to the next one. */
	import { computed } from 'vue';

	const props = defineProps<{ step: number }>();

	const screens = [
		{
			file: '05-mis-permisos.png',
			icon: 'i-mdi-shield-account-outline',
			title: 'Mis permisos',
			text: 'Cada persona ve lo suyo.',
		},
		{
			file: '09-colaboradores.png',
			icon: 'i-mdi-account-group-outline',
			title: 'Colaboradores',
			text: 'Busca, revisa la ficha y da de baja.',
		},
		{
			file: '12-perfiles.png',
			icon: 'i-mdi-badge-account-outline',
			title: 'Perfiles',
			text: 'El acceso de cada cargo.',
		},
		{
			file: '15-comparar-clonar.png',
			icon: 'i-mdi-content-copy',
			title: 'Comparar y clonar',
			text: 'Copia un acceso en una pantalla.',
		},
		{
			file: '17-excepciones.png',
			icon: 'i-mdi-alert-circle-outline',
			title: 'Excepciones',
			text: 'Concede o revoca con motivo.',
		},
	];

	const current = computed(() => Math.min(props.step, screens.length - 1));
</script>

<template>
	<div class="mt-3 grid grid-cols-[1fr_2.6fr] gap-4">
		<div class="flex flex-col gap-2">
			<div
				v-for="(screen, i) in screens"
				:key="screen.file"
				class="anim-fade-up"
				:style="{ animationDelay: `${i * 0.15}s` }"
			>
				<div class="card item px-3 py-2" :class="{ on: current === i }">
					<div
						class="flex items-center gap-2 text-sm font-bold text-ink"
					>
						<div
							:class="screen.icon"
							class="shrink-0 text-lg text-brand-red"
						/>
						{{ screen.title }}
					</div>
					<div class="text-xs text-ink-soft">{{ screen.text }}</div>
					<div class="bar" />
				</div>
			</div>
		</div>
		<div class="window anim-fade-in card overflow-hidden">
			<div class="flex items-center gap-1.5 bg-brand-navy px-3 py-1.5">
				<span v-for="n in 3" :key="n" class="dot" />
				<span class="ml-2 text-xs text-white/80">
					Portal de Accesos RBAC · MSC Chile
				</span>
			</div>
			<div class="viewport">
				<img
					v-for="(screen, i) in screens"
					:key="screen.file"
					:src="`/capturas/${screen.file}`"
					:alt="`Pantalla ${screen.title} del portal`"
					class="shot"
					:class="{ on: current === i }"
				/>
			</div>
		</div>
	</div>
</template>

<style scoped>
	.item {
		position: relative;
		overflow: hidden;
		transition: all 0.4s ease;
		opacity: 0.55;
	}

	.item.on {
		opacity: 1;
		transform: translateX(8px);
		outline: 2px solid var(--inacap-red);
	}

	.bar {
		position: absolute;
		bottom: 0;
		left: 0;
		width: 100%;
		height: 3px;
		background: var(--inacap-red);
		transform: scaleX(0);
		transform-origin: left;
		transition: transform 0.7s ease;
	}

	.item.on .bar {
		transform: scaleX(1);
	}

	.dot {
		width: 8px;
		height: 8px;
		border-radius: 50%;
		background: var(--inacap-red);
	}

	.viewport {
		position: relative;
		overflow: hidden;
		aspect-ratio: 16 / 9;
		background: var(--surface-base);
	}

	.shot {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		object-fit: contain;
		object-position: center top;
		opacity: 0;
		transition: opacity 0.6s ease;
	}

	.shot.on {
		opacity: 1;
	}

	@media (prefers-reduced-motion: reduce) {
		.item,
		.bar,
		.shot {
			transition: none;
		}
	}
</style>
