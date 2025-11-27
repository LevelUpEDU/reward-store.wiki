# Adding Interactable Objects To Your Scene


Adding an object to the map with an interaction attached to it can be done without code (outside of coding the interaction itself). This allows basic elements such as a label for the player, a subtle animation, and collision detection to be handled for you.

## Steps
1. Add the sprite filename (without the extension) to the list inside of the manifest for your scene at: `public/assets/sprites/{sceneName}/manifest.json`
<img width="358" height="382" alt="manifest" src="https://github.com/user-attachments/assets/d8f3660a-bd7e-4c37-b761-2fa13acbc380" />

2. Add the sprite image to same folder: `public/assets/sprites/{sceneName}/{spriteName}.png`
3. In Tiled add the object to a layer named "Interactable" with these fields (Or use the Custom Class):
   - **eventType**: Name of interaction (e.g., "chalkboard")
   - **active**: true/false - whether interaction is enabled
   - **displayName**: Name of the object in a text label the player sees
   - **tooltip**: Tells the player how to activate the object
   - **passable**: false if player can't walk through
   - **pulseColor** (Optional): hex color code for "pulsing" animation ie., `"#ffffff"`
   - **target** (Optional): string name of scene to transition to, follows format NameScene ie,. `LobbyScene`
<img width="506" height="205" alt="properties" src="https://github.com/user-attachments/assets/385daa3c-bf7a-46cc-b5fb-c8c7c8750617" />

4. Create a file with the code to run on interaction in `src/interactions/{name}.ts`
5. "Register" the interaction by importing it in `src/interactions/index.ts`

## Custom Classes

Custom Classes allow fields to automatically be attached to objects in the layer. This is done through the `propertytypes.json` file inside of `Tiled Projects/`

<img width="517" height="399" alt="customclasses" src="https://github.com/user-attachments/assets/1960b294-4b7e-4cf6-bc40-32edb103fc8a" />

For more information, check out the [Tiled Documentation](https://doc.mapeditor.org/en/stable/manual/custom-properties/#custom-classes)
