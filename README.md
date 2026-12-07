# assets

Public images, GIFs, icons and other media for use in Markdown across sites (GitHub READMEs, blogs, docs, dev.to, etc.).

## Folders

| Folder    | Use for                        |
|-----------|--------------------------------|
| `images/` | PNG, JPG, WebP, SVG            |
| `gifs/`   | Animated GIFs                  |
| `icons/`  | Logos, favicons, small icons   |
| `videos/` | Short MP4/WebM clips (< 100 MB)|

## How to link a file

Replace `images/example.png` with the path to your file.

**Raw GitHub URL** (always the latest version):

```markdown
![alt text](https://raw.githubusercontent.com/OldMonk0003/assets/main/images/example.png)
```

**jsDelivr CDN** (faster, cached worldwide; may take up to ~12h to pick up changes to an existing file — use a new filename or purge to update):

```markdown
![alt text](https://cdn.jsdelivr.net/gh/OldMonk0003/assets@main/images/example.png)
```

**Resized with HTML** (works on GitHub and most Markdown renderers):

```html
<img src="https://raw.githubusercontent.com/OldMonk0003/assets/main/gifs/demo.gif" width="400" alt="demo">
```

## Adding files

```bash
cp ~/Downloads/screenshot.png images/
git add . && git commit -m "Add screenshot" && git push
```

Tips: use lowercase, hyphenated filenames (`my-demo.gif`), and keep files under 25 MB (GitHub's hard limit is 100 MB per file).
