<script lang="ts">
	import '../app.css';
	import Navbar from '../components/navbar.svelte';
	import Footer from '../components/footer.svelte';

	let { children } = $props();
</script>

<div class="bg-ctp-base text-ctp-text min-h-screen flex flex-col">
	<Navbar />

	<main class="flex-grow w-full mx-auto p-4 sm:p-6 md:p-8">
		{@render children()}
	</main>

	<Footer />
</div>
