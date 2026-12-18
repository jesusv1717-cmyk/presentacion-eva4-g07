<script setup lang="ts">
	import { onSlideEnter } from '@slidev/client';
	import { onBeforeUnmount, onMounted, ref } from 'vue';

	/** Big figure that counts up every time the slide is shown. */
	const props = withDefaults(
		defineProps<{
			value: number;
			label: string;
			caption: string;
			icon: string;
			prefix?: string;
			suffix?: string;
			/** Keeps the icon fixed. */
			still?: boolean;
			duration?: number;
		}>(),
		{ prefix: '', suffix: '', still: false, duration: 1500 },
	);

	const shown = ref(props.value);
	let frame = 0;

	function run() {
		cancelAnimationFrame(frame);
		if (window.matchMedia('(prefers-reduced-motion: reduce)').matches)
			return;
		const start = performance.now();
		const tick = (now: number) => {
			const progress = Math.min((now - start) / props.duration, 1);
			shown.value = Math.round((1 - (1 - progress) ** 3) * props.value);
			if (progress < 1) frame = requestAnimationFrame(tick);
		};
		shown.value = 0;
		frame = requestAnimationFrame(tick);
	}

	onSlideEnter(run);
	onMounted(run);
	onBeforeUnmount(() => cancelAnimationFrame(frame));
</script>

<template>
	<div class="card anim-fade-up border-t-4 border-brand-red p-4">
		<div class="flex items-center justify-between">
			<span
				class="text-4xl font-extrabold tabular-nums text-brand-red-dark"
			>
				{{ prefix
				}}{{ shown.toLocaleString('es-CL', { useGrouping: 'always' })
				}}{{ suffix }}
			</span>
			<div
				:class="[icon, { 'anim-float': !still }]"
				class="text-3xl text-brand-red"
				style="animation-duration: 11s"
			/>
		</div>
		<div class="mt-1 text-base font-bold text-ink">{{ label }}</div>
		<div class="text-sm text-ink-soft">{{ caption }}</div>
	</div>
</template>
