# CM 01/02 tools

Two small browser tools and four tactics for Championship Manager 01/02. The tools run entirely in your browser: the files you pick are only read and never uploaded anywhere.

- **[Squad quick status](https://kj838383.github.io/cm0102-quick-status/squad_quick_status.html)** - open a save and see at a glance who needs a rest, who lacks match practice, who is unhappy, tired, low on morale or injured - in your clubs or any other club's.
- **[Physio 5-20 patcher](https://kj838383.github.io/cm0102-quick-status/cm0102_physio_patcher.html)** (experimental) - patches your own `cm0102.exe` so that physio quality depends on Current Ability instead of being 20 for almost everyone.
- **[Ambush](#ambush-4-3-1-2)** - a 4-3-1-2 tactic for the original database, built from scratch ([download](https://kj838383.github.io/cm0102-quick-status/Ambush.tct)).
- **[Ambush Unleashed](#ambush-unleashed-3-1-3-1-2)** - a 3-1-3-1-2, the version for the updated databases ([download](https://kj838383.github.io/cm0102-quick-status/Ambush%20Unleashed.tct)).
- **[Ambush Central](#ambush-central-2-1-3-2-2)** - a 2-1-3-2-2 for the October 2026 update, the last of the series ([download](https://kj838383.github.io/cm0102-quick-status/Ambush%20Central.tct)).
- **[Smoke Without Fire](#smoke-without-fire-3-1-3-3-0)** - a 3-1-3-3-0 without strikers for the October 2026 update ([download](https://kj838383.github.io/cm0102-quick-status/Smoke%20Without%20Fire.tct)).

## Squad quick status

A one-page tool for Championship Manager 01/02. Open a save, see at a glance who needs a rest, who lacks match practice, who is unhappy, tired, low on morale or injured. Made to be read on a phone.

**Open it:** <https://kj838383.github.io/cm0102-quick-status/squad_quick_status.html>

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

**Open it:** <https://kj838383.github.io/cm0102-quick-status/cm0102_physio_patcher.html>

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

## Ambush (4-3-1-2)

A tactic for the original 3.9.68 database. Built from scratch, position by position, with and without the ball, based on what I know about the match engine.

**Download:** [Ambush.tct](https://kj838383.github.io/cm0102-quick-status/Ambush.tct)

1. Copy the file to the `Tactics` folder of your game.
2. Load it on the tactics screen and pick your team. Everything else is set in the file.
3. Play the matches yourself if you can. On holiday your assistant changes mentality, counter attack and forward runs during the match.

### How it plays

- Four at the back, three central midfielders, an AMC and two strikers. No wingers, no arrows.
- When you attack, the strikers pull wide and stretch the defence, and the AMC moves into the gap in front of goal. He's the one who scores the most.
- MCL and MCR run into the box, the MC holds the middle.
- DL and DR join in near the box. When the ball is on a wing, they both go forward.
- When the opponents have the ball, the back four and the three midfielders defend. The strikers stay up front and wait for the counter. The AMC only drops back when they attack down a wing close to your goal.
- On their goal kicks we crowd the middle, right in the path of the ball. Some of the goals come from the [goal kick bug](https://champman0102.co.uk/viewtopic.php?t=11207), but most of them have nothing to do with it.

### Who to play at AMC

- He's the most important man in this tactic. He needs a high Attacking Midfielder rating, and the attributes to look for are Finishing (his teammates pass to him more often near the goal, and he's quicker to shoot), Off the Ball and Jumping.
- **Free Role:** if the game lists him as a forward too (AM/F), leave it on No. If he's only an AM, set it to Yes. It helps almost half of these players a lot, and it rarely hurts anyone.

### In the game

W.B.A. won the English title with it: 35 wins in 38 matches, 107 points and 166 goals.

![W.B.A. line-up on the tactics screen](img/ambush_lineup.jpg)

![The final Premier Division table](img/ambush_table.jpg)

### Why the name?

A good ambush looks like nothing at all until it's too late. On paper it's just another 4-3-1-2, and that's exactly what they should think ;)

## Ambush Unleashed (3-1-3-1-2)

The version for the updated databases, built against the AI tactics from the October 2026 update. Playing on the original 3.9.68 database? It does just as well there: in [my league](https://champman0102.co.uk/viewtopic.php?t=11279) it's practically level with [Ambush](#ambush-4-3-1-2), and both are at the top of the table. So just pick the formation you like better.

**Download:** [Ambush Unleashed.tct](https://kj838383.github.io/cm0102-quick-status/Ambush%20Unleashed.tct)

You load it the same way as Ambush.

### What's different

- One of the centre-backs has moved up and plays as a DMC. That gives the team one more man in midfield and more goals, and he still covers the centre-back when they break.
- The strikers wait a little deeper when the ball is in front of the box. On the updates about three teams in four set an offside trap, and on the last line they'd be caught too often.

### How it plays

- A centre-back with two full-backs, a DMC, three central midfielders, an AMC and two strikers. No wingers, no arrows.
- The strikers pull wide and stretch the defence, and the AMC and the midfielders attack the gap in front of goal.
- DL and DR join in near the box. The centre-back and the DMC stay behind and guard against the break.
- When the opponents have the ball, the strikers stay up front and wait for the counter. They only come back when it's in the middle of our own half.
- On their goal kicks we crowd the middle, right in the path of the ball ([the goal kick bug](https://champman0102.co.uk/viewtopic.php?t=11207)).

### Who to play where

- **AMC:** a high Attacking Midfielder rating, Finishing, Off the Ball and Jumping. If the game lists him as a forward too (AM/F), leave Free Role on No. If he's only an AM, set it to Yes.
- **DMC:** he plays Try Through Balls, so besides Tackling and Positioning he needs Passing.

![Racing Santander line-up on the tactics screen](img/unleashed_lineup.jpg)


## Ambush Central (2-1-3-2-2)

The last one of the Ambush series, built for the October 2026 update. In [my October 2026 league](https://champman0102.co.uk/viewtopic.php?t=11280) it's on 76.6 points after 59 seasons, practically level with lerio2's [Headless Diamond](https://champman0102.co.uk/viewtopic.php?t=11268) and ahead of [Ambush Unleashed](#ambush-unleashed-3-1-3-1-2). Playing on the original 3.9.68 database? Stay with Ambush or Ambush Unleashed.

**Download:** [Ambush Central.tct](https://kj838383.github.io/cm0102-quick-status/Ambush%20Central.tct)

You load it the same way as Ambush.

- Two centre-backs, a DMC, three central midfielders, two AMs and two strikers. No full-backs, no wingers, no arrows.
- The strikers pull wide and take the centre-backs with them. The MC and both AMs run into the gap.
- Only the two centre-backs and the DMC stay behind, so it's an open game: 114 goals scored and 39 conceded in 30 matches.
- Mentality is Normal on purpose. On this update it does a little better than Attacking.

![Ambush Central line-up](img/central_lineup.jpg)

## Smoke Without Fire (3-1-3-3-0)

A tactic without strikers for the October 2026 update. The idea of playing without them comes from lerio2 and his [Headless Diamond](https://champman0102.co.uk/viewtopic.php?t=11268), but this one has no wingers and a proper back line: a DL, a DC and a DR.

In [my October 2026 league](https://champman0102.co.uk/viewtopic.php?t=11280) it's on 76.4 points after 57 seasons, close behind the Headless Diamond. On the original 3.9.68 database it gets 80.8, and Ambush and Ambush Unleashed are still better there.

**Download:** [Smoke Without Fire.tct](https://kj838383.github.io/cm0102-quick-status/Smoke%20Without%20Fire.tct)

You load it the same way as Ambush.

- A centre-back with two full-backs, a DMC, three central midfielders and three AMs. No strikers, no wingers, no arrows.
- The AMCL and the AMCR go wide on the last line, and the centre-backs stay with them more than with anybody else. The AMC and the three midfielders run into the gap and score three goals out of four.
- DL and DR join in near the box. The centre-back and the DMC stay behind and guard against the break. When the opponents get near our box, everybody comes back.
- **The three AMs:** use players the game lists as AM/F C. In my league a central AM pays only for his Attacking Midfielder rating, in your game his Attacker rating counts too. Without the right players take about 2 points off the result on the original database, and almost 3 on the update. If a player is only an AM, Free Role on Yes often helps.
- **On the original database** it did a little better with Forward Runs switched on for the AMCL and the AMCR.

![Smoke Without Fire line-up](img/smoke_without_fire_lineup.jpg)

## Feedback

Welcome, preferably in the forum threads: [SEASON-FATIGUE COUNTER and STAMINA thread](https://champman0102.co.uk/viewtopic.php?t=11197) (Squad quick status), [STAFF guide](https://champman0102.co.uk/viewtopic.php?t=11198) (Physio patcher), [Ambush](https://champman0102.co.uk/viewtopic.php?t=11259), [Ambush Unleashed](https://champman0102.co.uk/viewtopic.php?t=11278), [Ambush Central](https://champman0102.co.uk/viewtopic.php?t=11285) and [Smoke Without Fire](https://champman0102.co.uk/viewtopic.php?t=11290) (tactics). For Squad quick status: if a player's numbers do not match what you see in the game, send the player and the dates and I will check them against the code.

For the tactics: your club and league, which database and data update, your exe or patch, the final table (points, goals for and against), and whether you played the matches yourself or went on holiday.

## Technical

Two static HTML files, `squad_quick_status.html` (Squad quick status) and `cm0102_physio_patcher.html`, no dependencies, no server. Both run entirely in the browser.
