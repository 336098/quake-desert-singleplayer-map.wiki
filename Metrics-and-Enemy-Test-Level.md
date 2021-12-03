# Metrics
In order to help with the creative process, I compiled a list of good measurements to take into consideration when working in the level editor. I designed a small test arena using the prototype textures and jotted down some key notes as follows:

1. The narrowest path to be used should be 64 Quake units wide. The player can technically walk on 48 unit paths, but the amount of wiggle room is basically nonexistent, so I'd advised against going smaller than 64.

2. A standard path's size feels good at about 128 units. This is double the minimum width, and provides enough room for strafing left and right to dodge projectiles or evade enemies in the hall, but also is still enclosed enough that it feels like a passageway and not an open space.

3. A good size for doorways seems to be about 80 units wide. This means that if someone is trying to use the smallest pathway, a doorway won't really connect well to that and it would instead just need to be a break in the wall. These doorways can serve as a bottleneck for standard paths, and should be the right size to feel like a point of entry while still remaining large enough for the player to not get stuck on.

4. Standard vertical cover is 48 units high and 40 units wide. 32 units wide also seems to provide enough cover, but is quite tight so it is best not to use for standard.

5. A standard jump up feels good at around 32 units.

6. For a natural and easy-feeling jump, any gap within the amount of 120 to 144 units provides a good distance to clear without much of a challenge.

7. For a difficult jump forward, 240 units is very close to the farthest possible distance you can clear on an even surface. Any higher and the gap will be impossible to reach. In order to clear this jump, the player will need to hit it at the right angle forward. Any deviation will most likely make them fail. For this reason, you may want to decrease the amount unless the jump is supposed to be very precise, but this does fit the description of a jump to be used sparingly.

8. Steps should be used anywhere from 4 to 8 units per step in order for it to look and feel organic to the player. Steps less than 4 units would create unneeded geometry where a ramp would better suffice. It's advised to also use a clipping brush to create an invisible ramp up the steps if the player doesn't like their head bobbing as they go up the stairs.
![](https://i.imgur.com/qZEKoMb.png)

9. Describing the "steepness" of a ramp is a bit difficult, so I suppose a good average size that was found is the result of a 120 unit high and 184 unit long box sliced in half diagonally. The steepness created looks natural, but it should be noted that the player can climb up some incredibly steep surfaces; some of which look like they wouldn't even be able to. I'd usually advise against it because it just looks and feels strange to do so, but it still is possible if it really is needed.

10. A standard room's minimum ceiling seems to be best at 168 units from the ground. Depending on the size and purpose of the room, it can extend much higher than this, and I'd actually recommend it if the room is trying to convey a sense of majesty or scale.

11. A confined room's ceiling should probably be no less than 136 units from the ground. Perhaps passageways can be smaller, but ultimately it's best to avoid having players bump their heads on any ceiling.
![](https://i.imgur.com/Ii0DnpM.png)

12. For a short hallway, a decent distance that serves just a means to transition between rooms with a quick travel time seems to be anywhere between 264 and 296 units. These measurements could also be used for a small room with maybe a few enemies, but it would be hard to pack any sort of puzzle or platforming in it.

13. A much longer hallway can be something around the range of 776 units. Anything longer and the player might get bored with that section of the level unless something is chasing them through the hall or there is something else interesting going on to keep them occupied.

***

# Enemy Testing
## Ranged
While at first I figured ranged enemies would require cover to stand behind in order to counteract, it turns out that ranged enemies (the soldiers) are quite poor shots. Just moving around them will cause them to miss, as it seems they don't aim-predict your movement. The only real danger these enemies will pose is if you are in a confined space, since you won't have anywhere to move and avoid their shots. These types of enemies also function poorly in a group setting, since they can damage each other on accident and may end up helping the player with friendly fire. Ultimately, ranged enemies seem best fit for tight corridors provided there are spots for cover.

## Melee
The knight units were used to test the melee group. The first thing I noticed was that they were much more burly than the ranged and took double the shots to kill. They also seemed to function decently when used in a group against the player. As expected, any sort of elevation difference will trivialize these enemy types, so it's best to fight on flat ground. I found they work best when paired with a large room to give the player ample space to run around and shoot while they pursue.

## Swarmer
Tarbabies were used for the swarmer test, and proved to be quite comparable to the melee results. The biggest difference was that they could jump quite high, so when fighting in areas with varying elevation, they can still navigate to the player. The sporadic movement made these enemies difficult to hit, so it may turn out to be frustrating to fight a large pack of these all at once. I think just a couple at a time will provide enough challenge, but I found these types to be somewhat interchangeable with melee units in terms of their relevancy.

## Heavy
Heavy units are the biggest change from any other type. All heavy units in the game are either considered to be bosses or mini-bosses. They hit incredibly hard and even move fast despite being so large (the shambler was the one being tested). I tried fighting them in a group setting, and that is definitely not the way these enemies were meant to be implemented. Because of how many resources must be dumped into downing them and with how hard they hit, they are best to be used sparingly or at critical points during a level, such as an end boss.