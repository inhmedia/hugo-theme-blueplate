# Blueplate for Hugo

A free Hugo theme for restaurants, cafés and diners. The home page has the restaurant's name,
whether it's open, the day's special on a blue divided plate, the menu, the hours and the
address. Headings are set in Besley, everything else in Libre Franklin.

This is the Hugo version of the [Astro theme of the same name](https://pixelraider.com/themes/blueplate/).
It has the same pages, stylesheets and script, and builds with Hugo alone: no Node, no npm.

The demo is **Nettie's Lunchroom**, a fictional diner in a fictional town.

Made by [PixelRaider](https://pixelraider.com/themes/blueplate/).

![The home page of Nettie's Lunchroom, with Monday's pot roast on the plate](images/screenshot.png)

## Features

- A line that says "Open now until 3 pm" or "Closed today. Opens Monday at 6:30 am", by the
  restaurant's clock wherever the visitor is
- A special for each day of the week, and for single dates such as December 24, with buttons to
  see the other days
- As many menus as you need: sections, descriptions, dietary marks, sold-out dishes, and prices
  that are a number, a word or several sizes
- One page with every menu, which prints as a paper menu without the header and footer
- Hours with more than one opening a day, openings past midnight, and days closed
- On phones, a bar at the bottom of the screen with Call, Menu and Directions
- Buttons for online orders and reservations, if you have links for them
- Standalone pages from Markdown: the demo has an about page, an allergen list, jobs and gift
  cards
- Photos resized to WebP, turned the right way up, and published without the place they were
  taken
- Structured data for search engines: Restaurant with hours, closures and address, and Menu
  with sections, dishes, prices and diets
- Title, description, canonical address and Open Graph tags on every page, a sitemap,
  `robots.txt`, `llms.txt` and a 404 page
- Works without JavaScript: the specials are then a list for the week. The one script is under
  5 KB and runs only on the home page
- Fonts served from your own site. Files for Central European, Turkish and Vietnamese letters
  load only on pages that use them. Besley has no Vietnamese letters, so in headings and on the
  plate those come from the visitor's own fonts

## Requirements

Hugo 0.147.6 or newer, extended edition. The extended edition is needed for WebP pictures before
Hugo 0.153. The theme is tested on Hugo 0.147.6 and 0.152.2.

## Install

The theme's repository is <https://github.com/inhmedia/hugo-theme-blueplate>.

**As a theme folder:** make a site, then get the theme and the demo's files:

```sh
hugo new site my-restaurant
cd my-restaurant
git clone --depth 1 https://github.com/inhmedia/hugo-theme-blueplate themes/blueplate
cp -R themes/blueplate/exampleSite/. .
hugo server
```

The site is then at `http://localhost:1313`. The `cp` line replaces `hugo.toml` and
`archetypes/default.md`, and adds the demo's menus and pages, for you to change. If your site is in
Git itself, use `git submodule add` in place of `git clone --depth 1`, so your host gets the theme
too.

**As a Hugo module**, which needs Go: run `hugo mod init example.org/my-restaurant` in your
site's folder and copy the contents of `exampleSite/` from the repository. In `hugo.toml`, delete
the `theme` line and add this at the end:

```toml
[[module.imports]]
  path = "github.com/inhmedia/hugo-theme-blueplate"
```

**Only the demo:** clone the theme into a folder called `blueplate`, the name the demo looks for.

```sh
git clone --depth 1 https://github.com/inhmedia/hugo-theme-blueplate blueplate
cd blueplate
hugo server --source exampleSite --themesDir ../..
```

Before you publish:

1. Fill in `hugo.toml`.
2. Replace the menus in `assets/menus/` and the specials in `assets/plates.yaml`.
3. Rewrite the pages in `content/`. **The allergen list is sample text. Replace it with your own
   or delete it.**
4. Run `hugo` and read the warnings. Each one names the file and what to change.

## Settings

Everything about the restaurant is in your site's `hugo.toml`. Start from
`exampleSite/hugo.toml`, which explains each setting. Hugo doesn't take these from a theme, so
they have to be in your own file:

| Setting | Why it's needed |
| --- | --- |
| `enableRobotsTXT = true` | Writes `robots.txt` with the address of your sitemap |
| `disableKinds = ["taxonomy", "term"]` | The theme has no pages for tags and categories |
| `[outputs]` | Writes `llms.txt`, and no feeds |
| `[build] noJSConfigInAssets = true` | Keeps Hugo from writing a settings file for code editors into `assets/` |
| `[[cascade]]` | Keeps your original photos off the site. See [Photos](#photos) |

These are at the top of the file:

| Setting | What it's for |
| --- | --- |
| `baseURL` | The site's address, such as `https://example.com/` |
| `title` | The restaurant's name |
| `copyright` | The first words of the footer |

The rest go under `[params]`. Settings marked "optional" can be deleted. Their part of the page
goes too, unless the table says what's used instead.

| Setting | What it's for |
| --- | --- |
| `tagline` | Optional. Words after the name in the home page's title tag |
| `description` | Meta description of the home page, and of pages without one |
| `locale` | Language and date order, such as `en-US` or `en-GB`. See [Languages](#languages) |
| `author` | Optional. The author in the page heads, if it isn't the restaurant |
| `place` | Optional. The line at the top of every page. The street and town if left out |
| `intro` | Optional. A line or two under the opening hours at the top of the home page |
| `address` | Street, town and country, plus region and postal code if you use them |
| `addressLine` | Optional. The address as you'd say it, in "Find us". The street and town if left out |
| `directions` | Optional. Parking, buses and what to look for |
| `mapUrl` | Optional. A link to the place in a map app. Without it, Directions on phones goes to the address |
| `phone` | Optional. The whole number with country code. Every phone link uses it. Without it, there are none |
| `phoneShown` | Optional. The number the way you print it. The whole number if left out |
| `timeZone` | Such as `America/New_York` ([full list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)) |
| `hours` | The week on one line. See [Hours](#hours) |
| `hoursSummary` | Optional. The line under the name before the script runs, true on any day. Made from the hours if left out |
| `clock` | `12` for "3 pm", `24` for "15:00" |
| `closures` | Optional. Days closed that the weekly hours don't cover. See [Hours](#hours) |
| `currency` | The three-letter code for search engines, and the symbol on the plate. `decimals` is optional: how many digits prices have after the point, `2` if left out. Use `0` for yen. The build stops at a price with more digits |
| `marks` | Optional. Dietary marks. See [Dietary marks](#dietary-marks) |
| `menuNote` | Optional. Printed after the marks at the top of the menu |
| `specials` | What you call the daily specials, and the words above the day buttons |
| `dish` | Optional. One dish for the plate, if you have no specials |
| `cuisine`, `priceRange` | Optional. For search engines |
| `groups` | Optional. A heading and a sentence or two about large groups |
| `order`, `reserve` | Optional. Links for the "Order online" and "Book a table" buttons |
| `giftCards` | Optional. A link in the footer |
| `nav` | Optional. More links in the header. On phones they're in the footer |
| `footer` | Optional. Links in the footer |
| `social` | Optional. Your profiles elsewhere. Shown in the footer and given to search engines |
| `defaultImage` | The picture for shared links, and its description. A photo in `assets/` is published as a copy, cropped to 1200 by 630. A picture in `static/` is used as it is |
| `credit` | The "Theme: Blueplate by PixelRaider" link in the footer |

Hugo's own menus work too: `[[menus.main]]` entries follow `nav` in the header, and
`[[menus.footer]]` entries follow `footer`. They have one level: an entry with a `parent` is left
out, with a warning.

A mistake that would publish wrong hours, closures, marks or prices stops the build, and the
message says where it is. Any other mistake is a warning, and that part of the page is left out.

### Hours

```toml
timeZone = "America/New_York"
hours = "Mon-Thu 6:30-15:00; Fri 11:00-14:00, 17:00-26:00; Sat 7:00-14:00"
```

- A semicolon separates days. A comma separates two openings on one day.
- Times use the 24-hour clock, whatever `clock` says. Write 5 pm as `17:00`. The build stops at
  `9-5`, which could be morning or evening.
- A day you leave out is closed. `Daily 8:00-16:00` is every day.
- For a night that ends after midnight, keep counting past 24. Friday in the example ends at 2 am,
  which is `26:00`. `17:00-2:00` means the same.

Holidays and vacations go in `closures`. `to` is the last closed day, and `note` is the reason:

```toml
[[params.closures]]
  from = "2026-12-25"
  to = "2026-12-26"
  note = "Christmas holiday"
[[params.closures]]
  from = "2027-07-04"
```

They're listed under the hours with their dates. Once a closure is over, the home page's script
takes it off the list. The other pages list it until you delete it from `hugo.toml`.

### Dietary marks

```toml
[[params.marks]]
  code = "V"
  label = "vegetarian"
  diet = "VegetarianDiet"
[[params.marks]]
  code = "N"
  label = "contains nuts"
```

`code` is printed beside the dish and `label` explains it at the top of the menu. `diet` is
optional: a [schema.org diet](https://schema.org/RestrictedDiet) for search engines. Dishes can
only use marks from this list. A menu's key only has the marks that menu uses.

### Languages

`locale` sets the order of dates in English: "December 26, 2026" with `en-US`, "26 December 2026"
with `en-GB`. For another language, set Hugo's language too, at the top of `hugo.toml`:

```toml
defaultContentLanguage = "es"
```

Dates and the days in the opening line are then in that language. The theme's own words, such as
"Open now until", and the days in the hours are in English. To change them, copy the files they're
in from `layouts/` and `assets/js/` to your site and edit the copies.

## Menus

One file per menu in `assets/menus/`. The file name is its link on the menu page:
`friday-supper.yaml` is at `/menu/#friday-supper`. A menu's file can't be called `main.yaml`.

```yaml
name: Friday supper
note: Fridays from 3 pm to 8 pm       # optional
order: 2                              # optional; the lowest is on the home page
sections:
  - name: Soup and salad
    note: With saltines               # optional
    items:
      - name: Navy bean soup
        price: Cup 4.00, Bowl 6.50
        marks: [GF]                   # optional
        description: Ham hock, onion and bay.   # optional
      - name: Fried lake perch
        price: Market price
      - name: Wedge salad
        price: 8.00
        soldOut: true                 # optional; strikes it through
```

`price` is a number, a word, or sizes with a price each, separated by commas. Numbers print
without the currency symbol, whether you write it or not. Write a decimal point, not a comma:
`6.50`. Put quotes around text that has a colon followed by a space.

The page at `/menu/` comes with the theme. To change its title, heading or description, make a
`content/menu.md` with `title`, `heading` and `description` at the top and nothing under them.
If the file has `draft = true`, take that line out: a draft takes the menu page off the site. The
build warns when there's no page at `/menu/`.

## Daily specials

They're in `assets/plates.yaml`:

```yaml
week:
  mon:
    main: Pot roast and gravy
    sides: [Buttered greens, Mashed potato]
    price: 14.50
    with: coffee                      # optional; prints "with coffee"
dates:
  "2026-12-24":
    main: Baked ham and raisin sauce
    sides: [Scalloped potatoes, Green beans]
    price: 16.00
```

- Days are `mon`, `tue`, `wed`, `thu`, `fri`, `sat` and `sun`. A day you leave out has no button.
- A plate under `dates` replaces that weekday's plate on that date. Past dates do nothing.
- On a day with no plate, or a day you're closed, the page shows the next one with its day. After
  closing time, that day's plate stays up until midnight.
- The day buttons are for the next seven days, today included. A day you're closed has no button.
- Long names are set smaller to fit the plate. To let a long word break, put a soft hyphen in it:
  `"Hush\u00ADpuppies"`, in double quotes.
- With no specials, delete the file. The plate then shows `dish` from the settings, or isn't shown
  at all.

The build puts every plate in the page and the script picks today's, so you don't need to publish
the site again each day.

## Pages

Each Markdown file in `content/` is a page: `jobs.md` is at `/jobs/`. Link to it from `nav` or
`footer` in the settings.

```yaml
---
title: Jobs                           # the title tag, and the heading
heading: Work here                    # optional; a different heading on the page
description: Two open jobs at…        # optional; the first paragraph without it
image: kitchen.jpg                    # optional; the picture for shared links
imageAlt: The kitchen at lunch        # optional
about: true                           # optional; tells search engines it's the about page
noindex: true                         # optional; keeps it out of search engines and the sitemap
draft: true                           # optional; keeps it off the site
---
```

- `hugo new content parties.md` makes a page with a title. That comes from the demo's
  `archetypes/default.md`. Hugo's own version of that file adds `draft = true`. If your site
  has that one, take the line out of each new page.
- Hugo leaves out a page with a `date` that's still to come. No page prints its date, so you can
  delete the line.
- Link to another page by its file: `[allergens](allergens.md)`. The build warns if it isn't there.
- A folder with an `_index.md` in it is a page too, and lists the pages in the folder.
- Text in `content/_index.md` is printed at the end of the home page. Its `description` replaces
  the one in the settings on that page.
- Hugo leaves HTML tags out of Markdown. To use them, set `unsafe = true` under
  `[markup.goldmark.renderer]` in `hugo.toml`.

## Photos

Put a photo beside its page or in `assets/`. For a page with photos, a folder is easiest:
`content/party/index.md` with `room.jpg` next to it.

```md
![The back room](room.jpg)

{{< figure src="room.jpg" alt="The back room" caption="The back room in 1961" >}}

![The kitchen](/kitchen.jpg)
```

The last one is `assets/kitchen.jpg`. Photos are resized to WebP, up to 1600 pixels wide, and
never enlarged. A link to a photo opens a copy up to 2000 pixels wide.

In `figure`, `link` makes the picture a link, `attr` is a credit after the caption, `attrlink`
makes the credit a link, and `class` is for your own styles. The build warns about any other
setting.

Hugo can't resize HEIC or AVIF photos, and can't read a damaged one. The build warns and leaves
the picture out. Save it as a JPEG.

### Where a photo was taken

Phones and cameras write their make, model and serial number into every photo, and often the
place it was taken. The theme publishes resized copies, which don't have them, and keeps the photo
itself, beside a page or in `assets/`, off the site. The theme goes by the file's own ending, so a
new name in the front matter changes nothing.

For photos beside a page, that takes the `[[cascade]]` block from `exampleSite/hugo.toml`. A page
with `build` in its front matter needs `publishResources: false` there too, because its settings
replace the block. So does a folder's `_index.md` with `build` in its `cascade`. The build stops
if a photo would be published without them. Hugo has written files to `public/`, or the folder
`publishDir` names, by then, so delete that folder before you build again. The build also stops
when it finds an original there from an earlier build, if that folder is in the site's folder. It
can't look in a `publishDir` outside it, such as `../docs`, or in a folder named with `hugo -d`.

These are published as they are:

- Everything in `static/`, the folders `staticDir` names and the folders mounted into `static/`,
  with the folders and files linked into them. The same goes for each theme and module that the
  site uses and keeps in the site's folder, including this theme and those in `_vendor/`: its
  `static/` folder, or the folders that its settings or yours mount into `static/` in its place.
  The build stops for a picture there with the camera's make, model or serial number, or where it
  was taken, in its EXIF, XMP or IPTC data, including a second picture that a phone keeps after the
  first. A copy made smaller can still have it. The build also stops for metadata it can't read,
  such as compressed text in a PNG, and for a camera's raw files, such as `.CR3`, `.NEF` or `.DNG`.
  A copyright, the creator's or the camera owner's name, or the software may stay. A folder outside
  the site's folder can't be read, so the build stops when a setting or a mount names one.

  A file there is read as a picture when its name ends like one or its first bytes start like one,
  whatever else its name says: a copy a photo program keeps, such as `IMG_0001.jpg_original`, a
  camera's `.THM` or `.MPO`, or a name that starts with a dot or has no ending. A sidecar (`.xmp`)
  is read as a photo's XMP. Only files whose endings can't be a picture's, such as `.css`, `.pdf`
  or `.mp4`, are left unread.

  The theme finds these folders in your settings files, in TOML, YAML or JSON, at the top of the
  site and in `config/`, whatever their comments say, and in the same files of each theme and
  module. It asks Hugo which themes and modules the site uses, so it finds those that `theme`,
  `HUGO_THEME`, `hugo --theme` or `[[module.imports]]` names, and those they use in turn. The build
  stops for a settings file it can't read, and names it.
- SVG drawings in those folders, beside a page, in `assets/` and in the folders mounted into
  `assets/`. The build stops for a drawing with
  the camera's make, model or serial number, or the place, in its text, such as XMP in its metadata,
  and for one with a picture inside it that has them: a drawing made over a phone photo can keep
  the whole photo in it. It also stops for a picture inside a drawing it can't read, and for a
  compressed drawing (`.svgz`). Beside a page or in `assets/`, it stops whether or not a page uses
  the drawing.
- Documents, sound and video beside a page or in `assets/`, when a page uses them or links to them.
  A video from a phone can have the place in it too.

Move such a photo from `static/` to the same place in `assets/`: pages and settings can name it as
before, and get a copy without that data. Hugo can't make copies of HEIC, AVIF or raw files, so
save those as JPEGs first. Take sidecars and copies kept by photo programs out of `static/`. Icons
that browsers ask for by name, such as `apple-touch-icon.png`, have to stay where they are: save
them again without that data.

A page can't link to other kinds of files, such as a zip, beside it. The build warns. Put them in
`static/`.

The theme's render hooks for pictures and links in Markdown keep originals off the site. The build
stops when another one is in use: a `render-image.html` or `render-link.html` in your site's
`layouts/`, for every page or for one section, Hugo's own, which `useEmbedded = "always"` turns
on from Hugo 0.148, or one from another theme or module. That includes a copy of the theme's own,
since the theme can't tell what a copy does. To change how pictures are printed or where links go,
copy `layouts/_partials/page-picture.html` or `page-link.html` from the theme to the same place in
your site and change that: the theme's hooks use them, and the build tells them from another hook
by what your copy prints. Keep the part that makes a smaller copy of each photo: the build stops
when your copy prints a photo's own address or links to it, which publishes the photo as it is.

In each page that has a shortcode, the build also looks for the address of a photo beside a page
or in `assets/`. A shortcode of your own that prints one, with `.RelPermalink` or `.Permalink`,
publishes the photo as it is, so the build stops. Show photos with Markdown or the `figure`
shortcode, which print smaller copies.

The checks run once in each build, from the theme's `baseof.html`, `404.html`, `sitemap.xml`,
`robots.txt` and `llms.txt`, so a site with its own `baseof.html` is still checked.

The build doesn't check these, so keep photos with that data out of them:

- A page with both `list: never` and `render: never` whose file is outside the site's folder, or
  that `module.mounts` puts under a folder whose `cascade` gives it both. `publishResources: false`
  under `build` keeps its photos off the site.
- Themes and modules kept outside the site's folder, where templates can't read: a module Hugo
  downloads, and one that `themesDir` or `module.replacements` puts there.
- A render hook from another theme or module for one section only
- A layout of your own that publishes a photo, and a shortcode of your own that publishes one
  without printing its address in the page, as `.Publish` does. On a site with its own
  `baseof.html` and no `llms.txt`, the same goes for a shortcode that prints the address. The next
  build stops for the original left in `public/`, but a host that builds from a fresh copy of your
  site never has one there.
- Originals left by an earlier build in a `publishDir` outside the site's folder, such as
  `../docs`, or in a folder named with `hugo -d`
- Settings given with `hugo --config`, `--configDir` or `--layoutDir`, and a themes folder given
  with `hugo --themesDir` that Blueplate isn't in
- The JSON files that Google Takeout writes beside each photo, which can hold the place: take them
  out of `static/` and from beside your pages
- PDFs, videos and archives such as `.zip`. The build doesn't open them, and a PDF made from
  photos or an archive of photos keeps their data, as a video from a phone keeps the place.
- A photo added to `static/` while `hugo server` or `hugo --watch` runs. Hugo copies it at once,
  and the build stops the next time Hugo makes the pages again.

## Printing

`/menu/` has a print style. Print it from the browser to get the menus in two columns, with the
name, address and phone number at the top. The demo's three menus take two sheets.

## Colors and fonts

Every color, font, size and space is in `assets/css/tokens.css`. To change it, copy the file to
the same place in your own site and edit the copy. The plate, the counter and the stools use the
same colors as the text and buttons:

```css
--color-sky: oklch(90% 0.04 228);     /* background */
--color-plate: oklch(56% 0.105 241);  /* the plate and the double rules */
--color-well: oklch(47% 0.105 244);   /* the parts the names sit on */
--color-red: oklch(51% 0.19 27);      /* buttons, menu sections and the counter */
```

- Keep text at a contrast of 4.5 to 1: `--color-ink` and `--color-muted` on `--color-sky` and
  `--color-china`, and `--color-china` on `--color-well`, `--color-red` and `--color-coffee`.
- The favicon and the picture for shared links have the demo's colors. Put your own
  `favicon.svg` in your site's `static/`, and your own picture in its `assets/`, with
  `defaultImage.src` set to its name there, such as `"/og-default.jpg"`.
- For other fonts, put the `.woff2` files in your site's `static/fonts/`, copy
  `assets/css/fonts.css` to your site and change it, then change `--font-display` and
  `--font-body`. If the new display font is wider than Besley, lower `--plate-type` until the
  names fit the plate again. `0.9` makes them a tenth smaller.

## Publishing

Set `baseURL` first. The build is a folder of plain files, so `public/` works on any host.

Build command `hugo`, output directory `public`. Cloudflare Pages, Netlify and Vercel each read a
`HUGO_VERSION` variable: set it to `0.152.2`, the newest version the theme is tested with.

**In a subfolder:** for an address like `https://example.com/restaurant/`, set that as `baseURL`.
Links in the settings and in Markdown follow it. Links written as HTML tags don't, so include the
folder in those.

## If you know the Astro version

The two look the same and read the same YAML files. These are different:

| | Astro | Hugo |
| --- | --- | --- |
| Settings | `src/site.config.ts` | `hugo.toml` |
| Address, name and footer | `url`, `title` and `copyright` with the rest | `baseURL`, `title` and `copyright` at the top of the file |
| Menus | `src/content/menus/` | `assets/menus/` |
| Specials | `src/data/plates.yaml` | `assets/plates.yaml` |
| Pages | `src/content/pages/` | `content/` |
| Photos | `src/assets/` | Beside the page or in `assets/` |
| Colors | `src/styles/tokens.css` | `assets/css/tokens.css` |
| Fonts | Downloaded when you build | In the theme |
| `robots.txt` | A file you edit | Made from `baseURL` |
| Mistakes in settings | Always stop the build | Stop the build or give a warning. See [Settings](#settings) |
| Credit | Off without the `credit` setting | On without the `credit` setting |

## Removing the credit

Set `credit = false` under `[params]` in `hugo.toml`.

## License

MIT © 2026 PixelRaider (Ian Howells). See [LICENSE](./LICENSE). The fonts are under the SIL Open
Font License: see the OFL files in `static/fonts/`. Nettie's Lunchroom, Marrow Falls and the
people in the demo are fictional.
