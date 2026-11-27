<p align="center">
  <img src="docs/coach-logo-256.png" width="180" alt="Coach-logo">
</p>

<h1 align="center">Coach</h1>

<p align="center">
  <b>Din egen manuscoach i Claude.</b><br>
  Fra «jeg har en idé» til ferdig filmmanus – ett spørsmål om gangen.
</p>

<p align="center">
  <a href="#installer-coach">Installer</a> ·
  <a href="#slik-ser-det-ut">Se et eksempel</a> ·
  <a href="#de-fem-stegene">De fem stegene</a> ·
  <a href="https://github.com/MgtyQUINN/coach/releases/latest">Last ned coach.zip</a>
</p>

<p align="center">
  <img alt="Kortfilm" src="https://img.shields.io/badge/kortfilm-✓-E0A526">
  <img alt="Langfilm" src="https://img.shields.io/badge/langfilm-✓-E0A526">
  <img alt="Dokumentar" src="https://img.shields.io/badge/dokumentar-✓-E0A526">
  <img alt="Språk" src="https://img.shields.io/badge/språk-norsk-14213D">
  <img alt="Lisens" src="https://img.shields.io/badge/lisens-CC%20BY%204.0-14213D">
</p>

---

Har du en historie i hodet, men vet ikke hvor du skal begynne? **Coach** er en skill for Claude som tar deg gjennom et filmmanus fra bunnen av – **kortfilm, langfilm eller dokumentar**. Den stiller enkle spørsmål, gir ett kort tips om gangen og sier ærlig fra når noe ikke holder.

**Du skriver selv. Coach hjelper deg å gjøre det bedre.**

<p align="center">
  <img src="docs/02-fra-ide-til-en-setning.png" width="760" alt="En skribent ved skrivebordet. Coach spør: Hva vil du ha frem?">
</p>

## Hvorfor Coach?

- 🎬 **Ett spørsmål om gangen** – «Hva vil du ha frem?», «Hva er poenget?», «Hvilken sjanger?». Ingen forelesninger.
- 💡 **Korte, konkrete tips** – hentet fra det beste innen manusfaget: Syd Field, Blake Snyder, Robert McKee, John Truby og Sheila Curran Bernard (dokumentar).
- 🧭 **Begynnelse, midtpunkt og payoff** – Coach passer på at historien din har alle tre.
- 🎭 **Elleve sjangre** – drama, komedie, thriller, skrekk, krim, romantikk, fantasy/sci-fi, familie og tre typer dokumentar.
- 🗣️ **Replikkhjelp** – «Hva har forandret seg i denne scenen?» og før/etter-eksempler på bedre dialog.
- 💾 **Husker hvor du var** – arbeidet lagres i `historien.md` og `manus.fountain`, så du kan fortsette i morgen.
- 📄 **Ekte manusformat** – skrives i Fountain og kan åpnes i gratis programmer som Beat, Story Architect og Trelby, og eksporteres til PDF.

## De fem stegene

<p align="center">
  <img src="docs/03-begynnelse-midtpunkt-payoff.png" width="760" alt="En vei over åsene med tre skilt: Begynnelsen, Midtpunktet og Payoff">
</p>

| Steg | Coach spør blant annet |
|---|---|
| **1. Idé** | Hva vil du ha frem? Hvilken sjanger? Hvem handler det om, og hva vil hen ha? → én setning som sier hele filmen |
| **2. Begynnelsen** | Hva ser vi i første bilde? Hva setter historien i gang? |
| **3. Midtpunktet** | Hva snur? Hvorfor kan ikke hovedpersonen gå tilbake? |
| **4. Payoff** | Hvilket valg tar hovedpersonen til slutt? Hva plantet du tidlig som kommer tilbake? |
| **5. Skriv manuset** | Scene for scene – «Hva har forandret seg i denne scenen?» |

Si **«sjekk manuset»** når som helst, så får du to ting som fungerer og de tre viktigste forbedringene.

<p align="center">
  <img src="docs/04-skriv-scene-for-scene.png" width="760" alt="En manusside med en gul lapp: Hva har forandret seg i scenen? Ved siden av merkene Kortfilm, Langfilm og Dokumentar">
</p>

## Slik ser det ut

Et utdrag fra en prøvesamtale (forkortet):

> **Du:** jeg vil ha frem at det aldri er for sent å si unnskyld
>
> **Coach:** Du vil vise at det aldri er for sent å si unnskyld. Det er et sterkt tema, fordi nesten alle har en unnskyldning de har utsatt.
> *Tips:* Et tema treffer best når vi ser én person gjøre noe vanskelig – ikke når noen sier temaet høyt i en replikk.
> **Hvilken sjanger ser du for deg?**
>
> **Du:** en gammel mann, Arne, som vil ringe sønnen sin han ikke har snakket med på ti år
>
> **Coach:** Arne vil ringe sønnen sin etter ti år uten kontakt. Bra – en telefonsamtale er et mål vi kan *se* på film.
> *Tips:* Vis frykten gjennom det han gjør. Slår han nummeret og legger på før det ringer, sier det mer enn at han sier han er redd.
> **Hva er det som stopper Arne fra å bare ringe?**
>
> **Du:** han er redd for å bli avvist. og sønnen skal snart flytte til australia
>
> **Coach:** Flyttingen er et godt grep – den gir deg en klokke som tikker. Her er et forslag til én setning som sier hele filmen:
> *Arne vil si unnskyld til sønnen han ikke har snakket med på ti år, men redselen for å bli avvist holder ham tilbake – og om få dager flytter sønnen til Australia, kanskje for godt.*
> **Stemmer den med filmen du ser for deg?**

## Installer Coach

### Claude Code (og andre agenter som støtter skills)

```bash
npx skills add MgtyQUINN/coach
```

Eller hent den rett med git:

```bash
git clone https://github.com/MgtyQUINN/coach.git ~/.claude/skills/coach
```

### Claude på nett, Mac og Windows

1. Last ned **`coach.zip`** fra [siste utgivelse](https://github.com/MgtyQUINN/coach/releases/latest).
2. Åpne Claude → **Innstillinger → Capabilities → Skills** og last opp zip-fila.
3. Slå på Coach.

### Kom i gang

Skriv bare:

```
coach
```

…eller «hjelp meg å skrive et manus», «jeg har en idé til en kortfilm», «fortsett manuset mitt» eller «sjekk manuset».

## Hva er i pakken?

```
coach/
├── SKILL.md              ← coachens regler, velkomstmeldingen og de fem stegene
└── references/
    ├── kortfilm.md       ← 3–15 min: én idé, få personer, festivalråd
    ├── langfilm.md       ← tre akter, vendepunkter, sidetabell
    ├── dokumentar.md     ← treatment, papirklipp, det sentrale spørsmålet, etikk
    ├── sjangre.md        ← elleve sjangre: løftet, tips, spørsmål, vanlig feil
    └── replikker.md      ← replikker og scener, med før/etter-eksempler
```

## Lisens

**Coach** av **Südow** er lisensiert under [CC BY 4.0](LICENSE). Du kan dele og bygge videre på den, også kommersielt, så lenge du krediterer «Coach by Südow» med lenke til dette repoet. Illustrasjonene i `docs/` er © 2026 Südow, alle rettigheter forbeholdt, og omfattes ikke av CC BY. Manusene du skriver med Coach, er dine.

<p align="center"><sub>Laget av Südow – Øyvind Olav Sydow Kleiveland</sub></p>
