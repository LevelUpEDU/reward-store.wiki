# Adding Collisions in Tiled

In order to designate places in your maps that users can't walk over, you can add a specific layer to your Tiled map and LevelUpEDU will handle the rest.
1. Right click in the Layers window, select `New` and `Object Layer`
2. Double click the new layer to change its name to `Collisions` (case-sensitive)
<img width="415" height="511" alt="collisions" src="https://github.com/user-attachments/assets/1402c6d8-8a65-4eae-b70e-9d7787340ce8" />

3. With the Collisions layer selected, choose the Rectangle tool from the toolbar (or press `r`)
<img width="688" height="59" alt="rectangle" src="https://github.com/user-attachments/assets/ed24a5c7-11db-4f16-90cf-bfae272cf6d8" />

4. Draw the shape over the area you want a collision. Give it the name "collisions" right away, as objects are indecipherable from each other.
<img width="1078" height="218" alt="collisions2" src="https://github.com/user-attachments/assets/6cd6641e-498f-4cc0-9019-f519572ae3f7" />

**Note**: To select and move around objects, use the Select Objects tool (or press 's')
<img width="631" height="46" alt="selectobjects" src="https://github.com/user-attachments/assets/14b2f656-1e26-4ab8-b0b5-5e2afeea6065" />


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

# Exporting Your Map

Once you're ready to bring your completed map into the game, you can export it from Tiled as follows:

1. Choose `File` -> `Export As`
2. Navigate to `src/data/maps/`
3. Save your file as `{sceneName}.json`

**Note**: Even if JSON doesn't show up as an export option, manually typing the file extension should work.

