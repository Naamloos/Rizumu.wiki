## pre-rewrite
Before rewriting, Rizumu would just replace textures in-game by textures in a skin folder. These files were:
* button.png
* buttonselected.png
* mainbackground.png
* songbar.png
* note.png

## post-rewrite
For the rewrite of Rizumu, I will be adding a lot more skinnable textures. These will also be in a skin folder, though skins will now also need a `skinmetadata.json` file. This file stores a bunch of info about the skin and it's creator.

**Skin metadata object**

| Field       | Description                  |
|-------------|------------------------------|
| name        | skin name                    |
| version     | skin version                 |
| creator     | skin creator                 |
| description | skin description             |
| sources     | array of skin source objects |

**Skin source object**

| Field | Description    |
|-------|----------------|
| name  | Source name    |
| url   | link to source |

### Skinnables
These are the textures that are skinnable.

| Filename | Description |
|----------|-------------|
| W I P    | W I P       |