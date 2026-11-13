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

Change these under Settings → Extension → AI Tagger. The labels are shown in Japanese.

**Tagger and thresholds**

| Setting | What it controls | Default |
|---|---|---|
| Tagger (使用するタガー) | Which tagger extension to use. When empty, the first one found is used | Empty |
| General threshold (しきい値: 一般タグ（0〜1）) | Minimum confidence for general, copyright, artist and meta tags | 0.35 |
| Character threshold (しきい値: キャラクタータグ（0〜1）) | Minimum confidence for character tags. Higher by default because wrong names stand out | 0.85 |
| MCut (しきい値を自動で決める（MCut）) | Cuts at the biggest drop in confidence, so the number of tags changes per image | Off |
| Max suggestions (候補の上限本数（0 で無制限）) | The most suggestions to show. 0 means no limit | 40 |

**Categories**

| Setting | Default |
|---|---|
| Include general tags (一般タグを含める) | On |
| Include character tags (キャラクタータグを含める) | On |
| Include copyright tags (作品（copyright）タグを含める) | On |
| Include artist tags (絵師（artist）タグを含める) | Off |
| Include meta tags such as highres (メタ（highres 等）タグを含める) | Off |

**Tag names**

| Setting | What it controls | Default |
|---|---|---|
| Underscores to spaces (アンダースコアを空白にする) | `long_hair` → `long hair` | On |
| Exclude list (除外するタグ) | Tags never to suggest, one per line. `*` is a wildcard, as in `*_background` | Empty |
| Replace list (置換表) | One `original=new` per line, as in `hatsune_miku=初音ミク`. An empty right side drops the tag | Empty |
| Parent tags (一般タグ / キャラクタータグ / 作品タグ / 絵師タグ / メタタグの親タグ) | Puts each category under a parent tag, as in `キャラ/hatsune miku`. Empty adds the tag at the top level | General: empty, character: `キャラ`, copyright: `作品`, artist: `絵師`, meta: empty |

**Rating**

| Setting | What it controls | Default |
|---|---|---|
| Save rating (レーティングをメタデータに保存して右パネルに出す) | Shows the rating in the right panel and makes it searchable with `airating:` | On |
| Add rating as a tag (レーティングをタグとして付ける) | Also adds the rating as a tag, as in `レーティング/NSFW` | Off |
| Rating tag parent (レーティングタグの親タグ（空欄で直下）) | The parent tag for the rating tag | `レーティング` |
| Rating names (レーティングの表示名) | What to call each rating the tagger returns, one `value=name` per line. The name is used in the right panel, in `airating:`, and as the tag name | `general`, `sensitive`, `questionable` = `SFW`; `explicit` = `NSFW` |

**Behavior**

| Setting | What it controls | Default |
|---|---|---|
| Hide existing tags (既に付いているタグは候補に表示しない) | When off, tags the image already has are shown faded and are not added again | Off |
| Add without asking (確認なしで付与する（候補ダイアログを出さない）) | Skips the dialog and adds every suggestion above the thresholds right away | Off |
| Search captions (タガーが説明文（caption）を返したら全文検索の対象に登録する) | If the tagger returns a caption, adds it to full-text search | On |
| Batch limit (一括処理の上限件数) | The most images processed from one right-click | 20 |
| Timeout per image in ms (1 枚あたりのタイムアウト（ミリ秒）) | How long to wait for each image | 120000 |

## Good to know

- Only images get the "Suggest tags with AI..." item.
- You can't operate WhiteCanvas while the AI is working, so don't make the batch limit too large.
- A `/` in a tag name, as in `fate/stay_night`, is changed to the full-width `／`, because `/` separates parent and child tags.
- If both "Save rating" and "Add rating as a tag" are off, the rating is discarded.
- If no tagger is installed, or it is not ready (for example the model is not downloaded yet), a notification tells you.

## Source

Start with `manifest.json` and `plugins/main.js`.
