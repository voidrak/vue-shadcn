<script setup>
	import ThemeToggle from "./ThemeToggle.vue";
	import Button from "../ui/button/Button.vue";
	const nav = [
		{ title: "Home", path: "Home" },
		{ title: "About", path: "Home" },
		{ title: "Contact", path: "Home" },
		{ title: "Blog", path: "Home" },
		{ title: "Portfolio", path: "Home" },
	];
</script>

<template>
	<div class="">
		<header class="py-4 flex gap-x-8 border-b items-center justify-around">
			<h3 class="scroll-m-20 text-2xl font-semibold tracking-tight">LOGO</h3>
			<div class="flex gap-x-8 items-center">
				<RouterLink
					v-for="(item, index) in nav"
					:key="index"
					:to="item.path"
					class="hover:bg-muted p-2 w-20 text-center rounded-md"
				>
					<span class="scroll-m-20 text-lg font-semibold tracking-tight">
						{{ item.title }}
					</span>
				</RouterLink>
			</div>
			<div class="flex gap-x-4">
				<ThemeToggle />
				<Button class="">Sign In</Button>
			</div>
		</header>
	</div>
</template>
