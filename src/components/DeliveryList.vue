<script setup lang="ts">
	/** Offered against delivered, revealed row by row with a mark that draws itself. */
	const rows = [
		{
			offered: 'Accesos por perfil',
			got: 'Perfiles con permisos por aplicación',
			state: 'Entregado',
			done: true,
		},
		{
			offered: 'Terminar la doble ventana',
			got: 'Comparar y clonar en una pantalla',
			state: 'Entregado',
			done: true,
		},
		{
			offered: 'Casos especiales controlados',
			got: 'Excepciones con motivo y vigencia',
			state: 'Entregado',
			done: true,
		},
		{
			offered: 'Retirar accesos a tiempo',
			got: 'Baja manual y sincronización con AD',
			state: 'Entregado',
			done: true,
		},
		{
			offered: 'Saber quién, cuándo y por qué',
			got: 'Auditoría en la base de datos',
			state: 'Entregado, sin pantalla',
			done: true,
		},
		{
			offered: 'Contraseñas que TI no conoce',
			got: 'Hash BCrypt y activación por enlace',
			state: 'Entregado',
			done: true,
		},
		{
			offered: 'Medir la respuesta (P95)',
			got: 'Definido en el diseño',
			state: 'Pendiente',
			done: false,
		},
	];
</script>

<template>
	<div class="card mt-3 p-2 text-sm">
		<div
			class="grid grid-cols-[1.1fr_1.3fr_0.9fr] px-3 pb-1 font-bold text-brand-red-dark"
		>
			<span>Ofrecido</span>
			<span>Con qué llegamos</span>
			<span>Estado</span>
		</div>
		<div
			v-for="(row, i) in rows"
			:key="row.offered"
			class="row anim-fade-up grid grid-cols-[1.1fr_1.3fr_0.9fr] items-center px-3 py-2"
			:style="{ animationDelay: `${0.2 + i * 0.3}s` }"
		>
			<span class="font-semibold text-ink">{{ row.offered }}</span>
			<span class="text-ink/80">{{ row.got }}</span>
			<span
				class="flex items-center gap-2 font-bold"
				:class="row.done ? 'text-brand-navy' : 'text-brand-red-dark'"
			>
				<svg
					viewBox="0 0 24 24"
					class="h-5 w-5 shrink-0"
					aria-hidden="true"
				>
					<path
						:d="
							row.done
								? 'M4 13 l5 5 l11 -12'
								: 'M12 5 v8 M12 18 v.5'
						"
						class="mark"
						:style="{ animationDelay: `${0.45 + i * 0.3}s` }"
					/>
				</svg>
				{{ row.state }}
			</span>
		</div>
	</div>
</template>

<style scoped>
	.row {
		border-top: 1px solid color-mix(in srgb, currentColor 10%, transparent);
	}

	.mark {
		fill: none;
		stroke: currentColor;
		stroke-width: 3.5;
		stroke-linecap: round;
		stroke-linejoin: round;
		stroke-dasharray: 30;
		animation: draw 0.5s ease both;
	}

	@keyframes draw {
		from {
			stroke-dashoffset: 30;
			opacity: 0;
		}

		to {
			stroke-dashoffset: 0;
			opacity: 1;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.mark {
			animation: none;
		}
	}
</style>
