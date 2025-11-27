# Adding Interactable Objects To Your Scene

    1. Add the sprite filename (without the extension) to the manifest for your scene at: `public/assets/sprites/{sceneName}/manifest.json`
    2. Add sprite image to same folder: `public/assets/sprites/{sceneName}/{spriteName}.png`
    3. In Tiled add the object to a layer named "Interactable" with these fields (Or use the Custom Class):
        **eventType**: Name of interaction (e.g., "chalkboard")
        **active**: true/false - whether interaction is enabled
        **displayName**: Text label player sees
        **tooltip**: Interaction prompt
        **passable**: false if player can't walk through
        **pulseColor** (Optional): hex color code for "pulsing" animation ie., `"#ffffff"`
        **target** (Optional): string name of scene to transition to, follows format NameScene ie,. `LobbyScene`
    4. Create a file with the code to run on interaction in `src/interactions/{name}.ts`
    5. "Register" the interaction by importing it in `src/interactions/index.ts`

## Custom Classes

Custom Classes allow fields to automatically be attached to objects in the layer. This is done through the `propertytypes.json` file inside of `Tiled Projects/`