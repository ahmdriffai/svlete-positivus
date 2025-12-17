<script lang="ts">
	interface Props {
		variant?: 'light' | 'dark';
	}

	let { variant = 'dark' }: Props = $props();
</script>

<nav
	class="flex items-center {variant === 'light'
		? 'text-white'
		: 'text-secondary'} gap-x-6 text-sm font-normal"
>
	<a class="nav-link" href="#about-us">About us</a>
	<a class="nav-link" href="#service">Service</a>
	<a class="nav-link" href="#a">Use Case</a>
	<a class="nav-link" href="#a">Pricing</a>
	<a class="nav-link" href="#a">Blog</a>
</nav>
