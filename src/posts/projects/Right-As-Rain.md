---
title: Right As Rain
description: An asymmetric weather themed PVP bullet hell with an affinity for puns.
published: true
highlight: true
priority: 100
backgroundColor: "#350A0CCC"
borderColor: "#FD763FFF"
titleColor: "#FD763FFF"
textColor: "#FD763FFF"
iconsrc: right-as-rain
iconAltText: Right As Rain
skills:
  - Unity
  - C#
  - Netcode
  - Object Pooling
  - Systems Design
---
<script>
  import inheritanceSrc from '../tools/SO Char Controller/CharacterActionInheritance.png' ;
  import actionsSrc from './Right As Rain/Actions.png' ;
  import valuemodsSrc from './Right As Rain/ValueMods.png' ;
</script>
<center><iframe width="560" height="315" src="https://www.youtube.com/embed/s46uNMMUKfg?si=XAgV0tqiV5EpptVM" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></center>

# The Concept
Right as Rain is an asymmetric weather themed PVP bullet hell with an affinity for puns.

I started working on this project with a team where we had to pick a constraint from a list. We brainstormed a couple of ideas given our skill sets and boiled it down, all of which used the same constraint of `locked camera`.

We voted anonymously on our favorite concepts and it was incredibly close between all three, there was 2 points between 3rd and 1st place, but `asymmetric pvp bullet hell` won.

It was at this time that we also nailed down the theme when someone mentioned weather, and there was an offhanded comment of "Its going to rain cats and dogs" and thus the affinity for weather puns was born.

# The Prototype
From the get-go we wanted the gameplay to be assymetric, we split the `users` into two gameplay styels, the "`boss`" and the "`player`" characters. We wanted these to be balanced while having distinct gameplay and advantages compared to the other. 
> (This split would later come back to bite us, and it would be reverted, but it was useful during prototyping)

| Attribute          | Players                             | Bosses                                                 |
| ------------------ | ----------------------------------- | ------------------------------------------------------ |
| Health             | Little                              | A Lot                                                  |
| Movement           | Speedy                              | Limited                                                |
| Movement Option    | Yes                                 | No                                                     |
| Starting Attacks   | 2 Basic                             | 4 Complex                                              |
| Gameplay Varaition | Pickups<br>(attakcs, health, other) | Level Up<br>(more attacks, upgraded attacks, movement) |

The main way that we encouraged the players to interact with each other beyond "Get the other guys health bar to 0" was there was invisible timers everywhere. The boss would slowly level up and get stronger over time. Pickups would spawn over time letting the player power up if the boss didn't engage.

My favorite mechanic was that boss attacks would spawn pickup coins, which when the player collected 10 would spawn a pickup. This meant that player characters were weaving in and out of the bosses attacks naturally to get access to cool powerups.

This prototype culminated at the Falmouth Games Academy Expo where it won Best First Year Game.<br><br>

<!-- https://studio-forecast.itch.io/right-as-rain<br><br> -->

Even before the expo was done, we had already started talking about taking the project forward. Many people who played it asked if it was on steam or if we were going to put it on steam, and at the time, we said no. That was about to change...

# The Refactor
The very first thing we talked about when we talked about publishing Right as Rain was doing a full refactor of the project. We did this for a few reasons.

| Reason                          | Rationale                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| We weren't using object pooling | For a bullet hell  game, this would be by far the single largest performance boost, and its crazy we didn't do it already                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Easier content creation         | For every additional player added to the max we needed an extra copy of alle the character data and prefabs. We started at max of 2, that doubled to 4. If we increased that to 8 players it would need 4 copies of all the character data. That needed fixing, so we could have infinite characters if we wanted.<br><br>When prototyping we were tried adding a couple of extra characters, attacks, pickups, and handicap modifiers, and all of them were incredibly tedious, or too difficult to test/add. (This is where the character splitting hurt us the most) |
| Online multiplayer              | The single biggest piece of feedback we received from playtesters.<br>Given our skillset at the time, it made sense to only do local multiplayer, but most people, really, really, really wanted online and steam remote play didn't cut it especially with more than 2 players (we tried).                                                                                                                                                                                                                                                                             |
We wanted to rebuild the inside of the house, without tearing down any of the external walls.

