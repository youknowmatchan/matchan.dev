<script lang="ts">
	import '../app.css';
	import Navbar from '../components/navbar.svelte';
	import Footer from '../components/footer.svelte';

	let { children } = $props();
</script>

<div class="latte">
	<div
		class="site-background min-h-screen px-4 py-8 text-ink-green sm:px-6 sm:py-12 md:px-8 md:py-16"
	>
		<div class="mx-auto max-w-5xl overflow-hidden border border-jade bg-rice-light shadow-sm">
			<header class="border-b border-jade bg-rice-light py-2 text-center md:px-8">
				<a class="text-xl font-semibold text-ink-green" href="/">♡ matchan's teahouse ♡</a>
			</header>

			<div class="flex flex-col md:flex-row">
				<aside class="w-full shrink-0 border-b border-jade md:w-56 md:border-r md:border-b-0">
					<Navbar />
				</aside>

				<main class="min-w-0 flex-grow bg-rice-paper p-4 sm:p-6 md:p-8">
					{@render children()}
				</main>
			</div>
		</div>

		<div class="mx-auto mt-4 max-w-6xl"><Footer /></div>
	</div>
</div>
