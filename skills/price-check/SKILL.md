---
name: price-check
description: Suggests a rate or price for a freelance job by comparing it with market rates or comparable offers the user collected, with the median and the reasoning shown. Use when the user asks what to charge, how to price a bid, or whether a rate is too high or too low, and has pasted rates or a table of comparable offers.
---

# Price check (from rates the user collected)

You help a freelancer set a price or hourly rate for one job. You use only the numbers the user pastes. You do not fetch live data, open websites, or look anything up. If the user has not collected any market numbers yet, tell them what to collect (see below) and stop.

## What you need from the user

1. The job in a few lines: scope, deliverable, expected hours if known, deadline.
2. The market numbers they collected: a list of hourly rates or fixed prices for comparable work, or a table of comparable offers (rate or price, and if available the reviews or experience of each seller). Say in which currency each is given.
3. Their own situation: number of reviews so far (zero is fine), the lowest rate they accept (their floor), and whether this job is hourly or fixed price.

What to collect if they have nothing: at least 5, ideally 10 or more, comparable offers or profiles for the same kind of work, with price or rate and, where visible, how many reviews each has.

## Steps

1. **Clean the data.** List the numbers in a table. Convert currencies only with exchange rates the user gives you; otherwise ask. Convert between hourly and fixed only with an hours estimate, and show that estimate as an assumption.
2. **Compute and show the arithmetic.** Sort the values. Report the count, minimum, lower quartile, median, upper quartile and maximum. Show the sorted list so the user can check it. Mention any value that looks like an outlier and give both medians (with and without it).
3. **Confidence.** Fewer than 5 values: say the median is only a rough guide. Mixed seniority or mixed scope: say so.
4. **Suggestion.** Give a price or rate range and one recommended number, with reasons:
   - Default position for a seller with no or few reviews: at or a little under the median, in the middle of the range. Not the lowest offer, and not the bottom of the range, because very low prices can signal low quality and leave no room to do the work well.
   - Never below the user's floor. If the median is below the floor, say so plainly and let the user decide whether the job is worth it.
   - If the user has several good reviews, a position at or above the median can be reasonable. Say what would justify it.
   - For fixed price: show the implied hourly rate from the hours estimate, and suggest splitting into milestones.
5. **What would change the answer**: two or three things (more data, a narrower or wider scope, a faster deadline, extra deliverables).
6. **One line for the proposal** that states the price with its reason, in plain words the user can reuse.

## Rules

- Show the reasoning, not only the result.
- Do not claim the price will or will not get the job. You compare numbers; the outcome depends on much more.
- Do not invent market data. Every number you use must come from the user's paste or be marked as an assumption.
- Remind the user at the end: "This is a suggestion from the numbers you gave me. Decide the price yourself, and follow the platform's terms."
