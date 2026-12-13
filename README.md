# CM 01/02 Squad quick status

A one-page tool for Championship Manager 01/02. Open a save, see at a glance who needs a rest, who lacks match practice, who is unhappy, tired, low on morale or injured. Made to be read on a phone.

**Open it:** https://kj838383.github.io/cm0102-quick-status/

## How to use

1. Open the link above.
2. Tap **Choose a .sav file**.
3. Pick your **unzipped** save.

The save is only read in your browser. It is never uploaded anywhere.

A large save can take a while to load. Give it a moment.

## What it shows

For your club, short lists first, a full table at the bottom:

- **Needs a rest** - hidden season-fatigue counter above 1000, and who is close (900-1000). The game never shows this number.
- **Lacking match practice** - counter below -750, and who is close (-750 to -650). A strip shows where every player's counter sits, with marks at -750 and 1000.
- **Unhappy** - the number of CA points each unhappy player loses in every match (the counter is taken off his Current Ability 1:1).
- **Condition below 100%**, split into **freshness x fitness**. Freshness is match tiredness, which a substitution between 55' and 65' repairs. Fitness is training load, which it does not. A player who has not fully recovered from an injury is marked with a star: the game shows 90% at most for him.
- **Morale below 10**.
- **Injuries** - out / can play.

Groups with nobody in them are collapsed into one "Nobody in" line.

## Background

How the counter, Stamina and the 55'-65' substitution trick work is explained in the forum thread:
[the hidden SEASON-FATIGUE COUNTER, STAMINA and the 55'-65' substitution trick](https://champman0102.co.uk/viewtopic.php?t=11197).

Everything is read straight from the save file, using values found by reading the game's code.

## Feedback

Welcome, preferably in the forum thread. If a player's numbers do not match what you see in the game, send the player and the dates and I will check them against the code.

## Technical

A single static `index.html`, no dependencies, no server. It runs entirely in the browser.
