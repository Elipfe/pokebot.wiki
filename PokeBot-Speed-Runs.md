![](https://camo.githubusercontent.com/0282e9b9f403be0d16272db00d87711d6ba24ca8/687474703a2f2f7374617469632d63646e2e6a74766e772e6e65742f6a74765f757365725f70696374757265732f70616e656c2d36303535323238312d696d6167652d633466626563336362383763656363312d3332302e706e67)

# Watch Live
[PokeBot Speed Runs (Live on Twitch)](https://www.twitch.tv/pokebotspeedruns)

# F.A.Q.

**1. What is the purpose of the bot?**

The bot's objective is to beat its best time for the game - this is a speedrun. In other words, as it falls farther behind, the bot will take more and more risks to try to make up time or end the run trying, to prevent finishing runs that cannot PB.

**2. What are seeds?**

PokeBot comes with a built-in run recording feature that takes advantage of random number seeding to reproduce runs in their entirety. Any time the bot resets or beats the game, it logs a number to the Lua console that is the seed for the run. This seed allows you to easily share the run with others.

**3. What are its sum of best splits?**

Sum of bests are meaningless in Pokémon games. Because certain Pokémon (Spearow/Pidgey, Paras/Oddish) can be caught in separate splits, they are excluded from SoB. Additionally, SoB removes nearly all potioning, and assumes red-barring every possible fight, which simply isn't possible for a single run to do. Furthermore, SoB assumes perfect stats - depending on the current run, different, slower strategies may have to be employed. Unlike many other games therefore, sum of best provides no accurate goal time, and is so difficult to interpret properly that it can effectively only be misunderstood.

**4. Why does it keep resetting**

The start of the run contains some of the heaviest RNG (luck) in the run. Encounters, bad Nidoran stats, running out of PokéBalls, and death end many runs early. Once we're past Brock, the run is likely to continue until something goes wrong. The bot resets at only a few key points in the run for major time losses (at Bulbasaur, Nidoran, Mt. Moon, and Surge). The bot takes many risks in attempting to get a fast time, so there are many places it can die, forcing it to start over. In addition, we need to catch a Nidoran with good enough stats to complete the route.

**5. Why isn't it potioning, or dying pointlessly?**

Gen 1 has an interesting, unintended mechanic called "red bar" which activates when your health is at 20% or below. The beeping sound effect causes pokémon cries, and level-up jingles to be skipped over, which saves a significant amount of time over the run. It adds quite a bit of risk to the run, but we can't PB without it.

Any time we're in red bar, a gen 1 miss (all moves have a 1/256 chance to miss), is almost guaranteed to end the run. Again, this is a risk that must be accepted to go for a fast time.

**6. Why is it walking outside the grass when trying to catch Nidoran?**

It's a means of RNG (random number generator) manipulation. It's a little complicated, but is also used by human runners. You can find a technical explanation on [PokemonSpeedRuns](http://wiki.pokemonspeedruns.com/index.php/Pok%C3%A9mon_Red/Blue/Yellow_DSum_Manipulation).

**7. Why does it walk behind Prof. Oak before talking to him?**

Rival moves at half the player's speed. Walking behind costs 7 steps, but reduces Rival's distance by 4 (double this for his speed). This results in one fewer tile's worth of walking time, and is faster.

A good rule of thumb whenever you see the bot doing something strange, but clearly intentional: it's because it's faster :)

**8. Why does it take a strange path through Viridian Forest?**

Many encounters in the forest actually can't give encounters, so it stays on these as much as possible. Therefore, an average Forest will only have 0-1 encounters.

**9. Why does the bot use the Center at full HP?**

We use the Center to restore PP, and to set warp points for Dig. Usually the healing aspect is detrimental, because we lose red bar as a result.

# Nidoran Stat Requirements

### Stats

In gen 1, Pokémon stats are described by HP, attack, defense, speed, and special. Special is used as both an attack and defense measurement for attacks designated as "special" internally.

The minimum stats at level 8 are **25** HP, **14** attack, **11** defense, **13** speed, **11** special.

The maximum stats at level 8 are **27** HP, **16** attack, **14** defense, **15** speed, **13** special.

### Requirements

After defeating Brock about 11 minutes into the run, the bot will check Nidoran's stats after reaching level 8. We need at least 16 attack or 15 speed, and 12 special in order to complete the route efficiently. If any stats are below these levels, the bot will reset and try again. There is about a 22% chance of getting a set of stats we can run with. The stats are then updated after we learn Thrash at level 23.

### DV Charts

The probability of stats are derived from the DV values, which describe the possible stats for Nidoran to have.

**Level 8** (learn Horn Attack)

| Skill\DV | 0  | 1  | 2  | 3  | 4    | 5    | 6    | 7    | 8    | 9    | 10   | 11   | 12   | 13   | 14   | 15   |
|----------|----|----|----|----|------|------|------|------|------|------|------|------|------|------|------|------|
| Attack   | 14 | 14 | 14 | 14 |  14  | _15_ | _15_ | _15_ | _15_ | _15_ | _15_ | _16_ | _16_ | _16_ | _16_ | _16_ |
| Defense  | 11 | 11 | 11 | 12 |  12  |  12  |  12  |  12  |  12  |  13  |  13  |  13  |  13  |  13  |  13  |  14  |
| Speed    | 13 | 13 | 13 | 13 |  13  |  13  | _14_ | _14_ | _14_ | _14_ | _14_ | _14_ | _15_ | _15_ | _15_ | _15_ |
| Special  | 11 | 11 | 11 | 11 | _12_ | _12_ | _12_ | _12_ | _12_ | _12_ | _13_ | _13_ | _13_ | _13_ | _13_ | _13_ |

**Level 23** (learn Thrash)

| Skill\DV | 0  | 1  | 2  | 3  | 4  | 5  | 6  | 7  | 8  | 9  | 10 | 11 | 12 | 13 | 14 | 15 |
|----------|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| Attack   | 49 | 50 | 50 | 51 | 51 | 51 | 52 | 52 | 53 | 53 | 54 | 54 | 55 | 55 | 56 | 56 |
| Defense  | 42 | 43 | 43 | 44 | 44 | 45 | 45 | 45 | 46 | 46 | 47 | 47 | 48 | 48 | 49 | 49 |
| Speed    | 46 | 47 | 47 | 48 | 48 | 48 | 49 | 49 | 50 | 50 | 51 | 51 | 52 | 52 | 53 | 53 |
| Special  | 41 | 42 | 42 | 42 | 43 | 43 | 44 | 44 | 45 | 45 | 46 | 46 | 47 | 47 | 48 | 48 |

If there's one thing to take away from these charts, it's that Nidoran's stats have differentiated much farther at level 23 than level 8. A Nidoran that appears perfect at level 8, may not be quite as promising by 23 after all.
  
 
 
 
 
 
 
 
 
 
(credits to various sources) ;p