This refactor planning led to the following decisions:
- Use a central Dependency Injection / Event System to ensure we reduced the crazy dependency chains and entanglement that was making further development difficult.
- Removing the "`player`" and "`boss`" distinction; there would just be "`characters`"
- Distilling all the different attack variants (there were 9) down to 2, projectiles and waves
- Distilling all the different pickup types (6) into 2 (powerups, and coins)
- Easier content creation tools
	- A few times during the prototype we tried adding a powerup, attack, or character that would require a significant rework or unnecessary amount of extra data. We wanted to streamline that.
	- This led to the creation of the tools: `Shared Values`, `Scriptable Object Character Controller` , and a modular player feedback tool among a few smaller ones.
- Treating all character movement and actions the same structure, the dashes and teleports, and spawning pickups, would use the same structure as attacks. 
- A central system to manage upgrading/downgrading values

# The Event System
The first thing that I decided that I should finish was figuring out the central dependency injection / event system given that nearly every other part of the project would rely on it.

It also didn't rely on figuring out online multiplayer (at least at first), so I could research that while making the event system.

See the block on <a href="3ndavis.com/tools/Shared-Values">Shared Values</a> for more details

# Local Online Multiplayer Split-Screen
At the same time I started testing out online multiplayer packages for unity and realized that the samples and documentation for all of them were assuming that it was going to be 1 person per client. I did not want that. If the online was built under the assumption of 1 person per client, then the offline would basically need an **almost** duplicate code base just to handle the offline variant. I wanted local multiplayer to essentially mean `online host with no clients` so I would only have one codebase to maintain. 

Especially as a newcomer to netcode I really wanted some help, but the most I could find was some vague explanations on discord. I eventually found this <a href="https://github.com/GartzenDeHaes/MirrorSplitScreen)">package</a> (which unfortunately seems to have been removed) that did exactly what I wanted. However, the package was made for a different multiplayer package (`Mirror`), so I had to migrate it to the one I was using (`Fishnet`). This actually turned out to be a very intense first step into online multiplayer but got me quite familiar with `Remote Procedure Calls` and `Ownership`. When I finally got it working I was euphoric and the project was able to move forward without the threat of making two codebases.

The package also already handled an abstraction layer between input and a character controller, which is something I was wanting to do moving into the next step

# Content Creation Tools
Right as Rain has the following major sources of content:
- Characters
- Attacks/Actions
- Pickups
- Upgrade values
## Upgrade Values
The last on the list, but the one that every other item on the list relies on.
This is what replaced the pickup value modifications, level ups, and phenomenon systems in the prototype (yes there were 3 different values to modify the same values).

There are three kinds of Upgradable values, bool ,float and vector2, all three have a min, max, default, and a function that will be preformed with an input. To help visualize different possible curves I made <a href="https://www.desmos.com/calculator/qhvwgqb3bf">these graphs in desmos</a>
<center><iframe src="https://www.desmos.com/calculator/qhvwgqb3bf?embed" width="200" height="200" style="border: 1px solid #ccc" frameborder=0></iframe></center>
Each character stores a domain for each upgrade value that can be modified from any source. Whenever something needs to access that upgraded value it uses that domain to get the output.

>The  new `upgrade values` system changed this:
```CSharp
//Movement Controller
if (moveSpeedOption)
	speed *= moveSpeedOption.runtimeValue;
//Damage
if (riskyDamageOption)
	damager.damage = (int)(damager.damage  (1+riskyDamageOption.runtimeValue));
//Setting Pickup Values
switch (statChange.statID)
{
	case PlayerStatID.Speed:
		playerMovementController.speed = 
			playerInGameStats[statChange.statID].CalcActualValue();
		break;
	case PlayerStatID.DodgeSpeed:
		playerMovementController.dodgeSpeed = 
			playerInGameStats[statChange.statID].CalcActualValue();
		break;
	//...
}
//And More Unique implementations
```
>into this:
```CSharp
//Movement Controller
	var speed = moveSpeed.GetValue(modsDomains);
//Damage
	var damage = damage.GetValue(modsDomains)
//Setting Pickup Values
	modsDomains[pickup.valueModifications] = newModificationDomain;
```

