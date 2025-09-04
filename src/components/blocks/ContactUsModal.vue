<script setup lang="ts">
	import { Button } from "@/components/ui/button";
	import {
		Dialog,
		DialogContent,
		DialogDescription,
		DialogFooter,
		DialogHeader,
		DialogTitle,
		DialogTrigger,
	} from "@/components/ui/dialog";
	import { Input } from "@/components/ui/input";
	import { Label } from "@/components/ui/label";
	import SPhoneInput from "./PhoneInput/SPhoneInput.vue";
</script>

<template>
	<Dialog>
		<DialogTrigger as-child>
			<Button variant="outline"> Contact Us </Button>
		</DialogTrigger>
		<DialogContent class="sm:max-w-[425px]">
			<DialogHeader>
				<DialogTitle>Contact Us</DialogTitle>
				<DialogDescription>
					Add your information and will contact us shortly
				</DialogDescription>
			</DialogHeader>
			<div class="grid gap-4 py-4">
				<div class="grid grid-cols-4 items-center gap-4">
					<Label for="name" class="text-right"> Name </Label>
					<Input id="name" placeholder="Joe Doe" class="col-span-3" />
				</div>
				<div class="grid grid-cols-4 items-center gap-4">
					<Label for="username" class="text-right"> Email </Label>
					<Input
						id="email"
						placeholder="example@gmail.com"
						class="col-span-3"
					/>
				</div>
				<SPhoneInput countryCode="FR" />
			</div>
			<DialogFooter>
				<Button type="submit"> Save changes </Button>
			</DialogFooter>
		</DialogContent>
	</Dialog>
</template>
