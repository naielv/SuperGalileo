<script>
	import favicon from '$lib/assets/favicon.svg';
	import '$lib/assets/style.css';
	import Header from '$lib/comp/Header.svelte';
	import Migration from '$lib/comp/Migration.svelte';
	import { m } from '$lib/paraglide/messages';
	import { Toaster } from 'svelte5-toaster'
	let { children } = $props();

	let currentSyncRandomInt = $state(null);
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>{m.app_name()}</title>
	<meta name="theme-color" content={currentSyncRandomInt === null
		? 'black'
		: `hsl(${currentSyncRandomInt}deg 40% 30%)`} />
</svelte:head>

<Migration />
<div
	class="shell"
	style:--accent={currentSyncRandomInt === null
		? 'black'
		: `hsl(${currentSyncRandomInt}deg 40% 30%)`}
>
	<Header
		onDatabaseHashChange={(hash) => {
			var multiplier = 8
			currentSyncRandomInt = (hash * multiplier) % 360;
			console.debug("Hue Change", {level: hash, hue: currentSyncRandomInt, multiplier: multiplier})
		}}
		toggleSidebar={() => {
			window.dispatchEvent(new CustomEvent('sidebar-toggle'));
		}}
	/>
	<div class="row">
		<section class="content">
			<Toaster position="top-center" theme="light" variant="rich" stack="vertical" />
			{@render children()}
		</section>
	</div>
</div>

<style>
	.shell {
		display: flex;
		flex-direction: column;
		height: 100vh;
		background-color: var(--accent, black);
	}
	.shell .row {
		display: flex;
		flex-direction: row;
		flex: 1;
		overflow: hidden;
	}

	.shell section.content {
		background-color: white;
		flex: 1;
		padding: 20px;
		overflow-y: auto;
	}
	@media only screen and (max-width: 550px) {
		.shell section.content {
			padding: 10px;
		}
	}
	@media (prefers-reduced-motion: reduce) {
		.shell {
			transition: none;
		}
	}
	@media print {
		.shell {
			background-color: white;
			height: 100%;
		}
		.shell .row {
			height: 100%;
			background-color: white;
		}
		.shell :global(.duoshell) {
			background-color: white;
			grid-template-columns: 1fr;
		}
		.shell :global(.duoshell .recordList) {
			display: none;
		}
	}
</style>
