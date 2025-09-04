<script setup lang="ts">
	import { Input } from "@/components/ui/input";
	import { Check, ChevronsUpDown, Search } from "lucide-vue-next";
	import { ref } from "vue";
	import { cn } from "@/lib/utils";
	import { Button } from "@/components/ui/button";
	import {
		Combobox,
		ComboboxAnchor,
		ComboboxEmpty,
		ComboboxGroup,
		ComboboxInput,
		ComboboxItem,
		ComboboxItemIndicator,
		ComboboxList,
		ComboboxTrigger,
	} from "@/components/ui/combobox";

	const frameworks = [
		{ value: "next.js", label: "Next.js" },
		{ value: "sveltekit", label: "SvelteKit" },
		{ value: "nuxt", label: "Nuxt" },
		{ value: "remix", label: "Remix" },
		{ value: "astro", label: "Astro" },
	];

	const value = ref<(typeof frameworks)[0]>();
</script>

<template>
	<div class="flex">
		<Combobox v-model="value" by="label">
			<ComboboxAnchor as-child>
				<ComboboxTrigger as-child>
					<Button variant="outline" class="justify-between w-fit">
						{{ value?.label }}
						<img
							src="https://upload.wikimedia.org/wikipedia/commons/7/71/Flag_of_Ethiopia.svg"
							alt="Ethiopian Flag"
							class="ml-2 h-5 w-5 shrink-0"
						/>
						<ChevronsUpDown class="ml-2 h-4 w-4 shrink-0 opacity-50" />
					</Button>
				</ComboboxTrigger>
			</ComboboxAnchor>

			<ComboboxList>
				<div class="relative w-full max-w-sm items-center">
					<ComboboxInput
						class="pl-9 focus-visible:ring-0 border-0 border-b rounded-none h-10"
						placeholder="Select framework..."
					/>
					<span
						class="absolute start-0 inset-y-0 flex items-center justify-center px-3"
					>
						<Search class="size-4 text-muted-foreground" />
					</span>
				</div>

				<ComboboxEmpty> No framework found. </ComboboxEmpty>

				<ComboboxGroup>
					<ComboboxItem
						v-for="framework in frameworks"
						:key="framework.value"
						:value="framework"
					>
						{{ framework.label }}

						<ComboboxItemIndicator>
							<Check :class="cn('ml-auto h-4 w-4')" />
						</ComboboxItemIndicator>
					</ComboboxItem>
				</ComboboxGroup>
			</ComboboxList>
		</Combobox>
		<Input type="tel" placeholder="Phone number" />
	</div>
</template>
