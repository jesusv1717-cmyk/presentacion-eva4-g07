<script setup lang="ts">
	/**
	 * Effective permission built click by click: the profile, then a grant, then a revocation.
	 * `step` is the slide's click counter.
	 */
	defineProps<{ step: number }>();

	const profile = ['Emitir factura', 'Consultar', 'Exportar'];
</script>

<template>
	<div
		class="mt-4 grid grid-cols-[1fr_auto_1fr_auto_1fr_auto_1.15fr] items-stretch gap-2"
	>
		<div class="card anim-fade-up p-3">
			<div class="title">
				<div class="i-mdi-badge-account-outline" />
				Perfil
			</div>
			<div
				v-for="(name, i) in profile"
				:key="name"
				class="pill anim-fade-up"
				:style="{ animationDelay: `${0.3 + i * 0.2}s` }"
			>
				{{ name }}
			</div>
		</div>
		<div class="sign">+</div>
		<div
			class="card anim-fade-up p-3"
			:class="{ active: step === 1 }"
			style="animation-delay: 150ms"
		>
			<div class="title">
				<div class="i-mdi-plus-circle-outline" />
				Concedido
			</div>
			<div class="pill grant drop" :class="{ on: step >= 1 }">
				Anular factura
			</div>
		</div>
		<div class="sign">−</div>
		<div
			class="card anim-fade-up p-3"
			:class="{ active: step === 2 }"
			style="animation-delay: 300ms"
		>
			<div class="title">
				<div class="i-mdi-minus-circle-outline" />
				Revocado
			</div>
			<div class="pill revoke drop" :class="{ on: step >= 2 }">
				Exportar
			</div>
		</div>
		<div class="sign">=</div>
		<div
			class="card anim-fade-up border-2 border-brand-red p-3"
			style="animation-delay: 450ms"
		>
			<div class="title">
				<div class="i-mdi-shield-check-outline" />
				Efectivo
			</div>
			<div class="pill">Emitir factura</div>
			<div class="pill">Consultar</div>
			<div class="pill" :class="{ struck: step >= 2 }">Exportar</div>
			<div class="pill grant drop" :class="{ on: step >= 1 }">
				Anular factura
			</div>
		</div>
	</div>
</template>

<style scoped>
	.title {
		display: flex;
		align-items: center;
		gap: 0.35rem;
		margin-bottom: 0.5rem;
		font-weight: 700;
		color: var(--inacap-red-dark);
	}

	.sign {
		align-self: center;
		font-size: 2rem;
		font-weight: 800;
		color: var(--inacap-navy);
	}

	.pill {
		margin-top: 0.35rem;
		padding: 0.3rem 0.5rem;
		border-radius: 0.5rem;
		font-size: 0.82rem;
		font-weight: 600;
		background: color-mix(in srgb, var(--inacap-navy) 8%, transparent);
		transition: all 0.6s cubic-bezier(0.34, 1.45, 0.5, 1);
	}

	.grant {
		background: var(--inacap-navy);
		color: white;
	}

	.revoke {
		background: var(--inacap-red-dark);
		color: white;
	}

	.drop {
		opacity: 0;
		transform: translateY(-28px) scale(0.8);
	}

	.drop.on {
		opacity: 1;
		transform: none;
	}

	.struck {
		text-decoration: line-through 2px var(--inacap-red);
		opacity: 0.4;
		transform: translateX(10px);
	}

	.active {
		outline: 3px solid var(--inacap-red);
	}

	@media (prefers-reduced-motion: reduce) {
		.pill {
			transition: none;
		}
	}
</style>
