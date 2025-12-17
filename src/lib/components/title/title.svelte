<script lang="ts">
	interface Props {
		title: string;
		description: string;
	}

	let { title, description }: Props = $props();
</script>

<div class="mt-30 flex items-center justify-start gap-x-8">
	<h2 class="font-semibol bg-primary p-1 text-3xl">{title}</h2>
	<p class="max-w-125 text-sm">
		{description}
	</p>
</div>
