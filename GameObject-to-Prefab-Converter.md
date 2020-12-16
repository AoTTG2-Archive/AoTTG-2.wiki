# GameObject to Prefab Converter (GOP)

![Gif showcasing the functionality](https://i.gyazo.com/527fcc6fa3c46aeaf5621c8155dec570.gif)

With this tool, you can convert GameObjects of your Unity Scene, into Prefabs while persisting the following information:
* position
* rotation
* scale
* index
* parent

# Instructions

1. Open the tool (Tools > GameObject to Prefab)
2. On the newly opened window, select the prefab under "Prefab"
3. If the GameObject and Prefab do not have a matching scale, you can modify it by changing the "Scale Multiplier" settings. Defaults are 1, 1, 1 (Multiplied by 1 = no change)
4. Go to your Unity Scene Hierarchy, and select one or multiple GameObjects you want to replace
5. Select "Convert". All your selected GameObjects are now converted into Prefabs