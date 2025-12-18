<script lang="ts">
	import { Menu, X } from '@lucide/svelte';
	import Logo from '../logo/logo.svelte';
	import Nav from '../nav/nav.svelte';
	let menu: boolean = $state(false);

	function toggleMenu() {
		menu = !menu;
	}
</script>

<header class="fixed z-10 w-full bg-white px-5">
	<div class="container mx-auto flex w-full items-center justify-between py-6">
		<Logo />
		<div class="hidden gap-x-8 lg:flex">
			<Nav />
			<a class="btn-secondary" href="#request">Request a Quote</a>
		</div>
		<button class="cursor-pointer lg:hidden" onclick={toggleMenu}>
			<Menu size={26} />
		</button>
		<div
			class="absolute top-0 {menu
				? 'right-0'
				: '-right-100'} h-screen w-80 bg-white p-16 shadow-lg transition-all lg:hidden"
		>
			<button class="relative -top-11 -left-11 cursor-pointer" onclick={toggleMenu}>
				<X />
			</button>
			<div class="flex flex-col gap-y-11 text-2xl">
				<a class="nav-link w-fit" href="#about-us">About us</a>
				<a class="nav-link w-fit" href="#service">Service</a>
				<a class="nav-link w-fit" href="#usecase">Use Case</a>
				<a class="nav-link w-fit" href="#pricing">Pricing</a>
				<a class="nav-link w-fit" href="#blog">Blog</a>
			</div>
			<a class="text-md mt-10 btn-secondary" href="#request">Request a Quote</a>
		</div>
	</div>
</header>
