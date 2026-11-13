**English** | [日本語](README.ja.md)

# AI Tagger

Suggests Danbooru-style tags for your images with AI. Check the suggestions you want and add them as tags in one go.

![The suggestion dialog, with tags checked by category](docs/screenshot.webp)

AI Tagger handles the dialog and how tags are named. The AI itself runs in a tagger extension, so you need one as well, such as WD Tagger v3.

## What it does

- Suggests tags for one image, or for several selected images at once
- Groups suggestions by category (general, character, copyright, artist, meta) with their confidence
- Lets you move the thresholds in the dialog and see the list change at once, or let MCut pick the threshold for each image
- Renames tags before adding them: drop tags, replace names, turn `_` into spaces, and put each category under a parent tag
- Saves the rating the AI judged (for example SFW / NSFW) so you can see it in the right panel and search it with `airating:`

## How to use

1. Install and enable a tagger extension (WD Tagger v3).
2. Right-click an image and choose "Suggest tags with AI...". Select several images first to process them together.
3. In the dialog, adjust the "General" and "Character" thresholds, or turn on "Auto threshold (MCut)". You can also switch the model here.
4. Check the tags you want and press "Add N tags".

When several images are selected, tags found in all of them appear under "Common to all items", and the rest under each image.

## Settings

Change these under Settings → Extension → AI Tagger.

**Tagger and thresholds**

| Setting | What it controls | Default |
|---|---|---|
| Tagger | Which tagger extension to use. When empty, the first one found is used | Empty |
| Threshold: general tags (0–1) | Minimum confidence for general, copyright, artist and meta tags | 0.35 |
| Threshold: character tags (0–1) | Minimum confidence for character tags. Higher by default because wrong names stand out | 0.85 |
| Choose the threshold automatically (MCut) | Cuts at the biggest drop in confidence, so the number of tags changes per image | Off |
| Max number of candidates (0 for no limit) | The most suggestions to show. 0 means no limit | 40 |

**Categories**

| Setting | Default |
|---|---|
| Include general tags | On |
| Include character tags | On |
| Include copyright tags | On |
| Include artist tags | Off |
| Include meta tags (highres etc.) | Off |

**Tag names**

| Setting | What it controls | Default |
|---|---|---|
| Replace underscores with spaces (long_hair → long hair) | `long_hair` → `long hair` | On |
| Tags to exclude (one per line; * works as a wildcard) | Tags never to suggest, one per line. `*` is a wildcard, as in `*_background` | Empty |
| Replacement table (one per line: original tag=replacement; an empty replacement excludes the tag) | One `original=new` per line, as in `hatsune_miku=初音ミク`. An empty right side drops the tag | Empty |
| Parent tag for general / character / copyright / artist / meta tags | Puts each category under a parent tag, as in `キャラ/hatsune miku`. Empty adds the tag at the top level | General: empty, character: `キャラ`, copyright: `作品`, artist: `絵師`, meta: empty |

**Rating**

| Setting | What it controls | Default |
|---|---|---|
| Save the rating as metadata and show it in the right panel | Shows the rating in the right panel and makes it searchable with `airating:` | On |
| Add the rating as a tag | Also adds the rating as a tag, as in `レーティング/NSFW` | Off |
| Parent tag for rating tags (empty for top level) | The parent tag for the rating tag | `レーティング` |
| Rating display names (one per line: tagger value=display name) | What to call each rating the tagger returns, one `value=name` per line. The name is used in the right panel, in `airating:`, and as the tag name | `general`, `sensitive`, `questionable` = `SFW`; `explicit` = `NSFW` |

**Behavior**

| Setting | What it controls | Default |
|---|---|---|
| Hide tags that are already added from the candidates | When off, tags the image already has are shown faded and are not added again | Off |
| Add without confirmation (don't show the suggestion dialog) | Skips the dialog and adds every suggestion above the thresholds right away | Off |
| Register captions returned by the tagger for full-text search | If the tagger returns a caption, adds it to full-text search | On |
| Max items per batch | The most images processed from one right-click | 20 |
| Timeout per image (ms) | How long to wait for each image | 120000 |

## Good to know

- Only images get the "Suggest tags with AI..." item.
- You can't operate WhiteCanvas while the AI is working, so don't make the batch limit too large.
- A `/` in a tag name, as in `fate/stay_night`, is changed to the full-width `／`, because `/` separates parent and child tags.
- If both "Save rating" and "Add rating as a tag" are off, the rating is discarded.
- If no tagger is installed, or it is not ready (for example the model is not downloaded yet), a notification tells you.

## Source

Start with `manifest.json` and `plugins/main.js`.
