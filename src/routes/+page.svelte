<script>
	import Meetings from '#lib/Meetings.svelte';

	const mailingListButton = `<a class="ml-onclick-form button" href="/" onclick="ml('show', 'sdV778', true)">Join our mailing list</a>`;
</script>

<svelte:head>
	<title>The Cheltenham Democratic Committee</title>
	<meta property="og:title" content="The Cheltenham Democratic Committee" />
	<meta property="og:url" content="https://cheltenhamdemocrats.org" />
</svelte:head>

<div id="banner">
	<img src="/images/banner.png" alt="" />
</div>

<div id="actions">
	<div>
		<!-- eslint-disable-next-line svelte/no-at-html-tags -->
		{@html mailingListButton}
	</div>
	<div>
		<a class="button" href="/donate">Donate</a>
	</div>
</div>

<h2>Meetings</h2>
<Meetings />

<style>
	#actions {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-evenly;
	}
	#actions :global(a) {
		width: 300px;
		margin: 5px;
	}

	#banner {
		width: 100%;
		margin-bottom: 20px;
	}
	#banner img {
		width: 100%;
	}
</style>
