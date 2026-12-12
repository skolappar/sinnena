# Kroppen och sinnena med Kotten

Kroppen och sinnena med Kotten is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://sinnena.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/sinnena

> Peka på kroppsdelar, välj vilket sinne du använder och visa vad kroppen behöver – Kotten läser upp allt, inget behöver läsas. För 3–5 år.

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

Peka på kroppsdelar, välj vilket sinne du använder och visa vad kroppen behöver – Kotten läser upp allt, inget behöver läsas. För 3–5 år.

![Kroppen och sinnena med Kotten](https://www.skolappar.org/images/541742fecb7380e06a1f2d56ff1dbd24.png)

**Spela:** https://sinnena.skolappar.org · **På Skolappar:** [skolappar.org/app/sinnena](https://www.skolappar.org/app/sinnena) · öppen källkod (MIT)

## Om appen

Tre korta lekar om kroppen och sinnena för förskolebarn, med Kotten som guide. I Var är …? trycker barnet på huvudet, magen, knät eller tårna på ett barn – barnen har olika hudfärg och hår – och får sedan göra en rörelse med sin egen kropp: Klappa på dina knän! I Sinnena väljer barnet öga, öra, näsa, tunga eller hand till en bild, till exempel en regnbåge, en ringande klocka eller en glass. I Vad behöver kroppen? hjälper barnet ett trött, hungrigt eller törstigt barn med sömn, mat, vatten, rörelse eller handtvätt. Allt läses upp, och fel kostar ingenting.

## Läroplanen

Kroppen och sinnena med Kotten är gjord för förskolan och utgår från förskolans läroplan, Lpfö 18.

- motorik, koordinationsförmåga och kroppsuppfattning, och förståelse för hur viktigt det är att värna
  om sin hälsa och sitt välbefinnande – body parts, movements, what the body needs;
- förmåga att urskilja, utforska och samtala om naturvetenskap – the five senses;
- ett nyanserat talspråk, ordförråd och begrepp – the words for body parts and senses.

## Om Skolappar

Kroppen och sinnena med Kotten är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lpfö 18 för förskolan, Lgr22 för grundskolan), är gratis att använda och är öppen källkod. Kroppen och sinnena med Kotten körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

## The games (five tasks each, then Kotten cheers and asks "en gång till?")

1. **Var är …?** – a friendly child figure (drawn in `figure.js`, five looks with different skin tones
   and hair, t-shirt and shorts). Kotten asks for a body part (huvudet, magen, handen, tårna, knät;
   at level 2 also axlarna, armbågen, näsan); the child taps it. A right tap is followed by a small
   movement to do with one's own body ("Klappa på dina knän").
2. **Sinnena** – a picture (a rainbow, a butterfly, a ringing clock, a singing bird, a flower, buns,
   ice cream, strawberries, a teddy bear, snow) and two or three sense organs (eye, ear, nose, mouth
   with tongue, hand). Tap the organ, or drag it onto the picture.
3. **Vad behöver kroppen?** – a child who is tired, hungry, has muddy hands, is thirsty or has sat still
   too long; choose what the body needs (sleep, food, washing hands, water, running and playing).

Nothing needs to be read: every question and every answer is a recorded line (`ljud/`, Shipholm's
`speak`, voice omni; texts in `ljud/lines.json`, 45 lines), repeated by tapping Kotten. A wrong try
gets a gentle spoken hint ("Nästan! Titta en gång till."), the target wiggles and is marked with ✗;
after two tries Kotten shows the answer (a pulsing ring) and the child taps it. No timer, no score
to lose. Level 2 comes after a round with at most one miss, level 1 again after a hard round.

## Play data

Through Skolappar's snippet (`window.skolappar?.event`): `round_start`, `level` (Var är: 1–2,
Sinnena: 3–4, Vad behöver kroppen: 5–6), `hint` per wrong try, `round_done` with the share right on
the first try, `sound_off`. Progress (level and rounds per game, sound on/off) is kept in
`localStorage` only.

## Pictures

Kotten: the official pictures from skolappar.org/kotten (`bilder/kotten/`). The child figure is drawn
in `figure.js`. The other pictures in `bilder/` are from Shipholm's `draw`.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
