Build006 V0.01, Release notes & Design remarks
==============================================
Added random level generation. Interesting exercise which will require some refinement in the future but is a serviceable first step . The process is outlined in the wiki page [building a dungeon](https://github.com/pointlesspun/TopDownShooter/wiki/Building-a-dungeon). 

Next up, adding the monsters back in so it is a game again. Without monsters it's a very boring walking simulator. 

Build005 V0.01, Release notes & Design remarks
==============================================
Added a simple game loop in accordance to the planning. 

1. Title screen
2. Small intro screen which creates the object which persists through the levels (gamestate and the player)
3. play a level
4. go to the next level, increase difficulty -or- die and go back to the title screen
5. goto 3 

This release introduces a couple of concepts:

* Items which drop (according to a drop table) and can be picked up by the player. 
* Game flow (title->intro->game).
* Monsters scale per level.
* Interactive items (stairs to the next level).   

The drop table is a first pass initiative. Whenever a monster dies, it checks for a drop roll. If it succeeds an health item or weapon is spawned and the drop chances are reset. If not the drop chances are increase. This guarantees the player eventually will get items. I'm not sure if this is the right approach though. 

Next release there will be some actual dungeons which grow by level depth.


Build004 V0.01, Release notes & Design remarks
==============================================
This build added some basic graphics and animations. None of them have the level of polish required for a commercial game, but for the current stage and target commercial model it should be fine. 

Animations are tricky to deal with in Unity. I'm not entirely this is due to the way Unity has implemented the animation system, but moreso because of the interaction between compiled code and the declarative nature of Animator system.
The animator offers quite some flexibility but for this type of game, the complexity and  maintainability was easier and better handled in code. 

The solution current implemented requires a basic animator for which the logic is decided in a class (AnimationStateDecisionTree). The outcome is a decision which reflects the available animation states: walk (left / right) backwards / forwards and idle (left / right). Since the monsters and the player share the same animation logic, the animator is shared as well. However, the actual animations graphics are overriden in the AnimationOverrideBehaviour class. 

Next release should include a simple very basic gameloop: 

1. play a level
2. go to the next level, increase difficulty
3. goto 1 

For the git cheat sheet.
### clear local credentials
`git config --local credential.helper ""`
`git push origin master`

## Build003 V0.01, Release notes & Design remarks
==============================================

More bugfixing / redesign but also introduced a camera which follows the player. The new scene setup made several classes redudant which reduced the code base. Fixing some of the issues was trivial. 

Adding the camera brought up an interesting issue: without context of static objects, and a camera which folows the player with a dead zon, movement is a bit confusing. When the player is near the skulls, the movement of the player is still understandable. When 
 
For the next version a background will be added to give the player's movement context. To see how this works out, some graphics will be added
to the monsters, bullets and players so the game can be tested with actual people. 

## Build002
Build002 V0.01, Release notes & Design remarks
==============================================

This build focussed on fixing some of the issues found in Build001 and raised a couple of new issues as well. No new features in this build,
just fixing issues and trying some refactoring.

Very High Level, General design:
--------------------------------

Two game states, the title screen and the in-game state. Both states are aware of each other and will switch depending on the conditions. 

The level which is spawned by the "in game state" upon activation and features one player and two monster spawners. Each agent (player / monster) has a separate weapon which can be fired by sending messages. If the player dies, the in-game state will switch back to the title screen.

Remarks / Points of cristism.
-----------------------------

* Not sure what messages have over just getting a reference to a component and calling the desired method. The message approach seems
to introduce hidden coupling that in more complex situations may not be immediately clear.

* In game states & dynamically spawning the level are cute but ultimately a bad idea because it makes quick game play iteration harder.  Also
when creating a pre-fab level with pre-fab components, the pre-fab level's pre-fab components will not be updated when these change.

* Weapons work ok, hope that this approach allows for an easy inventory system for both monsters and the player.

Build003 tasks
--------------

* Fix xxx issues found
* Remove game states in favor of scenes
* Add follow-camera 
