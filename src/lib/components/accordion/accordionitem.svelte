<script lang="ts">
	import { Minus, Plus } from '@lucide/svelte';
	let isActive = $state(false);

	interface Props {
		no: number;
		title: string;
		content: string;
	}

	let { no, title, content }: Props = $props();
</script>

<div
	class="card-shadow w-full rounded-3xl border border-secondary {isActive
		? 'bg-primary'
		: 'bg-third'} p-5 px-10 transition-all"
>
	<div class="flex items-center justify-between">
		<div class="flex items-center gap-x-5">
			<h1 class="text-4xl">{no}</h1>
			<p>{title}</p>
		</div>
		<button
			onclick={() => (isActive = !isActive)}
			class="rounded-full border p-1 transition-all hover:-translate-y-1 hover:shadow-lg"
			>{#if isActive}
				<Minus />
			{:else}
				<Plus />
			{/if}</button
		>
	</div>
	<div class="mt-5 {isActive ? 'flex' : 'hidden'} flex-col transition-all">
		<hr />
		<p class="mt-5 text-sm">
			{content}
		</p>
	</div>
</div>
