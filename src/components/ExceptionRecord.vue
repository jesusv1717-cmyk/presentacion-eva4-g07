<script setup lang="ts">
	/** An exception record that fills itself in, field by field. */
	const fields = [
		{
			icon: 'i-mdi-account-key-outline',
			name: 'Persona y permiso',
			value: 'Un colaborador · Anular factura',
		},
		{
			icon: 'i-mdi-swap-horizontal',
			name: 'Tipo',
			value: 'Conceder o revocar',
		},
		{
			icon: 'i-mdi-text-box-check-outline',
			name: 'Motivo y ticket',
			value: '«Reemplazo por vacaciones»',
		},
		{
			icon: 'i-mdi-calendar-range',
			name: 'Desde y hasta',
			value: 'Una fecha, o sin vencimiento',
		},
		{
			icon: 'i-mdi-account-clock-outline',
			name: 'Quién la creó o revocó',
			value: 'Administrador y fecha',
		},
	];
</script>

<template>
	<div class="mt-3 grid grid-cols-[1.7fr_1fr] gap-5">
		<div class="card overflow-hidden p-2">
			<div
				v-for="(field, i) in fields"
				:key="field.name"
				class="row anim-fade-up flex items-center gap-3 px-3 py-3"
				:style="{ animationDelay: `${0.25 + i * 0.35}s` }"
			>
				<div
					:class="field.icon"
					class="shrink-0 text-xl text-brand-red"
				/>
				<div class="w-44 shrink-0 text-sm font-bold text-ink">
					{{ field.name }}
				</div>
				<div
					class="typed text-sm text-ink/80"
					:style="{ animationDelay: `${0.5 + i * 0.35}s` }"
				>
					{{ field.value }}
				</div>
			</div>
		</div>
		<div class="flex flex-col items-center justify-center text-center">
			<div class="text-sm font-semibold text-ink-soft">
				«Sin vencimiento» se guarda como
			</div>
			<div
				class="stamp my-3 rounded-xl border-4 border-brand-red px-4 py-2 text-3xl font-extrabold text-brand-red-dark"
			>
				31-12-2999
			</div>
			<div
				class="anim-fade-up text-sm text-ink/80"
				style="animation-delay: 2.8s"
			>
				La fecha nunca queda vacía:
				<br />
				vigente = el fin es mayor que ahora.
			</div>
		</div>
	</div>
</template>

<style scoped>
	.row + .row {
		border-top: 1px solid color-mix(in srgb, currentColor 10%, transparent);
	}

	.typed {
		animation: wipe 0.8s steps(24) both;
	}

	.stamp {
		animation: stamp 0.55s cubic-bezier(0.34, 1.6, 0.5, 1) 2.2s both;
	}

	@keyframes wipe {
		from {
			clip-path: inset(0 100% 0 0);
		}

		to {
			clip-path: inset(0 0 0 0);
		}
	}

	@keyframes stamp {
		from {
			opacity: 0;
			transform: scale(2.6) rotate(-18deg);
		}

		to {
			opacity: 1;
			transform: scale(1) rotate(-6deg);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.typed,
		.stamp {
			animation: none;
		}
	}
</style>
