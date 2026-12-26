# CM 01/02 tools

Two small browser tools and two tactics for Championship Manager 01/02. The tools run entirely in your browser: the files you pick are only read and never uploaded anywhere.

- **[Squad quick status](https://kj838383.github.io/cm0102-quick-status/squad_quick_status.html)** - open a save and see at a glance who needs a rest, who lacks match practice, who is unhappy, tired, low on morale or injured - in your clubs or any other club's.
- **[Physio 5-20 patcher](https://kj838383.github.io/cm0102-quick-status/cm0102_physio_patcher.html)** (experimental) - patches your own `cm0102.exe` so that physio quality depends on Current Ability instead of being 20 for almost everyone.
- **[Ambush](#ambush-tactic)** - a 4-3-3 tactic, built from scratch ([download](https://kj838383.github.io/cm0102-quick-status/Ambush.tct)).
- **[Ambush Strikerless](#ambush-strikerless-tactic)** - the same tactic without a central striker ([download](https://kj838383.github.io/cm0102-quick-status/Ambush%20Strikerless.tct)).
- **[Ambush Anywhere](#ambush-anywhere-tactic)** - Ambush with different player instructions, for the original database and the data updates ([download](https://kj838383.github.io/cm0102-quick-status/Ambush%20Anywhere.tct)).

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

## Ambush (tactic)

Formerly Husaria Ambush. A 4-3-3 built from scratch. Every position, with and without the ball, was drawn on an empty pitch, based on what I know about the match engine.

**Download:** [Ambush.tct](https://kj838383.github.io/cm0102-quick-status/Ambush.tct)

Playing on one of the data updates? Take [Ambush Anywhere](https://kj838383.github.io/cm0102-quick-status/Ambush%20Anywhere.tct). It works everywhere, except in Serie A on the update ;)

1. Copy the file to the `Tactics` folder of your game.
2. Load it on the tactics screen and pick your team. Everything is set in the file.
3. Play the matches yourself if you can. On holiday your assistant changes mentality, counter attack and forward runs during the match, so you don't see the tactic as it is.

### How it plays

- Four at the back, three central midfielders, three strikers. No wingers, no arrows.
- When you attack through the middle, FCL and FCR pull wide and the FC stays in front of goal. He gets more chances than anyone, so put your best finisher there, ideally one who can head the ball.
- MCL and MCR run into the box, the MC stays behind them and holds the middle.
- DL and DR hold back while you build up through the middle and join in near the box. When the ball is on a wing in their half, both go forward, the far one too, wide on his own side.
- When the opponents have the ball, the back four and the three midfielders do the defending. The three strikers stay up front on the last line, spread across the pitch and ready to break. FCL and FC come back only for corners and free kicks near your goal.
- On their goal kicks the strikers stand together in the middle, right in the path of the ball. Some of the goals come from the [goal kick bug](https://champman0102.co.uk/viewtopic.php?t=11207) in the game. Every tactic gets a few of those and this one is built to get more, but it isn't the main weapon. Most of its goals have nothing to do with it: the whole tactic is built to work in every match, home or away, against any opponent.

It should work in any league and with any club, big or small, on the original database and on the newer updates. The updates are harder for every tactic, because about three AI teams in four use the offside trap there, so expect about 10 points less a season. If it doesn't work with yours, that's exactly what I want to hear, best in the [forum thread](https://champman0102.co.uk/viewtopic.php?t=11259).

### Why the name?

A good ambush looks like nothing at all until it's too late. On paper this is just another 4-3-3, and that's exactly what they should think ;)

## Ambush Strikerless (tactic)

Formerly Husaria Wings. This is Ambush without a central striker. The SC slot is empty and the front three are FL, AMC and FR. With the ball they use the same spots as the strikers in Ambush. When the opponents have the ball, all three stay up front on the last line, a bit closer together than in Ambush, and the other seven defend.

**Download:** [Ambush Strikerless.tct](https://kj838383.github.io/cm0102-quick-status/Ambush%20Strikerless.tct)

- The FL is the key man. With the ball he comes inside (arrow to FCL) and takes the striker's place in front of goal. Pick a forward who can play both on the left and in the middle.
- The AMC (no arrow) covers the left side that the FL leaves.
- The FR (arrow to FCR) keeps to the right and comes inside when the ball is on the other wing.
- Keep these three together. With AML and AMR instead, or with an FCL in place of the AMC, it scores a lot less.

Which one should you take? This one if your best scorer is a wide forward, Ambush if he's a classic central striker. On the original database there's hardly any difference between the two. On the newer updates Ambush is better, by about 3 points a season.

## Ambush Anywhere (tactic)

On paper it looks just like Ambush: the same formation and nearly the same positions. What's different is who makes the runs. Only the MC and the SC go forward. Even the full backs hold their positions, though they still carry the ball up the wing when there's space. The wide forwards stay wide and look for them with through balls. The three midfielders run with the ball when they have space, and they drop a bit deeper while the opponents are building up from the back.

**Download:** [Ambush Anywhere.tct](https://kj838383.github.io/cm0102-quick-status/Ambush%20Anywhere.tct)

- **Original database:** the same as Ambush: about 2.75 points a match, on average for a strong, a mid-table and a weak club.
- **October 2026 update:** about a point a season more than Ambush.
- **Serie A on that update:** the one exception to "anywhere". Don't use any version of Ambush there, but I'll find a way to crack that one too ;)

Which one should you take? On the original database Ambush if you want your SC to be the star, because here the MC arrives in the box as well. On the data updates this one.

## Feedback

Welcome, preferably in the forum threads: [SEASON-FATIGUE COUNTER and STAMINA thread](https://champman0102.co.uk/viewtopic.php?t=11197) (Squad quick status), [STAFF guide](https://champman0102.co.uk/viewtopic.php?t=11198) (Physio patcher) and [Ambush](https://champman0102.co.uk/viewtopic.php?t=11259) (tactic). For Squad quick status: if a player's numbers do not match what you see in the game, send the player and the dates and I will check them against the code.

For the tactics: your club and league, your exe or patch, the final table (points, goals for and against), and whether you played the matches yourself or went on holiday.

## Technical

Two static HTML files, `squad_quick_status.html` (Squad quick status) and `cm0102_physio_patcher.html`, no dependencies, no server. Both run entirely in the browser.
