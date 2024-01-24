GodotSTG is a tool that's intended to be used for making [shoot 'em up](https://en.wikipedia.org/wiki/Shoot_'em_up) games. It uses some niche parts of Godot (like multimeshes and PhysicsServer2D) to improve the performance. It's different from plugins like [PerfBullets](https://github.com/Moonzel/Godot-PerfBullets) and [BulletUpHell](https://github.com/Dark-Peace/BulletUpHell) since it's designed around shoot 'em ups, and therefore not for general use.

Most of the logic for GodotSTG revolves around 2 nodes:
1. STGGlobal: This node is an autoload that contains most of the functions and signals you'll be using. Since it's an autoload, it's accessible from anywhere with no hassle.
2. BattleController: This node is put into the battle screen and controls the actual battle logic. It's also where you define your battles.

Apart from these, bullets are loaded at startup from a specified directory and spells are created using custom objects. Since the plugin itself is written in C# and currently you can't have a GDScript class inherit from a C# class, you'll have to code your spells in C#. Other than that, you are free to have the rest of your game code on GDScript.

page not finished