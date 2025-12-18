<script lang="ts">
	import Accordionitem from './accordionitem.svelte';

	export type AccordionData = {
		title: string;
		content: string;
	};

	interface Props {
		data: AccordionData[];
	}

	let { data }: Props = $props();
</script>

<div class="flex w-full flex-col gap-y-7">
	{#each data as accordion, index}
		<Accordionitem no={index + 1} title={accordion.title} content={accordion.content} />
	{/each}
</div>
