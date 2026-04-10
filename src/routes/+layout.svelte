<script lang="ts">
	import '../app.css';
	import Navbar from '../components/navbar.svelte';
	import Footer from '../components/footer.svelte';

	let { children } = $props();
</script>

<div class="latte">
	<div class="bg-ctp-base text-ctp-text min-h-screen flex flex-col">
		<div class="sticky top-0 z-50"><Navbar /></div>

		<main class="flex-grow w-full mx-auto p-4 sm:p-6 md:p-8">
			{@render children()}
		</main>

		<div class="sticky bottom-0"><Footer /></div>
	</div>
</div>
