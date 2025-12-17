<script lang="ts">
	import { ArrowUpRight } from '@lucide/svelte';

	const contents = [
		{
			content:
				'For a local restaurant, we implemented a targeted PPC campaign that resulted in a 50% increase in website traffic and a 25% increase in sales.',
			link: 'https://google.com'
		},
		{
			content:
				'For a B2B software company, we developed an SEO strategy that resulted in a first page ranking for key keywords and a 200% increase in organic traffic.',
			link: 'https://google.com'
		},
		{
			content:
				'For a national retail chain, we created a social media marketing campaign that increased followers by 25% and generated a 20% increase in online sales.',
			link: 'https://google.com'
		}
	];
</script>

<div class="grid w-full grid-cols-1 gap-6 rounded-4xl bg-secondary p-10 text-white md:grid-cols-3">
	{#each contents as content}
		<div class="flex flex-col justify-between gap-y-7 border-b border-white p-2 md:border-none">
			<p class="text-sm font-light">
				{content.content}
			</p>
			<a class="flex items-center gap-x-2 text-primary hover:text-third" href={content.link}
				><span>Learn more</span><ArrowUpRight size={18} /></a
			>
		</div>
	{/each}
</div>
