<script lang="ts">
	import { Atom } from '@lucide/svelte';
	interface Props {
		variant?: 'light' | 'dark';
	}

	let { variant = 'dark' }: Props = $props();
</script>

<div
	class="flex {variant === 'dark'
		? 'text-secondary'
		: 'text-white'} items-center gap-x-1 text-2xl font-semibold"
>
	<Atom size={30} /> D'Tech
</div>
