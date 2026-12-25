![Preview](assets/preview.png)

![The Bonus Verdict](assets/banner.jpg)

# The Bonus Verdict

**Live:** https://thebullbrew.github.io/bonus-verdict/

## What it does

A year-end bonus judge for anyone staring at a lump sum with three claimants. Enter the gross bonus and its tax bite, your worst debt, and your down-payment fund, and the tool prices three roads on the same net dollars over the same horizon:

- **Kill the debt** — the bonus is simulated against the debt month by month; interest saved is counted, and once the debt dies the freed payment rolls into investments for the rest of the horizon.
- **Feed the house fund** — the down-payment target is a moving target that grows with home prices, so the bonus is priced in months bought back and target growth avoided.
- **Invest it** — the net bonus compounded at your expected return, minus an honest tax/fee drag.

Verdicts come as seals — KILL THE DEBT / FEED THE HOUSE FUND / INVEST IT / SPLIT IT (the split fires when the top two roads land within 10% of each other) — plus a break-even return solver (the return investing must beat to outrun the debt road), a 2–12% return sensitivity table, four presets, saveable cases, and a copy-ready summary.

## The method

No road gets to spend the same dollar twice. The debt road only wins on interest actually avoided plus payments actually freed. The house road only wins on appreciation actually dodged by arriving sooner. Investing only wins on growth net of drag. Guaranteed, tax-free debt interest avoided is treated as what it is: the return every other road has to beat.

## Run it

Open `docs/index.html` in any browser, or serve the `docs/` folder with any static host. No backend, no build step, works offline as a PWA.
