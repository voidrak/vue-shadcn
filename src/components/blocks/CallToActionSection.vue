<script setup>
	import { Badge } from "@/components/ui/badge";
	import { Button } from "@/components/ui/button";
	import {
		Rocket,
		CheckCircle2,
		Info,
		ShieldCheck,
		Clock,
		ArrowLeftRight,
	} from "lucide-vue-next";

	const features = [
		{ text: "Unlimited Projects" },
		{ text: "Premium Support" },
		{ text: "Regular Updates" },
		{ text: "Cloud Backup" },
	];
</script>

<template>
	<section class="py-20">
		<div class="container">
			<div
				class="relative flex w-full flex-col gap-16 overflow-hidden rounded-lg bg-accent p-8 md:rounded-xl lg:flex-row lg:items-center lg:p-16"
			>
				<!-- Decorative Background -->
				<div class="pointer-events-none absolute inset-0 -z-10">
					<div
						class="absolute -left-4 -top-4 size-64 rounded-full bg-primary/10 blur-3xl"
					></div>
					<div
						class="absolute -bottom-4 -right-4 size-64 rounded-full bg-primary/10 blur-3xl"
					></div>
				</div>

				<div class="flex-1">
					<Badge variant="outline" class="mb-4">
						<Rocket class="mr-2 size-4" />
						New to us?
					</Badge>
					<h3 class="mb-3 text-2xl font-semibold md:mb-4 md:text-4xl lg:mb-6">
						Start your project now
					</h3>
					<p class="text-muted-foreground lg:text-lg">
						Take advantage of our professional support and cutting-edge
						technologies. Free consultation and 30-day money-back guarantee.
					</p>

					<!-- Features List -->
					<div class="mt-6 grid gap-3 sm:grid-cols-2">
						<div
							v-for="feature in features"
							:key="feature.text"
							class="flex items-center gap-2 text-sm text-muted-foreground"
						>
							<CheckCircle2 class="size-4 text-primary" />
							{{ feature.text }}
						</div>
					</div>
				</div>

				<div class="flex shrink-0 flex-col gap-4">
					<!-- Price Display -->
					<div class="text-center">
						<div class="flex items-center justify-center gap-1">
							<span class="text-3xl font-bold">$49</span>
							<span class="text-muted-foreground">/month</span>
						</div>
						<p class="text-sm text-muted-foreground">Try free for 14 days</p>
					</div>

					<!-- Action Buttons -->
					<div class="flex flex-col gap-2 sm:flex-row">
						<Button variant="outline" class="group gap-2">
							<Info class="size-4 transition-transform group-hover:scale-110" />
							Learn more
						</Button>
						<Button class="group gap-2">
							<Rocket
								class="size-4 transition-transform group-hover:scale-110"
							/>
							Get started
							<span class="ml-1 text-xs">→</span>
						</Button>
					</div>

					<!-- Trust Badges -->
					<div class="mt-4 flex flex-wrap items-center justify-center gap-4">
						<Badge variant="secondary" class="gap-1">
							<ShieldCheck class="size-3" />
							Secure
						</Badge>
						<Badge variant="secondary" class="gap-1">
							<Clock class="size-3" />
							24/7 Support
						</Badge>
						<Badge variant="secondary" class="gap-1">
							<ArrowLeftRight class="size-3" />
							Money-back
						</Badge>
					</div>
				</div>
			</div>
		</div>
	</section>
</template>
