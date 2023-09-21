## Trial and error

Ik heb om te beginnen een youtube tutorial proberen te volgen: [Prismic & Svelte tutorial](https://www.youtube.com/watch?v=mDQy0NsBrwg).

Het ging best wel goed met het installeren van Svelte. Maar toen de tutorial bij prismic aankwam sloeg de tutorial gever het gedeelte over van hoe je dingen toevoegd in Prismic. Dit was voor mij een probleem. Ik kon toen eigenlijk niet meer verder met de tutorial. Ik heb verschillende dingen wel geprobeerd te doen, het installeren van de slicemachine werkte wel. Daarna heb ik dingen geprobeerd hier toe te voegen, maar dat lukte niet echt, en het lukte al helemaal niet om info eventueel op te halen.

Daarom besloot ik opnieuw te beginnen en met de hulp van Rick heb ik geleerd hoe je info in Prismic kan toevoegen en ophalen in je project. 

Hieronder zal ik laten zien met afbeeldingen wat de juiste volgorde is om het project bouwen met Svelte en Prismic.

## Stappenplan

1. npm create svelte@latest

Dit doe je om svelte te installeren. Je word dan door een paar vragen geleid die je moet beantwoorden. Hier koos ik voor het 'skeleton project' toen erom werd gevraagd.

2. npm install

Om de node packages te installeren.

3. npx@slicemachine/init@latest

Om de slicemachine te installeren. Bekijk hieronder de slicemachine:

<img src="https://github.com/r20222/your-tribe-for-life-profile-card/assets/101579892/a6cadfbf-cc92-43cd-8e31-445f186fdde5" alt="slicemachine" width="1000">

4. Ga naar custom types:

<img src="https://github.com/r20222/your-tribe-for-life-profile-card/assets/101579892/a9e92a01-381a-472e-bc0f-c5802f55a266" alt="custom types" width="200">

5. Druk op create:

<img src="https://github.com/r20222/your-tribe-for-life-profile-card/assets/101579892/b9d370fb-a3b9-4c21-bc8b-aa7f28028eb1" alt="create" width="1000">

6. Vul het volgende formulier in:

![image](https://github.com/r20222/your-tribe-for-life-profile-card/assets/101579892/d89f1dc5-20a3-42f7-bbc5-8e38499fc9a7)

7. voeg daarna eventueel extra velden toe:

![image](https://github.com/r20222/your-tribe-for-life-profile-card/assets/101579892/6d3e2642-60a5-430e-8fda-3f63be57ba27)

8. sla het op door op save te drukken.

9. Ga naar changes:

![image](https://github.com/r20222/your-tribe-for-life-profile-card/assets/101579892/bb2dfa47-48f9-46f1-a8a3-3e71fe405d29)

10. push de changes.

11. Ga naar de repo op de prismic website: 

![image](https://github.com/r20222/your-tribe-for-life-profile-card/assets/101579892/ae9bf9e3-8e27-44ba-9529-e10abc0ec9b0)

12. Daar zie je het als het goed is verschijnen:

![image](https://github.com/r20222/your-tribe-for-life-profile-card/assets/101579892/e234417a-a48e-403c-90ff-05efc5daa487)

13. Vervolgens kan je als je daarop drukt de afbeelding etc toevoegen:

![image](https://github.com/r20222/your-tribe-for-life-profile-card/assets/101579892/1ca7d226-05d2-4b83-85be-87b7f8e893f2)


### Inladen prismic data

In de routes maak je een bestand genaamd +page.server.js en daarin zet je de volgende code om de data op te halen:

```JS
import { createClient } from "$lib/prismicio"

export async function load({fetch, request}){
    const client = createClient({fetch, request})

    const document = await client.getByUID('homepage', 'page', {'fetchLinks': ['homepage.content', 'homepage.title', 'homepage.image', 'homepage.slices']})

    return document.data
}
```

Vervolgens zet je in de +page.svelte:

```HTML
<script>
    export let data
</script>

<section class="top-mobile">
    <h1>{data.title}</h1>
    <p>{data.intro}</p>
</section>
```

Hierdoor komt de data op de pagina.