The equations can be modified in the inspector( instead of rewriting and recompiling code), and the system will calculate the output based on the inputted domain whenever a value is needed.
<center><img src={valuemodsSrc} alt="" class="mdImage"/></center>

## Characters
This mainly boiled down to using the Shared Value tool and prefab variants to make sure values that needed to be local to each character remained so.

The first steps for easier character creation, were to remove the dependency based on the player index. This meant we only needed 1 copy of player related objects. The hardest part about this was making sure the `Upgrade Values` were `instanced per player` instead of `globaly` which is the way we had it previously. We also made much better use of `Prefab Variants` to make changes percolate down an inheritance tree rather than setting each prefabs values individually. This inheritance also made adding characters to the character select screen much easier than before since the UI is 2 copies, the visual copy and and invisible copy that each player has control over, the two need to be identical except for the invisible copy being "invisible". So by chanign the main visual selector UI or adding a character to it, it would update the player UIs as well.

## Actions
The goal for this tool was to make actions and attacks easier to create, test in editor, and test during play mode. Similar to characters, making sure the Upgrade Values were correctly passed in correctly was a major part of getting this to work. Additionally this is the most heavily polymophic inheritance structure in the entire project
<center><img src={inheritanceSrc} alt="" class="mdImage"/></center>

This structure lets character change their actions from pickups, level ups, debug menus, developer testing and more.
<center><img src={actionsSrc} alt="" class="mdImage"/></center>

## Pickups
Pickups have 4 ways of affecting gameplay:
- Set A Value
- Upgrade A Value
- Action Change
- Power objects

With the other content systems in place the pickups just needed to hook into them.

Pickups that set a value used Shared Values, this will (this was mainly used for health)

Pickups that upgraded a value used the `Upgradable Values` system

When they modified an action, they used the `Actions` system.
The action system and value upgrade system in particular made the most difficult pickup in the prototype a breeze. 

Steal Your Thunder is a pickup that takes a boss attack, and lets the player use it back on the boss.
In the prototype this meant that every attack needed a player copy just for this pickup to account for the major health differences.
>After this refactor there is simply a bool that checks if it was a player that shot a projectile and if it was, it applies a hefty multiplier. This means that there only needs to be 1 copy of every attack.

Power objects were the only thing that needed to be built to complete the list. All this was (for the pickup system) was spawning a pooled object as a child to the character. However, this is where the most unique pickups get their behaviors from. So while it required the least work on the systems end. For content creation this is still the most intensive still requiring code.


# Optimizing Online Multiplayer
At first it made sense for each pickup and projectile to have a network transform. However, there gets to be points the game where there are upwards of 50 projectiles and 30 pickups on screen with **just two players**. The major concern is that moving to 4 and even higher would strain bandwidth beyond what most users could handle. So pickups and projectiles were moved to a roll-forward approach. 

A pickup or projectile would be spawned on the local client, then broadcast to the server. The server would then broadcast that to every other client with the amount of latency that should be compensated for. This results in much less bandwidth consumption, and everything is not a network object making it easier to test.

# Character Setup
The hardest part about the prototype (for me) was not the attacks, pickups, player controller, or audio, it was letting the users set up characters as frictionlessly as possible. 

The result was quite successful, when playing the prototype, no one complained about the UI when setting up a character, or mentioned how it could change, it was intuitive and invisibly guided players along. 
>And it was held together by the largest spaghetti script in the entire project barely working with scotch tape and super glue.

With the refactor, we wanted to keep the same feel and navigation, while making the code significantly more robust. We also had to take online multiplayer into consideration.
<!-- # Steam Integration -->