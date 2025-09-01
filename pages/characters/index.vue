<template>
	<article>
		<header class="marble">
			<h1>Characters</h1>
		</header>
		<div class="container">
			<we-loading-spinner v-if="$fetchState.pending" />
			<div
				v-else-if="characters.length > 0"
				v-for="(character, idx) in characters"
				:key="character._id"
			>
				<h2 v-if="character.name">{{ character.name }}</h2>
				<h2 v-else>{{ character.slug }}</h2>
				<p v-if="character.description">{{ character.description }}</p>
				<we-link-action v-if="character.name" :to="`/characters/${character.slug}`">View</we-link-action>
				<we-link-action v-else :to="`/characters/${character.slug}/heritage`">Edit</we-link-action>
				<we-button-action type="warning" @click="deleteCharacter(character)">Delete</we-button-action>
			</div>
			<div v-else>
				<p>Use the button below to create a new character. Once you’ve created a character they will appear here.</p>
			</div>
			<we-button-action outlined block @click="createCharacter">Create Character</we-button-action>
		</div>
	</article>
</template>
<script>

export default {
	name: 'CharacterIndexPage',

	async fetch() {
		this.characters = await this.$characters.all()
	},
	fetchOnServer: false,

	data() {
		return {
			characters: []
		}
	},

	methods: {
		async createCharacter() {
			const { redirect } = this.$nuxt.context
			const character = await this.$characters.create()

			redirect(`/characters/${character.slug}/edit`)
		},

		// TODO modal
		async deleteCharacter(current) {
			await this.$characters.delete(current)
			await this.$fetch()
		},
	},
}
</script>