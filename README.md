# Kotten och kroppen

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
