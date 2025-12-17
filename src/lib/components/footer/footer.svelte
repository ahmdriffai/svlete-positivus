<script lang="ts">
	import { Facebook, Linkedin, Twitter } from '@lucide/svelte';
	import Logo from '../logo/logo.svelte';
	import Nav from '../nav/nav.svelte';
</script>

<footer class="container mx-auto mt-20 rounded-t-4xl bg-secondary p-10 px-10">
	<div class="flex flex-col justify-between gap-y-5 lg:flex-row">
		<Logo variant="light" />
		<Nav variant="light" />
		<div class="flex gap-x-3 text-white">
			<a href="#a">
				<Linkedin />
			</a>
			<a href="#a">
				<Facebook />
			</a>
			<a href="#a">
				<Twitter />
			</a>
		</div>
	</div>
	<div class=" mt-14 flex text-white">
		<div class="flex flex-col justify-between">
			<h4 class="w-fit rounded bg-primary px-1 text-secondary">Contact us:</h4>
			<ul class="mt-3 space-y-3 text-sm font-light">
				<li>Email: info@positivus.com</li>
				<li>phone: 555-567-8910</li>
				<li>Address: 1234 Main St Moonstone City, Stardust State 12345</li>
			</ul>
		</div>
		<div></div>
	</div>
</footer>
