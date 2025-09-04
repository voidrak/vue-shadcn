<script setup>
	import { ref, onMounted } from "vue";
	import { Badge } from "@/components/ui/badge";
	import { Button } from "@/components/ui/button";
	import {
		Rocket,
		Users,
		Building2,
		TrendingUp,
		TrendingDown,
		Target,
	} from "lucide-vue-next";
	import ContactUsModal from "@/components/blocks/ContactUsModal.vue";

	const statsData = [
		{
			label: "Active Users",
			value: 85000,
			icon: Users,
			suffix: "+",
			decimals: 0,
			growth: 12,
		},
		{
			label: "Revenue Growth",
			value: 127,
			icon: TrendingUp,
			suffix: "%",
			decimals: 0,
			growth: 27,
		},
		{
			label: "Enterprise Clients",
			value: 540,
			icon: Building2,
			suffix: "+",
			decimals: 0,
			growth: 15,
		},
		{
			label: "Success Rate",
			value: 98.5,
			icon: Target,
			suffix: "%",
			decimals: 1,
			growth: -2,
		},
	];

	const stats = ref(
		statsData.map((stat) => ({
			...stat,
			displayValue: "0",
		}))
	);

	const animateValue = (stat, index) => {
		const duration = 2000;
		const steps = 60;
		const stepDuration = duration / steps;
		let currentStep = 0;

		const interval = setInterval(() => {
			currentStep++;
			const progress = currentStep / steps;
			const easedProgress = 1 - Math.pow(1 - progress, 3);

			const currentValue = stat.value * easedProgress;
			stats.value[index].displayValue = currentValue.toFixed(stat.decimals);

			if (currentStep >= steps) {
				clearInterval(interval);
				stats.value[index].displayValue = stat.value.toFixed(stat.decimals);
			}
		}, stepDuration);
	};

	onMounted(() => {
		stats.value.forEach((stat, index) => {
			setTimeout(() => {
				animateValue(stat, index);
			}, index * 200);
		});
	});
</script>

<template>
	<section
		class="relative w-full px-16 flex items-center bg-white py-8 md:py-16"
	>
		<div class="container mx-auto px-4 md:px-6 lg:px-8">
			<div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
				<!-- Left Side: Content -->
				<div class="space-y-6">
					<Badge variant="outline" class="mb-4">
						<Rocket class="mr-2 size-4" />
						Growth Metrics
					</Badge>
					<h2 class="text-3xl font-bold tracking-tight md:text-4xl">
						Accelerating Your Business Growth
					</h2>
					<p class="text-muted-foreground text-lg max-w-2xl">
						Our platform has helped businesses achieve remarkable growth through
						innovative solutions and dedicated support.
					</p>
					<div class="flex gap-4">
						<Button>Learn More</Button>
						<ContactUsModal />
					</div>
				</div>

				<!-- Right Side: Stats -->
				<div class="grid grid-cols-2 gap-6">
					<div
						v-for="(stat, index) in stats"
						:key="index"
						class="relative p-6 rounded-lg bg-gradient-to-br"
						:class="[
							index === 0 ? 'from-blue-50 to-blue-100' : '',
							index === 1 ? 'from-green-50 to-green-100' : '',
							index === 2 ? 'from-purple-50 to-purple-100' : '',
							index === 3 ? 'from-orange-50 to-orange-100' : '',
						]"
					>
						<component
							:is="stat.icon"
							class="size-8 mb-4"
							:class="[
								index === 0 ? 'text-blue-500' : '',
								index === 1 ? 'text-green-500' : '',
								index === 2 ? 'text-purple-500' : '',
								index === 3 ? 'text-orange-500' : '',
							]"
						/>
						<p class="text-2xl font-bold">
							{{ stat.displayValue }}{{ stat.suffix }}
						</p>
						<p class="text-sm text-muted-foreground">{{ stat.label }}</p>

						<!-- Growth Indicator -->
						<div
							v-if="stat.growth"
							class="absolute top-4 right-4 flex items-center text-sm"
							:class="[stat.growth > 0 ? 'text-green-600' : 'text-red-600']"
						>
							<TrendingUp v-if="stat.growth > 0" class="size-4 mr-1" />
							<TrendingDown v-else class="size-4 mr-1" />
							{{ Math.abs(stat.growth) }}%
						</div>
					</div>
				</div>
			</div>
		</div>
	</section>
</template>
