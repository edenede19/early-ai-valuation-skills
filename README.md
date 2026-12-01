[README.md](https://github.com/user-attachments/files/35626816/README.md)
# early-ai-valuation-skills

A set of Claude skills for valuing and vetting early-stage AI companies.

Early-stage AI companies are hard to analyze from the outside: there are few public comparables, projected ARR can't be anchored, and detailed data only becomes available after a term sheet and NDA are signed. This repo turns reusable venture valuation approaches into skills that rely only on externally verifiable numbers, so you can get to a defensible range before signing an NDA.

## Skills

| Skill | What it does | Status |
| --- | --- | --- |
| [early-ai-valuation](./early-ai-valuation/SKILL.md) | Estimates a valuation range for an early-stage AI company from two angles: labor cost saved, and the team's market compensation × PS multiple | Available |
| [valuation-to-arr](./valuation-to-arr/SKILL.md) | Derives the implied ARR at each funding round from that round's valuation and stage multiple, then checks round-to-round growth, step-ups and burn for consistency | Available |

## How to use

Add the `SKILL.md` from the relevant folder as a Claude skill, then describe the company you want to evaluate.

## Notes

These skills are screening tools. They give you an anchor and a range, not a precise number. They don't replace formal due diligence and are not investment advice.
