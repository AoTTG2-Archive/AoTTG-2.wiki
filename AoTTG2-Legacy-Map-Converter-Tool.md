_This page is only intended for mappers or developers that wish to port an existing RC map over to AoTTG2_

## Requirements
* You must have completed the Wiki pages under the "Basics" menu (Cloned AoTTG2 from Github and have it running in Unity)

## Limitations
* Cannons are not supported as long as issue #75 is in progress
* RC Regions have been made obsolete. A new custom logic system will be available in a future update.

## How to export a RC Custom Map to AoTTG2
1. Open Unity
2. Assure that you are using the latest version of AoTTG2 from the development branch
3. At the top menu bar, select: "Tools > Custom Map to Unity Scene"
4. At the newly opened window, you will need to assign two properties
 * "RC Legacy Prefabs": select the "RC Legacy Prefabs.asset" file. (It should be the only file in the dropdown).
 * "Custom Map": select "custom_map.txt"
5. Replace the contents of "custom_map.txt" with the Custom Map that you want to export
6. Click on "Convert". Now the contents of the .txt file will be read, and converted into an Unity Scene. This process may take several minutes.

You will now have a new unity scene which should be identical to the RC Custom Map. You can now make use of the full power that the Unity Editor has to offer. Custom scripts, effects and models are all possible!