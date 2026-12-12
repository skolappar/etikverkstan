# Etikverkstan

Etikverkstan is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://etikverkstan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/etikverkstan

> Träna konsekvensetik, pliktetik, dygdetik och relationsetik på dilemman ur vardagen – känn igen argument, bygg egna och väg följder.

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

Träna konsekvensetik, pliktetik, dygdetik och relationsetik på dilemman ur vardagen – känn igen argument, bygg egna och väg följder.

![Etikverkstan](https://www.skolappar.org/images/395113fbaeaacfe77501714db8efb218.png)

**Spela:** https://etikverkstan.skolappar.org · **På Skolappar:** [skolappar.org/app/etikverkstan](https://www.skolappar.org/app/etikverkstan) · öppen källkod (MIT)

## Om appen

Etikverkstan tränar fyra etiska modeller på dilemman ur en tonårings vardag: en kompis hemlighet, en hittad plånbok, en bild i gruppchatten, festen mot ett löfte, fusk på ett prov, spårvagnsproblemet och en AI som bedömer elever orättvist. Eleven drar argument till rätt modell, bygger egna argument där hen själv väljer sida, väger följder på en konsekvensvåg och ser hur samma dilemma landar olika i olika modeller. Appen säger aldrig vad som är rätt. Poäng ges bara för att känna igen och använda modellerna, och efter varje fel svar kommer en förklaring.

Lgr22: RE.7-9.3.1, RE.7-9.3.2. Gratis, utan konto och utan reklam.

## Läroplanen

Etikverkstan följer Lgr22 och tränar det här centrala innehållet:

- **Religionskunskap, åk 7–9 – Etik och livsfrågor:** Grundprinciper inom några etiska modeller, till exempel konsekvensetik och pliktetik. (RE.7-9.3.1)
- **Religionskunskap, åk 7–9 – Etik och livsfrågor:** Analys av och reflektion över etiska frågor utifrån elevernas egna argument samt utifrån tolkningar inom religioner och andra livsåskådningar och utifrån etiska modeller. Sådana frågor kan till exempel handla om frihet, rättvisa och solidaritet. (RE.7-9.3.2)

## Om Skolappar

Etikverkstan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Etikverkstan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Stationer

1. **Vilken modell?** – dra ett argument till den modell det bygger på (6 av 24 argument).
2. **Bygg ett argument** – välj själv vad du skulle göra, välj sedan det skäl som passar en given
   modell (5 av 6 dilemman × 4 modeller × 2 val).
3. **Konsekvensvågen** – dra följder till det val de hör till, räkna ihop plus och minus och se
   vågen tippa (2 av 6 dilemman, 3 av 5 följder var).
4. **Fyra glasögon** – samma dilemma genom fyra modeller; vart leder varje resonemang? Sedan en
   jämförelse (2 av 6 dilemman).
5. **Slutquiz** – 8 av 24 frågor, med förklaring efter varje svar.

Fel svar ger en förklaring ("så här är det") och oftast ett nytt försök.

## Filer

- `index.html` – skärmarna · `content.js` – modeller, argument, dilemman och quiz · `app.js` – stationerna
- `core.js` och `style.css` – Skolappars stationsmall (oförändrade) · `app.css` – appens utseende

Ren HTML, CSS och JavaScript utan byggsteg. Inget lämnar enheten utom Skolappars anonyma
kodsnutt (`kotten.js`); stjärnor och ljudval sparas i `localStorage`.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
