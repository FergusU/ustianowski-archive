# Ustianowski Family Archive

An online archive of the Ustianowski family and the families they married into, traced back to the 1700s across Poland, Russia, France and Britain.

Each person has their own page, laid out like an encyclopedia article. There's an infobox with their key details, a written summary, a timeline of their life, and a small family tree that links to their parents, siblings, spouse and children. The home page has a family tree of everyone in the archive, which you can zoom and drag, and a full list of names.

## Visiting the site

The archive is published with GitHub Pages and can be read in any web browser, on a computer or a phone.

- **Search:** use the bar at the top to find anyone by name, place or occupation.
- **Family tree:** drag to move around, and pinch or use the + and − buttons to zoom. Click anyone to open their page.
- **Colours:** boxes outlined in blue are men and pink are women. Coloured boxes are Peter and Katherine Ustianowski's direct ancestors, shaded by family line. Dashed boxes are relatives who are named in the records but don't have a page yet.

## What's in this repository

| File | What it is |
|---|---|
| `index.html` | The website itself: layout, search, family trees and person pages |
| `people.json` | Everyone in the archive: names, dates, relationships, summaries and timelines |
| `elk.bundled.js` | The layout engine that arranges the family tree on the home page |
| `img/` | Photographs, where we have them |

The site has no server or database. GitHub Pages simply serves these files, and everything runs in the visitor's browser.

## Updating the archive

The family history is written and kept offline, one file per person, and turned into `people.json` before being uploaded. To update the website:

1. Open `people.json` in this repository.
2. Click **Add file → Upload files** and drag in the new version.
3. Click **Commit changes**. The site updates within a minute or two.

To add a photo, upload it to the `img` folder and make sure the person's entry in `people.json` points to it, for example `img/igor-klein.jpg`.

## Privacy

Out of respect for living relatives, the details of anyone who may still be living are not published here. Their names may appear in the family tree, but their pages show no further information.

If you are a member of the family and would like something corrected, added or removed, please get in touch.

## Sources

The archive draws on family papers and memoirs, civil and church records, national and regional archives in Britain, France, Poland and Russia, and published sources. Where a fact comes from family memory rather than a document, the person's page says so.

## Credits

The family tree layout uses [ELK](https://eclipse.dev/elk/) (Eclipse Layout Kernel) via [elkjs](https://github.com/kieler/elkjs), which is licensed under the Eclipse Public License 2.0.
