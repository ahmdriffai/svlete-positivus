<script lang="ts">
	import Service1 from '$lib/assets/image/service1.png';
	import { ArrowUpRight } from '@lucide/svelte';

	type Variant = 'primary' | 'secondary' | 'third';

	interface Props {
		variant?: Variant;
	}

	let { variant = 'primary' }: Props = $props();

	let bg = 'bg-primary';
</script>

<div
	class="card flex max-w-96 rounded-4xl border {variant === 'primary'
		? 'bg-primary'
		: variant === 'secondary'
			? 'bg-secondary'
			: 'bg-third'} p-8 hover:-translate-y-1"
>
	<div class="flex flex-col justify-between gap-y-10">
		<h3
			class="text-xl font-semibold {variant === 'primary' || variant === 'third'
				? ' text-secondary'
				: 'text-white'}"
		>
			Search engine optimozation
		</h3>

		<a href="#deatail" class="flex items-center gap-x-3">
			<span
				class="rounded-full {variant === 'primary' || variant === 'third'
					? 'bg-secondary text-primary'
					: 'bg-white text-secondary'} p-1"><ArrowUpRight size={15} /></span
			>
			<p
				class="text-xs hover:border-b {variant === 'primary' || variant === 'third'
					? ' text-secondary'
					: 'text-white'} "
			>
				Learn more
			</p>
		</a>
	</div>
	<img src={Service1} alt="" class="w-36" />
</div>

<style>
	.card {
		box-shadow: 0px 11px 0px -5px rgba(0, 0, 0, 1);
		-webkit-box-shadow: 0px 11px 0px -5px rgba(0, 0, 0, 1);
		-moz-box-shadow: 0px 11px 0px -5px rgba(0, 0, 0, 1);
	}
	.card:hover {
		box-shadow: 0px 11px 0px -3px rgba(0, 0, 0, 1);
		-webkit-box-shadow: 0px 11px 0px -3px rgba(0, 0, 0, 1);
		-moz-box-shadow: 0px 11px 0px -3px rgba(0, 0, 0, 1);
	}
</style>
