# Freelance price check: a free Claude skill

A Claude skill that suggests a rate or price for one freelance job from the market numbers **you** collected:
it sorts them, shows the median and quartiles, flags outliers and small samples, and gives a suggestion with the
reasoning. It never goes below the floor you set.

It works only on text you paste into the chat. It does not open websites, log in, fetch data or send anything.
You decide the price yourself, and you follow each platform's terms.

## Install

```
npx skills add GoWithWest/freelance-price-check
```

Or copy `skills/price-check/` into your Claude skills folder (`~/.claude/skills/`).

## Use

Paste the job in a few lines, the rates or comparable offers you collected (at least 5, ideally 10 or more), your
number of reviews and your floor, and ask what to charge.

## The full kit

This is one of three skills in the Freelance Proposal Kit. The other two draft a proposal from a job post and your
own profile notes, and check a client from details you paste. The kit is EUR 15, one-time:
https://go.withwest.net/proposal-kit/

## Licence

MIT. Made by WestLabs.
