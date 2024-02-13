The easiest way to get started with the plugin is to use [the sample project](https://github.com/peachey2k2/godotstg-sample-project). It is a minimal project with most of the logic coded in with very little code, so we don't waste much time at that. Keep in mind that you'll need the mono/.net build of the engine, since the plugin is written in C#.

When you open the project, you might get some syntax errors. Using the Build Project button in top right should fix that.
 
In the scene tree, you can see all the components of the game. The most important one for us here is `BattleController`. It contains most of the logic for our patterns. Click on it to view it in the Inspector tab.

![image](https://github.com/peachey2k2/GodotSTG/assets/100072467/1ebeff4e-8c35-4b52-b946-4e78106773b8)

`Player` is required for graze calculations and `Enemy` is required for enemy movement logic. We also need to give it the arena rectangle so it knows which bullets are outside of the screen so it can remove them. Finally, `Stats` contains what will happen during the battle. If you open it up, it might seem like a mess at first but trust me, it's far simpler than it looks. Here is a diagram for the basic structore of a `Stats` object.

> I won't get into too much detail about most variables here, you can check the [[Reference]] page for that.

![image](https://github.com/peachey2k2/GodotSTG/assets/100072467/fc81d80d-a72c-4c27-a96a-1fe115c38dd3)

As you can see, it's nothing more than some recursive arrays. Each `STGBar` represents a phase of the boss, each `STGSpell` is a spellcard or non-spell, each `STGSequence` is a segment of that and each `STGSpawner` is a slot for a [[spawner script]] that well... spawns the bullets. Holding the battle data like this gives us a tidy structure for our battles, and we can reuse parts of it with ease. The only problem with this is that it might not fit into the inspector, so you will need to expand it a bit more.

This is a very basic battle with only one spell. Apart from all the logic, each `STGSpell` contains a `custom_data` variable. By expanding `STGCustomData`, you can get any sort of data that you can then check for in your game code (for custom dialogue and such). By default, this holds the spell name and boss health.

Going down further, we have a sequence, and inside that is our spawner. You might have noticed we're using `CircularSpawner` and not `STGSpawner`. This is because `STGSpawner` is just a template. You can extend that to spawn bullets in more interesting ways but even `CircularSpawner` offers a lot of variety for us.

![image](https://github.com/peachey2k2/GodotSTG/assets/100072467/599f5f83-a86f-4620-aea4-841b803b1711)

Looking here, we're spawning 8 bullets every 0.1 seconds and rotating the spawn points by 11.5 degrees, which gets us a nice pattern.

![image](https://github.com/peachey2k2/GodotSTG/assets/100072467/eebe6301-c3fe-4b5e-af78-4877315fec0c)

Still, there is one more important thing that we missed, and that'd be the bullets themselves. By default, bullets are defined in `res://addons/GodotSTG/bullets/` (you can change this path from settings). Here, you can create an `STGBulletData` object to define new bullets. The numbers at the start of the file names are technically not required but strongly recommended. Bullets are loaded in alphabetical order and use an ID system based on the ordering, so not doing so would make everything a mess. The plugin uses a shader to change the outer and inner colors of bullets seperately and for that reason, the default bullets are in black and white. You can set `colorable` to false if you don't want that. After defining a bullet, you can put its ID (the number in its name) to the `bullet_id` field to use it. The 3 fields below that basically do the same thing as the ones in the bullet preview.

After setting all that, all you need to do is running the `start()` function in the `BattleContainer`.