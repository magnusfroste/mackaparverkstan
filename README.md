# Mackapärverkstan

En uppgift, några fasta saker och en låda full av prylar. Bygg en kedja av plankor, studsmattor, kanoner och fläktar och tryck på Spela – löser kedjan uppdraget?

![Mackapärverkstan](public/kort.png)

**Spela:** https://mackaparverkstan.skolappar.org · **På Skolappar:** [skolappar.org/app/mackaparverkstan](https://www.skolappar.org/app/mackaparverkstan) · öppen källkod (MIT)

## Om appen

Varje bana har ett uppdrag, några fasta saker och en låda med prylar. Barnet väljer en pryl, sätter den på planen, vrider den och trycker Spela – och ser vad som händer. Går det inte är det bara att flytta och prova igen. Fem uppdrag som blir svårare (planka, studsmatta, nål, kanon, och till sist kanon plus studsmatta i samma kedja) och en fri verkstad där man bygger vad man vill av alla prylar.

Passar barn 7–12 år, iPad eller mobil. Inget att installera, inga köp, ingen inloggning, inga cookies.

Koppling till Lgr22: Teknik, åk 4–6 – ”Egna konstruktioner där man använder mekanismer, elektriska kopplingar samt hållfasta och stabila strukturer.” Varje bana är en egen konstruktion som prövas och ändras tills den håller.

## Läroplanen

Mackapärverkstan följer Lgr22 och tränar det här centrala innehållet:

- **Teknik, åk 7–9 – Arbetsmetoder för utveckling av tekniska lösningar:** Teknikutvecklingsarbetets olika faser: identifiering av behov, undersökning, förslag till lösningar, konstruktion och utprövning. Hur faserna i arbetsprocessen samverkar i det egna arbetet och i teknikutvecklingsarbeten i samhället, till exempel inom arkitektur och kollektivtrafik. (TK.7-9.3.1)

## Om Skolappar

Mackapärverkstan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Mackapärverkstan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Så funkar det

- Varje bana har ett **uppdrag** (t.ex. "Få bollen i korgen"), några **fasta saker**
  (hyllor, boll, korg, kanon) och en **låda med prylar** som barnet får använda.
- Prylarna är statiska eller dynamiska: plankor, studsmattor, vippor, kanoner,
  fläktar, ljus, magneter, ballonger, dominobrickor, hinkar.
- Tryck **Spela** – fysiken körs, och antingen löser kedjan uppdraget eller inte.
  **Igen** rensar bara det barnet lagt ut, de fasta sakerna står kvar.
- Banvalet i rubriken hoppar mellan banorna, och **Fria verkstan** är en sandlåda
  med alla prylar och inget mål.

Banor: 1) Bollen i korgen (planka) 2) Studsa i korgen (studsmatta) 3) Upp med
ballongen (nål) 4) Skjut iväg den (ljus + kanon) 5) Kanon och matta (två system i
kedja: ljus → kanon → studsmatta → korg) 6) Fria verkstan (sandlåda).

## Fysik

Matter.js 0.20.0 ligger lokalt i `public/vendor/` (MIT, licensen bredvid).
Gravitation `1.45`, friktion `0` på ytor, luftmotstånd `0.0002` på bollar, och
studsmattan ger en deterministisk studs (`x: 3.2·cos(angle)`, `y: -9.5`) så att
barnet kan förutsäga resultatet i stället för att gissa.

## Testa banorna utan att spela

`window.__mk` innehåller test-API:t:

```js
__mk.prova(0, [{ typ: "planka", x: 330, y: 400, v: 0.65 }])  // → { klar: true }
__mk.sök(0, [], "planka", [280, 300, 320], [380, 400], [0.55, 0.65])
```

Alla fem målbanorna är verifierade lösbara med `prova()`.

## Bygg och publicera

```bash
docker build -t mackaparverkstan .
docker run -p 8080:8080 mackaparverkstan
```

Drift: nginx:1.27-alpine, port 8080, healthcheck mot `/`.
Bilder och og: `python3 make_assets.py` (PIL, Fredoka lokalt).

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
