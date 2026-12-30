<script lang="ts">
	import { CenteredImage } from 'hyperlib-but-svelte';
	import SEO from '#lib/components/SEO.svelte';
	import Borders from '#lib/components/Borders.svelte';
	import { ImageRow } from 'hyperlib-but-svelte';
</script>

<SEO
	title="Fursona"
	description="Welcome to Arden Wolfsky's speakeasy. Take a seat and pick a drink!"
	image="e4d1af52-aa85-4c98-81af-f541d898aa00"
/>

<Borders />

<h1>Fursona</h1>
<CenteredImage
	src="https://imagedelivery.net/WG0vvpzHMcKj08eFQPOnJg/7ffc0c60-1654-4b34-a79b-414959393800/public"
	alt="Arden sitting on a dock waving"
	caption="Photo by <a href='https://www.furtrack.com/user/AndromedusWolf/photography'>AndromedusWolf</a>",
	width="950px"
/>
<hr />
<p>My fursona is a red wolf who frequented my dreams since I was a kid. The wolf would press his head to mine and then I would become him. His colors reflect my favorite season, fall, and my favorite things to work with as a pastry chef (coffee, chocolate, raspberry puree, and pastry cream).</p>

<p>My fursuit is made by <a href="https://wilddogworks.com/">Wild Dog Works</a>.</p>

<ImageRow
	images={[
		{
			src: 'https://imagedelivery.net/WG0vvpzHMcKj08eFQPOnJg/80e68a3f-96dd-4af7-e264-602c9e92c900/public',
			alt: 'Arden leaning on a balcony',
			caption: "Photo by <a href='https://www.furtrack.com/user/AndromedusWolf/photography'>AndromedusWolf</a>",
			radius: '24px'
		},
		{
			src: 'https://imagedelivery.net/WG0vvpzHMcKj08eFQPOnJg/95dfaaf8-71d1-4425-7191-d917ac9c1200/public',
			alt: 'Arden staring at you menacingly at a bar',
			caption: "Photo by <a href='https://www.furtrack.com/user/AndromedusWolf/photography'>AndromedusWolf</a>",
			radius: '24px'
		}
	]}
/>