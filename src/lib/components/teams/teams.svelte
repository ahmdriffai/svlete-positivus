<script>
	import CardTim from '../card/card-tim.svelte';
	import Title from '../title/title.svelte';
	const description =
		'Meet the skilled and experienced team behind our successful digital marketing strategies';
</script>

<section id="team">
	<Title title="Our Teams" {description} />
	<div class="my-10 grid w-full justify-items-center gap-8 lg:grid-cols-2 xl:grid-cols-3">
		<CardTim />
		<CardTim />
		<CardTim />
		<CardTim />
		<CardTim />
		<CardTim />
	</div>
</section>
