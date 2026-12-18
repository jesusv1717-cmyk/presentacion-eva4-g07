<script setup lang="ts">
	/** Today's way gets crossed out and the portal's way slides in. */
	const rows = [
		{ before: 'Marcar permisos uno por uno', after: 'Asignar un perfil' },
		{
			before: 'Comparar dos ventanas a ojo',
			after: 'Comparar y clonar en una pantalla',
		},
		{
			before: 'Revocar a mano y con dudas',
			after: 'La revocación gana en la siguiente consulta',
		},
		{
			before: 'No saber quién dio un acceso',
			after: 'Cada cambio queda registrado con su motivo',
		},
		{
			before: 'Contraseñas que se pueden leer',
			after: 'Contraseñas guardadas como hash',
		},
	];
</script>

<template>
	<div class="mt-3 flex flex-col gap-2">
		<div
			class="grid grid-cols-[1fr_3rem_1.2fr] px-4 text-sm font-bold text-brand-red-dark"
		>
			<span>Hoy</span>
			<span />
			<span>Con el Portal de Accesos</span>
		</div>
		<div
			v-for="(row, i) in rows"
			:key="row.before"
			class="grid grid-cols-[1fr_3rem_1.2fr] items-center"
		>
			<div
				class="card anim-fade-up px-4 py-2 text-sm text-ink-soft [animation-duration:1.1s]"
				:style="{ animationDelay: `${i * 0.3}s` }"
			>
				<span
					class="old"
					:style="{ animationDelay: `${1.6 + i * 0.8}s` }"
				>
					{{ row.before }}
				</span>
			</div>
			<div
				class="arrow i-mdi-arrow-right-thick justify-self-center text-2xl text-brand-red"
				:style="{ animationDelay: `${1.9 + i * 0.8}s` }"
			/>
			<div
				class="new card border-l-4 border-brand-red px-4 py-2 text-sm font-bold text-ink"
				:style="{ animationDelay: `${2.1 + i * 0.8}s` }"
			>
				{{ row.after }}
			</div>
		</div>
	</div>
</template>

<style scoped>
	.old {
		background: linear-gradient(var(--inacap-red), var(--inacap-red))
			no-repeat 0 55% / 100% 2px;
		animation: strike 0.7s ease both;
	}

	.arrow {
		animation: inacap-fade-in 0.6s ease both;
	}

	.new {
		animation: slide-in 0.95s cubic-bezier(0.34, 1.42, 0.5, 1) both;
	}

	@keyframes strike {
		from {
			background-size: 0 2px;
		}
	}

	@keyframes slide-in {
		from {
			opacity: 0;
			transform: translateX(-40px);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.old,
		.arrow,
		.new {
			animation: none;
		}
	}
</style>
