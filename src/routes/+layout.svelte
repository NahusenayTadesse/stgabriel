<script lang="ts">
	import '../app.css';
	import favicon from '/Logo.svg';
	import Header from '$lib/components/Header.svelte';
	import Footer from '$lib/components/footer/footer.svelte';
		import { page } from '$app/state';
	import { getFlash } from 'sveltekit-flash-message';
	 import { toastmsg, errormsg } from '$lib/global.svelte';
	 	import { CircleCheckBig, CircleX, Loader } from '@lucide/svelte';
  import { fly } from 'svelte/transition';
		let iconify = $state("h-6 w-6 animate-ping");


  const flash = getFlash(page, { clearAfterMs: 5000 });

	let { children } = $props();
	
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>St Gabriel Cafe</title>
</svelte:head>

<Header  />

{@render children()}

<Footer />

{#if $flash}
 
  <div class="flex flex-row gap-2 
  {$flash.type==='success' ? toastmsg: errormsg}" 
  transition:fly={{x:20, duration: 300  }}>
  {#if $flash.type==='success'}
    <CircleCheckBig class={iconify} />
   {:else}
   <CircleX class={iconify} />
  {/if}
    {$flash.message}

  </div>

{/if}

