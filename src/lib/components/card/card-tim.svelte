<script lang="ts">
	import Tim1 from '$lib/assets/image/tim1.jpg';
	import { Linkedin } from '@lucide/svelte';
</script>

<div class="card-shadow image-tim max-w-80 rounded-4xl border p-6">
	<div class="mb-4 flex items-end gap-x-4">
		<div
			class="image-tim relative h-20 w-20 rounded-2xl bg-cover contrast-200 grayscale"
			style="background-image: url({Tim1});"
		></div>
		<div>
			<h4 class="font-semibold">Michael Brown</h4>
			<p class="font-light">SEO Specialist</p>
		</div>
		<a href="#a" class="rounded-full bg-primary p-2 hover:bg-secondary hover:text-primary">
			<Linkedin />
		</a>
	</div>

	<hr />
	<p class="mt-5 text-sm">
		10+ years of experience in digital marketing. Expertise in SEO, PPC, and content strategy
	</p>
</div>
