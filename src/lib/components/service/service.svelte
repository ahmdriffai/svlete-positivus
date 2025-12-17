<script>
	import Card from '../card/card.svelte';
	import Getproposal from '../getproposal/getproposal.svelte';
	import Title from '../title/title.svelte';
	const description =
		' Lorem, ipsum dolor sit amet consectetur adipisicing elit. Illum totam voluptatibus itaque delectus maxime architecto, ';
</script>

<section>
	<Title title="Service" {description} />
	<div class="my-10 grid w-full justify-items-center gap-8 lg:grid-cols-2 xl:grid-cols-3">
		<Card variant="third" />
		<Card variant="primary" />
		<Card variant="secondary" />
		<Card variant="third" />
		<Card variant="primary" />
		<Card variant="secondary" />
	</div>
	<div>
		<Getproposal />
	</div>
</section>
