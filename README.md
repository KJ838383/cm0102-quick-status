# CM 01/02 tools

Two small browser tools for Championship Manager 01/02. Both run entirely in your browser: the files you pick are only read and never uploaded anywhere.

- **[Squad quick status](https://kj838383.github.io/cm0102-quick-status/)** - open a save and see at a glance who needs a rest, who lacks match practice, who is unhappy, tired, low on morale or injured - in your clubs or any other club's.
- **[Physio 5-20 patcher](https://kj838383.github.io/cm0102-quick-status/cm0102_physio_patcher.html)** (experimental) - patches your own `cm0102.exe` so that physio quality depends on Current Ability instead of being 20 for almost everyone.

## Squad quick status

A one-page tool for Championship Manager 01/02. Open a save, see at a glance who needs a rest, who lacks match practice, who is unhappy, tired, low on morale or injured. Made to be read on a phone.

**Open it:** https://kj838383.github.io/cm0102-quick-status/

### How to use

1. Open the link above.
2. Tap **Choose a .sav file**.
3. Pick your **unzipped** save.

The save is only read in your browser. It is never uploaded anywhere.

A large save can take a while to load. Give it a moment.

### What it shows

Your club opens first. If the save has several human managers, the tab is called **Your clubs** and lists every club managed by a human, so you can switch between them. The page finds them on its own, also in saves where the game does not say who the manager is (a new game, a game with several managers). The **Other clubs** tab shows the squad of any club run by the AI - type part of a club name to find it. Short lists first, a full table at the bottom:

- **Needs a rest** - hidden season-fatigue counter above 1000, and who is close (900-1000). The game never shows this number.
- **Lacking match practice** - counter below -750, and who is close (-750 to -650). A strip shows where every player's counter sits, with marks at -750 and 1000.
- **Unhappy** - the number of CA points each unhappy player loses in every match (the counter is taken off his Current Ability 1:1). High numbers at the start of a new game are normal; they usually drop during the season.
- **Condition below 100%**, split into **freshness x fitness**. Freshness is match tiredness, which a substitution between 55' and 65' repairs. Fitness is training load, which it does not. A player who has not fully recovered from an injury is marked ("capped at 90%" in the list, a star in the full table): the game shows 90% at most for him.
- **Morale below 10** - 10 is the neutral point. Below it a player performs a bit under his Current Ability, is more likely to have an off day, and his unhappiness fades more slowly.
- **Injuries** - out / can play.

Groups with nobody in them are collapsed into one "Nobody in" line.

For other clubs the save may hold values from a few days earlier, so the game screen can differ.

### Background

How the counter, Stamina and the 55'-65' substitution trick work is explained in the forum thread:
[the hidden SEASON-FATIGUE COUNTER, STAMINA and the 55'-65' substitution trick](https://champman0102.co.uk/viewtopic.php?t=11197).

Everything is read straight from the save file, using values found by reading the game's code.

## Physio 5-20 patcher (experimental)

In CM 01/02 almost every physio shows Physiotherapy 20, whatever his Current Ability. This page patches your own `cm0102.exe` (patch 3.9.68) so that physio quality depends on Current Ability instead.

**Open it:** https://kj838383.github.io/cm0102-quick-status/cm0102_physio_patcher.html

1. Open the link above.
2. Pick your own `cm0102.exe`.
3. Download the patched copy (it is named `cm0102_physio.exe`) and use it instead of the original.

Your exe is only read in the browser and never uploaded. **Keep a backup of your exe and your save.**

**This is an experimental version and it has not been fully tested.**

What the staff attributes do, including Physiotherapy, is explained in the forum thread [CM 01/02 STAFF guide: coaches, assistant manager, physio, scouts, chairman, directors – what staff attributes do](https://champman0102.co.uk/viewtopic.php?t=11198). Questions about the patcher are welcome there.

What it does: the game computes a physio's value from his Current Ability and a hidden number that is about 100-125 for almost everybody, which is why the result is 20. The patch keeps the game's own formula and replaces the hidden number with a constant R, so the result depends only on Current Ability. It changes injury length, the medical checks at a transfer, and what the screen and the physio report show.

### Choosing R

R is the strength value on the page. It moves the whole scale: a higher R gives better physios and shorter injuries, a lower R gives weaker physios and longer injuries. You can use any whole number from -30 to 30. If you are not sure, leave it at **10**.

What you get on the screen (Current Ability of the physio, then his Physiotherapy):

| R | CA 0 | CA 50 | CA 100 | CA 150 | CA 200 | 20 from CA |
|---|---|---|---|---|---|---|
| -20 | 5 | 7 | 10 | 13 | 17 | about 234 |
| 0 | 7 | 9 | 13 | 16 | 20 | about 194 |
| **10** | 8 | 11 | 14 | 18 | 20 | about 174 |
| 20 | 9 | 12 | 15 | 19 | 20 | about 154 |
| 30 | 10 | 13 | 17 | 20 | 20 | about 134 |

The table lists whole numbers, because the screen cuts off the decimals.

What it means in the game: the best physio of a club decides how long injuries last. A Physiotherapy of 20 shortens the extra part of an injury (to about 0.75 of it), 15 leaves it as it is, 10 makes it longer (about 1.25 times), and the better the physio, the more often the injury is cut again. A typical physio has Current Ability around 50, so with the default R = 10 he shows 11 and most clubs get longer injuries than before. Pick 20 or 30 if you want a milder change, 0 or lower if you want weaker physios and a bigger difference between clubs.

The second option, **Injury length only**, changes only how long injuries last; the screen then still shows 20.

The page checks the bytes at every place it changes. If your exe is a different version (`cm0102_GDI.exe` is not supported), nothing is changed.

## Feedback

Welcome, preferably in the forum threads: [SEASON-FATIGUE COUNTER and STAMINA thread](https://champman0102.co.uk/viewtopic.php?t=11197) (Squad quick status) and [STAFF guide](https://champman0102.co.uk/viewtopic.php?t=11198) (Physio patcher). For Squad quick status: if a player's numbers do not match what you see in the game, send the player and the dates and I will check them against the code.

## Technical

Two static HTML files, `index.html` (Squad quick status) and `cm0102_physio_patcher.html`, no dependencies, no server. Both run entirely in the browser.
