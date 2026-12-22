# MangalyaHora

**A free, open, single-file Jyotisha matchmaking tool that gives a clear Go / Go with care / No-Go, and shows its reasons.**

Built and maintained by **Astrogaami** (astrogaami.com). One HTML file. No install, no server, no account.

---

## What it is

MangalyaHora reads two birth charts (the groom, "Raja", and the bride, "Rani") and answers the question an astrologer is actually asked: *should this match go ahead?*

It does not stop at the old point-matching tables. It reads each chart on its own first, then checks the two charts against each other, looks for the red flags that matter most, and gives a verdict you can explain to a family in plain words.

- **Verdict:** GO, GO WITH CARE or NO-GO, with a score out of 100.
- **Reasons shown:** every verdict lists the exact checks behind it, in plain language and in technical form.
- **Two views:** an astrologer console (full detail, notes, manual override) and a client report (clean, printable, A4).

## How it reads a match

1. **Each chart on its own.** Is the 7th house, its lord and the lagna lord under pressure from the 6th, 8th and 12th?
2. **The match.** Five lord-pair checks, four marriage flags for each partner, and the marriage, family and children picture.
3. **Red flags.** A few patterns, such as both charts strained at once, force a NO-GO whatever the score says.
4. **Your call.** The astrologer can override any verdict and add notes. The tool advises; the astrologer decides.

Kuja and Sarpa dosha, longevity and planet strength are shown for information only. They do not change the verdict.

## Features

- **Two ways to enter a chart:** paste JHora chart text, or type the date, time and place of birth. Place search uses free online data, and the time zone follows the birth date (summer time and old zone rules included).
- **Built-in ephemeris:** Lahiri ayanamsa, true node, Placidus ascendant. Checked against Swiss Ephemeris on 600 random births: planets within 0.15 degrees. It warns when a Lagna or planet sits close to a sign edge, so an uncertain birth time is flagged.
- **Marriage number per person:** read a first marriage (7th house), second (9th), third (11th), then the 1st, 3rd and 5th. Raja and Rani are set independently, so you can look at his first marriage against her third.
- **Save and reopen:** client cases save to a file and open again later.
- **Print or export:** client report to PDF, or an image of the chart.
- **Works offline,** except for the place search.

## Who it helps

- **Practising astrologers:** a consistent first pass with reasons, instead of re-deriving every check by hand. The same questions get asked of every couple.
- **Students of Jyotisha:** see how a verdict is built, step by step, and test your own judgment against it.
- **Researchers:** the rules sit in one place, are readable, and were tuned against a published test set. You can change a rule and see what happens to the results.
- **Families:** the client report explains the result in simple language.

## How well does it work

Honest answer: it is a research tool, not an oracle.

It was developed and tested against a research collection of about 80 couples with known outcomes (happy marriages and troubled or separated ones). On the 54 couples it gave a clear verdict for, it got three out of four right, and sent 9 to astrologer review instead of guessing. It made 6 serious misses (a troubled marriage marked GO, or a happy one marked NO-GO).

Please read this carefully:

- The rules were tuned on that same collection, so real-world accuracy on new couples is likely lower.
- The collection is small and was gathered from astrologers' case files, so it is not a random sample of marriages.
- Later marriages (second and beyond) have **not** been tested at all, because the collection has only first marriages.
- A score is a position among the study couples, not a probability that a marriage will last.

Use it to support a reading, not to replace one.

## Privacy

Everything runs in your browser. Charts are not uploaded anywhere and are saved only if you press Save. The one network call is the place search, which sends only the place name you type to a free public geocoding service. Exporting an image loads one open-source library from a public CDN.

## Using it

1. Download `MangalyaHora.html`.
2. Open it in any modern browser.
3. Click **Input Charts**, enter both people (paste or birth details), choose **Analyze Match**.

## Contributing

Pull requests, bug reports and test couples are welcome. The most useful contribution is **new couples with clear outcomes and dates** (including separations), because the main limit today is how few there are. Please remove names and contact details from anything you share.

## Disclaimer

This tool offers astrological guidance for study and discussion. It is not a prediction, a guarantee, or advice on any life decision. Marriage decisions belong to the people involved.

## Credits and licence

Created by **Astrogaami**. Licence: *(choose before publishing, for example MIT for the code and CC BY for the write-ups)*.

astrogaami.com
