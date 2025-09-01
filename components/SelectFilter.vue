<template>
	<div class="relative">
		<we-local-text-input
			:label="label"
			placeholder="Search..."
			v-model="filter"
			@append="clear"
			@focus="inputFocus"
		>
			<template #append>
				<span @click="clear()"><icon-view icon="close" /></span>
			</template>
		</we-local-text-input>
		<aside class="absolute w-full z-10 border border-gray-200 rounded-md shadow max-h-60 overflow-y-auto top-20" :class="{ 'hidden': !menuOpen }">
			<div
				class="bg-white px-4 py-2 hover:bg-gray-100 cursor-default grid grid-cols-2"
				v-for="item in displayResults"
				:key="item[property]"
				@click="select(item)"
			>
				<span>{{ item[property] }}</span>
				<span class="justify-self-end"><tag-view v-if="chip && chip in item">{{ item[chip] }}</tag-view></span>
			</div>
		</aside>
	</div>
</template>
<script>
import Vue from 'vue'
import { sortByProperty } from 'we-ui/utils/list'
import ListFilter from '~/headless/ListFilter'

export default Vue.component('SelectFilter', {
	mixins: [ListFilter],

	props: {
		chip: {
			type: String,
			default: '',
		},
	},

	data() {
		return {
			menuOpen: false,
			suppressClose: false,
		}
	},

	mounted() {
		document.addEventListener('click', () => {
			Vue.nextTick(() => {
				if(!this.suppressClose) {
					this.menuOpen = false
				}

				this.suppressClose = false

			})
		})
	},

	computed: {
		displayResults() {
			return (this.filtered.length > 0 ? this.filtered : this.list)
				.sort(sortByProperty(this.property))
		},
	},

	watch: {
		filter(text) {
			this.menuOpen = text !== ''
		},
	},

	methods: {
		inputFocus() {
			this.suppressClose = true
			this.menuOpen = true
		},

		select(item) {
			this.menuOpen = false
			this.$emit('select', item)
		},
	},
})

</script>