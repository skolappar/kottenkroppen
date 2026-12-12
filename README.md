# Kotten och kroppen

Kotten och kroppen is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kottenkroppen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kottenkroppen

> Peka på rätt organ inuti kroppen: hjärnan, lungorna, hjärtat, matstrupen, levern, magsäcken, tunntarmen och tjocktarmen. Frågan skrivs ut och läses upp – nivå 1 ger namnet, nivå 2 vad organet gör och nivå 3 hur organen hjälps åt. Biologi åk 4–6, gratis och utan inloggning.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Peka på rätt organ inuti kroppen: hjärnan, lungorna, hjärtat, matstrupen, levern, magsäcken, tunntarmen och tjocktarmen. Frågan skrivs ut och läses upp – nivå 1 ger namnet, nivå 2 vad organet gör och nivå 3 hur organen hjälps åt. Biologi åk 4–6, gratis och utan inloggning.

![Kotten och kroppen](public/kort.png)

**Spela:** https://kottenkroppen.skolappar.org · **På Skolappar:** [skolappar.org/app/kottenkroppen](https://www.skolappar.org/app/kottenkroppen) · öppen källkod (MIT)

## Om appen

Kroppen står på skärmen med åtta organ utritade på sina platser. Kotten frågar och barnet pekar på organet – tryckytan är organets egen form, så det gäller att känna igen både utseende och placering.

Nivå 1: organets namn ("Peka på magsäcken.")
Nivå 2: organets uppgift ("Vilket organ pumpar blodet runt i kroppen?")
Nivå 3: samverkan – matens väg genom kroppen (matstrupe, magsäck, tunntarm, tjocktarm) och par av organ som arbetar ihop, till exempel lungorna och hjärtat när musklerna behöver mer syre.

Frågan skrivs ut och läses upp på svenska, så den som har svårt att läsa kan spela ändå. Fel svar kostar inget: Kotten funderar, frågan upprepas och efter två försök lyser rätt organ. Rätt svar ger en förklaring i en mening – vad organet gör.

Sex frågor per runda, en stjärna för varje avklarad fråga, och en ny nivå när fyra av sex går rätt. Ingen inloggning, ingen reklam, inga länkar ut och inga uppgifter om barnet.

Läroplanskoppling (Lgr22), biologi åk 4–6: "Människans organsystem. Några organs namn, utseende, placering, funktion och samverkan." Fakta är skrivna efter Skolverkets kursplan och allmänna beskrivningar av organsystemen; källan anges på startskärmen.

## Läroplanen

Kotten och kroppen följer Lgr22 och tränar det här centrala innehållet:

- **Biologi, åk 4–6 – Kropp och hälsa:** Människans organsystem. Några organs namn, utseende, placering, funktion och samverkan. (BI.4-6.2.1)

## Om Skolappar

Kotten och kroppen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kotten och kroppen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.mjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
