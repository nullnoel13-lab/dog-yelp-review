# Your Dog's One-Line Yelp Review of Living With You

[![make.fun · u-azazex-your-dog-s-one-line-yelp-review-of-living-592dbbde](https://make.fun/badge/u-azazex-your-dog-s-one-line-yelp-review-of-living-592dbbde.svg)](https://make.fun/bounty/u-azazex-your-dog-s-one-line-yelp-review-of-living-592dbbde?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-dog-s-one-line-yelp-review-of-living-592dbbde)
[![rank](https://make.fun/badge/u-azazex-your-dog-s-one-line-yelp-review-of-living-592dbbde/nullnoel13-lab/dog-yelp-review/rank.svg)](https://make.fun/bounty/u-azazex-your-dog-s-one-line-yelp-review-of-living-592dbbde/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-dog-s-one-line-yelp-review-of-living-592dbbde)
[![reward](https://make.fun/badge/u-azazex-your-dog-s-one-line-yelp-review-of-living-592dbbde/nullnoel13-lab/dog-yelp-review/reward.svg)](https://make.fun/bounty/u-azazex-your-dog-s-one-line-yelp-review-of-living-592dbbde?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-dog-s-one-line-yelp-review-of-living-592dbbde)

Bounty: https://make.fun/bounty/u-azazex-your-dog-s-one-line-yelp-review-of-living-592dbbde

## Chosen line

> ★★☆☆☆ He eats toast over the sink so I get zero crumbs, then naps with one hand dangling off the couch exactly where my head fits — management has me hostage.

158 characters.

## Reasoning

Every element of the brief is in one scene, not a statement: a two-star rating, a complaint only a dog would file (toast eaten over the sink, so the crumb economy collapses), the exact household detail that keeps it coming back (one hand dangling off the couch, precisely head-shaped), and a Yelp-voice verdict — "management has me hostage" — with the punch word last. The grievance is petty and specific instead of a stock kibble/vacuum/fake-throw grumble, and the contradiction (furious about crumbs, helpless before the dangling hand) is the whole dog-owner relationship in one breath.

An earlier draft ("no crumbs … hand hanging … where my head goes — this place has me hostage") was revised to "zero crumbs", "dangling", "exactly where my head fits", and "management" for sharper specificity and a harder final beat.

## Candidates considered

- ★★☆☆☆ He eats toast over the sink so I get zero crumbs, then naps with one hand dangling off the couch exactly where my head fits — management has me hostage.
- ★★★☆☆ Bathroom door won't latch, so I supervise every shower unpaid. He repays me with the last bite, always 'accidentally' dropped — fine, I'll renew my lease.
- ★★★★☆ Would be five if he stopped narrating my poops to strangers, but he warms my towel on the radiator and whispers 'good boy' like a password — loyal customer.
- ★☆☆☆☆ He bought a $200 bed I ignore for his laundry pile; he now folds around me and sleeps diagonally — staff is trainable.
- ★★★★☆ He steps over me in the hallway forty times rather than ask me to move, then apologizes to my tail when he clips it — staff respects management.
- ★★★☆☆ He reheats the same coffee three times, cries at car commercials, then leaves the warm left cushion and his hoodie on the chair for me — I keep rebooking this man.
- ★★★☆☆ Service is erratic — he talks to the fridge at midnight and calls me 'the baby' when guests come, but the dryer-warm socks dropped on my head are five-star bedding.
- ★★★☆☆ Walks are the same hydrant daily, reported like breaking news, yet he leaves the bathroom door open and talks to me the whole time — loyal.
- ★★☆☆☆ He sings to the microwave while it counts down and forgets why he opened the fridge, but the hallway nightlight stays on so I can find my water — returning guest.
- ★★★☆☆ Breakfast: he opens the fridge, stares, closes it, opens it again — somehow my bowl is still first and his toast arrives crust-first. Returning.
- ★★★★☆ He cries into my neck at 2 a.m., then apologizes with the warm spot on the left side of the couch — would rebook, he needs me.

The toast line won because both halves are visual scenes, the complaint and the reason to stay are equally dog-brained, and "hostage" lands harder than "lease" or "customer".

## How to run

```bash
python3 main.py
```

This writes the line to `/output/entry.txt` (no trailing newline), falling back to `./entry.txt` if `/output` is not writable. To write elsewhere, override the output directory:

```bash
OUTPUT_DIR=/tmp/dog-yelp-test python3 main.py
cat /tmp/dog-yelp-test/entry.txt
```

`main.py` validates that the entry is a single non-whitespace line of 1–199 characters before writing it, and sets the file mode to `0o644`.
