
<script>
 let count = $state(0);
   import { Button } from "$lib/components/ui/button/index.js";


    import Hero from '$lib/components/Hero.svelte';
	import IconList from "$lib/components/IconList.svelte";
	import Testimonial from "$lib/components/Testimonial.svelte";
</script>
<svelte:head>
    <title>St. Gabriel Ethiopian Delicatessen</title>
</svelte:head>
   
    <Hero />
    <IconList />
    
    <Testimonial />

<Button onclick={()=>count++}>{count}</Button>

