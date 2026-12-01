# Below the Silence — Asset Production Pipeline

**Version:** 1.0  
**Approach:** Free-first AI-assisted asset production

## 1. Objective

Create consistent, usable 2D game assets for Below the Silence using Google Flow and free image-editing, animation and audio tools.

## 2. Tools

| Tool | Purpose |
|---|---|
| Google Flow | Visual concepts, references and selected videos |
| Krita | 2D image editing and asset preparation |
| GIMP | Image manipulation and transparency |
| LibreSprite | Optional frame-by-frame animation |
| Audacity | Sound editing |
| Unity 6 | Sprite importing, animation and game development |

Use free features and free software wherever possible. Paid subscriptions are not required for the planned workflow.

## 3. Standard Asset Workflow

1. Define the asset's purpose and visual requirements.
2. Write a detailed generation prompt.
3. Generate visual concepts using available AI tools.
4. Select the best result.
5. Edit and clean the image.
6. Prepare transparent backgrounds where necessary.
7. Create animation frames if required.
8. Export in an appropriate format.
9. Import and configure the asset in Unity.
10. Test the asset inside the game.

## 4. Asset Formats

| Asset Type | Preferred Format |
|---|---|
| Character sprites | PNG with transparency |
| Environment backgrounds | PNG |
| Sprite sheets | PNG |
| UI elements | PNG |
| Sound effects | WAV |
| Music and ambience | WAV or OGG |
| Visual references | PNG or JPG |

## 5. Asset Naming Convention

Use descriptive lowercase names with underscores.

Examples:

- `rowan_idle.png`
- `rowan_walk_spritesheet.png`
- `mira_character_reference.png`
- `cave_background_01.png`
- `flashlight_beam.png`
- `hollow_bat_idle.png`
- `cave_ambience_01.wav`

## 6. Character Consistency

- Use one approved character reference as the design source.
- Maintain consistent proportions, outlines and facial features.
- Keep each character's established clothing colours.
- Reuse reference images when generating variations.
- Review every character asset against the approved visual specification.

## 7. Asset Register

Maintain a record for every imported asset.

Record:
- Asset name
- Asset category
- Creation tool or original source
- Source or generation reference
- Usage licence or terms
- File format
- Unity destination
- Completion status

## 8. Quality Checks

Before importing an asset into Unity:

- Check image dimensions.
- Check transparency.
- Check image quality and unwanted artefacts.
- Check consistency with the visual specification.
- Check that the asset is readable at the intended game resolution.
- Confirm that the asset's source and usage rights are documented.

## 9. Production Principles

1. Prefer free tools and free resources.
2. Avoid unnecessary paid subscriptions.
3. Prioritise consistency over quantity.
4. Create only the assets needed for the current development milestone.
5. Use placeholder assets when they are sufficient for testing.
6. Do not use unlicensed external assets.

## 10. Initial Asset Production Order

1. Rowan character reference sheet.
2. Main character sprites.
3. Basic cave environment.
4. Flashlight and lighting assets.
5. Basic interactive objects.
6. First enemy.
7. Dialogue and thought-bubble UI.
8. Notebook UI.
