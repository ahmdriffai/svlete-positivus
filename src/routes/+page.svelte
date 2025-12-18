<script>
	import Casestudies from '$lib/components/casestudies/casestudies.svelte';
	import Footer from '$lib/components/footer/footer.svelte';
	import Navbar from '$lib/components/header/header.svelte';
	import Hero from '$lib/components/hero/hero.svelte';
	import Parner from '$lib/components/partner/parner.svelte';
	import Service from '$lib/components/service/service.svelte';
	import Workprocess from '$lib/components/workprocess/workprocess.svelte';
</script>

<header>
	<Navbar />
</header>
<main class="container mx-auto px-10">
	<Hero />
	<Parner />
	<Service />
	<Casestudies />
	<Workprocess />
</main>

<Footer />
