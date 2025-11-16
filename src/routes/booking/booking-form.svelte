<script lang="ts">
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "$lib/components/ui/card";
	import { Button } from "$lib/components/ui/button";
	import { Input } from "$lib/components/ui/input";
	import { Label } from "$lib/components/ui/label";
	import { Textarea } from "$lib/components/ui/textarea";
	import { Select, SelectContent, SelectItem, SelectTrigger } from "$lib/components/ui/select";
	import { Calendar } from "$lib/components/ui/calendar";
    import * as Popover from "$lib/components/ui/popover/index.js";
	import { CalendarIcon, ClockIcon } from "@lucide/svelte";
	import { CalendarDate, getLocalTimeZone, today } from "@internationalized/date";
import { buttonVariants } from "$lib/components/ui/button/index.js";
	  import type { SuperValidated, Infer } from 'sveltekit-superforms';
  import { superForm } from 'sveltekit-superforms'
  import type { ReservationInput } from './schema';
	import { cn } from "$lib/utils";

	let rows = 5

  let { data } : { data : SuperValidated<Infer<ReservationInput>> } = $props();

  const { form, errors, enhance } = superForm(data);

 let todayDate = today(getLocalTimeZone());

 let date = $state(new CalendarDate(todayDate.year, todayDate.month, todayDate.day));	

	const timeSlots = ["12:00", "12:30", "13:00", "13:30", "14:00", "14:30", "17:00", "17:30", "18:00", "18:30", "19:00", "19:30", "20:00", "20:30", "21:00", "21:30"];

	const partySizes = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10+"];

$effect(()=> {
	$form.date = date.toString();
})
</script>

{#snippet fe(
	label = '',
	name = '',
	type = '',
	placeholder = '',
	required = false,
	min = '',
	max = ''
)}
	<div class="flex w-full flex-col justify-start gap-2">
		<Label for={name}>{label}</Label>
		<Input
			{type}
			{name}
			{placeholder}
			{required}
			{min}
			{max}
			bind:value={$form[name]}
			aria-invalid={$errors[name] ? 'true' : undefined}
		/>
		{#if $errors[name]}
			<span class="text-red-500">{$errors[name]}</span>
		{/if}
	</div>
{/snippet}

<Card>
	<CardHeader>
		<CardTitle>Make a Reservation</CardTitle>
		<CardDescription>Fill in your details to book your table</CardDescription>
	</CardHeader>
	<CardContent class="space-y-6">
		<form  class="space-y-6" use:enhance action="?/booking">
			<!-- Date and Time Selection -->
				<!-- <div class="space-y-2">
					<Label>Date</Label>
					<Popover>
						<PopoverTrigger>
							{#snippet child({ props })}
								<Button variant="outline" class="w-full justify-start" {...props}>
									<CalendarIcon class="mr-2 h-4 w-4" />
									{selectedDate.toString()}
								</Button>
							{/snippet}
						</PopoverTrigger>
						<PopoverContent class="w-auto p-0" align="start">
							<Calendar type="single" bind:value={selectedDate} />
						</PopoverContent>
					</Popover>
				</div> -->

<div class="grid md:grid-cols-2 gap-4">
<div>
	<Label class="mb-2">Date</Label>
				<Popover.Root>
  <Popover.Trigger
    class={cn(
      buttonVariants({
        variant: "outline",
        class: "justify-start w-full"
      }),
      !date && "text-muted-foreground"
    )}
  >  
    <CalendarIcon /> {$form.date ? date.toString() : 'Select Appointment Date'}
   </Popover.Trigger>
    
  <Popover.Content class="p-0 flex flex-wrap gap-1 border-t px-2 ">
	
	{#each [{ label: "Today", value: 0 }, { label: "Tomorrow", value: 1 }, { label: "In a week", value: 7 }] as preset (preset.value)}
      <Button
        variant="outline"
        size="sm"
        class="flex-1"
        onclick={() => {
          date = todayDate?.add({ days: preset.value });
        }}
      >
        {preset.label}
      </Button>
    {/each}
    <Calendar type="single" minValue={todayDate}  bind:value={date} />
  </Popover.Content>
</Popover.Root>
	{#if $errors.date}
			<span class="text-red-500">{$errors.date}</span>
		{/if}
		</div>

				<div class="space-y-2">
					<Label>Time</Label>
					<Select type="single" bind:value={$form.time}>
						<SelectTrigger class="w-full">
							<ClockIcon class="mr-2 h-4 w-4" />
							{$form.time}
						</SelectTrigger>
						<SelectContent>
							{#each timeSlots as time}
								<SelectItem value={time}>{time}</SelectItem>
							{/each}
						</SelectContent>
					</Select>
					{#if $errors.time}
			<span class="text-red-500">{$errors.time}</span>
		{/if}
				</div>

			<!-- Party Size -->
			<div class="space-y-2">
				<Label>Party Size</Label>
				<Select type="single" bind:value={$form.partySize}>
					<SelectTrigger class="w-full" >
						{$form.partySize}
						{$form.partySize === "1" ? "person" : "people"}
					</SelectTrigger>
					<SelectContent>
						{#each partySizes as size}
							<SelectItem value={size}>
								{size}
								{size === "1" ? "person" : "people"}
							</SelectItem>
						{/each}
					</SelectContent>
				</Select>
				{#if $errors.time}
			<span class="text-red-500">{$errors.time}</span>
		{/if}
			</div>

			<!-- Contact Information -->
				<div class="space-y-2">
					<Label for="name">Full Name *</Label>
					<Input id="name" bind:value={$form.name} placeholder="Your full name" required />
				</div>

				{@render fe('Full Name', 'name', 'text', 'Enter Your Full Name', true )}
				{@render fe('Email', 'email', 'email', 'Enter Your Email', true )}
				{@render fe('Phone', 'phone', 'phone', '+44 20 10 10 10', true )}
				

			</div>

			<!-- Special Requests -->
			<div class="space-y-2">
				<Label for="requests">Special Requests</Label>
				<Textarea id="requests" bind:value={$form.specialRequests} 
				placeholder="Any dietary requirements, allergies, or special occasions..." 
				{rows}
		 />
				{#if $errors.specialRequests}
			<span class="text-red-500">{$errors.specialRequests}</span>
		{/if}
			</div>
		

			<!-- Submit Button -->
			<Button type="submit" class="w-full" size="lg">Confirm Reservation</Button>
		</form>
	</CardContent>
</Card>
