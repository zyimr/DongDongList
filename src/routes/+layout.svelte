<script>
	import favicon from '/favicon/favicon.ico';
	import { page } from '$app/state';
    import Page from './+page.svelte';
    import Schedule from './Schedule/+page.svelte';
    import History from './History/+page.svelte';
	import Contact from './Contact/+page.svelte';
	import About from './About/+page.svelte';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>DongDongList</title>
</svelte:head>

<Page />
<Schedule />
<History />
<Contact />
<About />

{@render children()}
