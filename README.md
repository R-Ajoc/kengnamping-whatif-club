# The Kengnamping What-If Club

A read-only fan site. Cards are built from `data/cards.json`, so you add content by editing that file and uploading pictures. No coding needed for everyday updates.

## Folder layout

```
kengnamping-site/
├── index.html          the public site (don't need to edit)
├── data/
│   └── cards.json      all the cards, the text, and the picture file names
└── images/
    ├── logo.jpg
    ├── keng.jpg         fitted photo of Keng
    ├── namping.jpg      fitted photo of Namping
    └── ...              movie posters, house crests, date places
```

## Put it on GitHub Pages

1. Create a new repository on GitHub, for example `kengnamping-what-if`.
2. Upload everything in this folder (drag and drop the files and folders into the repository page, then commit).
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. After a minute, GitHub shows your site link, usually `https://yourname.github.io/kengnamping-what-if/`.

Note: the page loads `data/cards.json`, so it won't work if you open `index.html` directly from your computer. Use the GitHub link, or run a local preview with `python -m http.server` in this folder and open `http://localhost:8000`.

## Add a picture

1. Resize the photo to a reasonable size, about 800 pixels on the long side.
2. Upload it to the `images/` folder on GitHub (Add file → Upload files).
3. Use the same file name in `cards.json`, for example `"photo": "images/keng.jpg"`.

If a picture is missing, the card shows the placeholder text instead, so nothing breaks.

## Add a new what-if card

Copy an existing card block in `data/cards.json` and change:

- `id`: a unique short name with no spaces, like `"beachtrip"`
- `question`: the what-if question shown on the front
- For each person in `answers`: `person`, `theme` (`"keng"` or `"namping"`), `title`, `answer`, `objectLabel`, `photo`, `object`, `paragraphs`, and `runnerUp` (optional)

The new card appears on the site after you commit the change.

## Tips

- Keep quotes straight (`"`) and put a comma between blocks, except after the last one. GitHub shows a red mark if the file has a typo.
- `paragraphs` takes one or more lines, each in its own quotes.
- Leave `object` empty (`""`) if there is no picture yet.
