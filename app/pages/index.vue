<template>
	<div class="min-h-screen bg-bg-main dark:bg-gray-900 p-4 md:p-8 flex justify-center">
		<div class="w-full max-w-7xl mx-4 py-8 md:py-12">
			<Header url="https://my.agmi.uz/" />
			<main aria-labelledby="page-title">
				<div class="grid grid-cols-1 gap-4 sm:grid-cols-2 md:gap-6 lg:grid-cols-3 xl:grid-cols-4">
					<Card
						v-for="(link, index) in LINKS"
						:key="link.title"
						:title="link.title"
						:description="link.description"
						:url="link.url"
						:image="link.image"
						:delay="200 + (index * 50)"
					/>
				</div>
			</main>
		</div>
	</div>
</template>

<script setup lang="ts">
import Card from '~/components/Card.vue'
import { LINKS } from '~/data/links'

useSeoMeta({
	title: 'Foydali linklar – my.agmi.uz',
	description: 'Talabalar uchun ta’lim, xizmatlar va platformalarga kerakli havolalar bir joyda.',
})
</script>
