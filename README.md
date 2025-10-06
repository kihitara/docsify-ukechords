# UkeChords Plugin for Docsify

This is very much a work in progress! There are still improvements to be made, but it is stable.

![Preview of plugin output](/assets/images/ukechords-plugin-preview.png)

## Current features

* 🎼 Inline [Chord] parsing
* 📘 Section headings with @Chorus, @Verse
* 🎸 Diagram rendering from a chord library
* 🖨️ Clean, marginless print / PDF formatting
* 🧩 Custom block parsing (not relying on code fences or Markdown)

**+ Chord converter**

Not exactly part of the plugin, but the HTML and MD file to show it are in the `assets/chordtools` directory of this repository.

This is a basic HTML page with some JavaScript that takes JSON input and outputs the JSON SVG code required for the plugin's chord library.

## Known issues

These are current known issues that I'm working on getting fixed.

* None currently.

## Resolved issues / updates

* **Added chords** - 06/09/25 - Calt2, Fmaj7alt
* **Some chords were not showing even if they were in the library** - fixed 14/08/25

  The regular expression to identify chords was too restrictive. Replaced with a more flexible regular expression which matches the root note and then accepts any subsequent characters.

> [!NOTE]
> Chords that aren't in the chord library still won't show.

## Feature wish list

These are features I want to include, but them not being there doesn't break things.

* **Transpose**

  Previous version had a transpose feature that wasn't accurate. New version does not have this feature yet.

* **Hide chords**

  Toggle for showing or hiding the chords.

* **Responsive layout**

  Not sure if this is possible given the strict nature of lines in the song sheets, but it would be nice to have it be better on smaller screens. For now, turn your phone sideways and it all works. :D

## Installing the plugin

In your Docsify `index.html`, include:

```html
<script src="https://cdn.jsdelivr.net/gh/kihitara/docsify-ukechords@v1.0/docsify-ukechords.js"></script>
```

> [!TIP]
> This will be near the bottom of your `index.html` file directly above the closing `</body>` tag.

## Making a chord chart

This is an example of a chord chart:

```text
<!-- ukechords:start -->

@Verse 1

[Am]On a dark desert highway, [E7]cool wind in my hair
[G]Warm smell of colitas [D]rising up through the air
[F]Up ahead in the distance [C]I saw a shimmering light
[Dm]My head grew heavy and my sight grew dim, [E7]I had to stop for the night

@Chorus

[F]Welcome to the Hotel Califor[C]nia
[E7]Such a lovely place (such a lovely place), such a [Am]lovely face
[F]Plenty of room at the hotel Califor[C]nia
Any [Dm]time of year (any time of year), you can [E7]find it here.

<!-- ukechords:end -->
```

### Start and end tags

The starting and ending tags are required for the plugin to recognise the bounds of the song, as shown above.

### Section titles

You can write any title or text after an `@` symbol on its own line and this will be styled as a section heading.

To change the styling of the section titles, include this in your `index.html` CSS section and make your changes:

```css
.ukechords-section {
  background: #057557;
  color: white;
  padding: 0.4em 0.6em;
  margin: 1em 0 0.5em;
  font-weight: bold;
  border-radius: 4px;
  font-family: sans-serif;
}
```

### Chord notation

Chords are written inline with the lyrics, encased in square brackets. These will be raised to the line above the lyrics, aligned to the letter directly following the square brackets. They are styled in bold and blue by default.

To change the style of the chords in the song sheet, include this in your `index.html` CSS section and make your changes:

```css
.ukechords-chords {
  font-weight: bold;
  color: #e35c1e;
}
```

### Chord diagrams

These are generated as SVG and displayed above the song. The plugin searches the lyrics for anything enclosed in square brackets, and compares results against the `chordsSVG` constant list. Where matches are found, the SVG chord chart is shown.

Each chord is only shown once, even if it appears multiple times in the song.

Where a matching chord cannot be found in the SVG list, no chord chart is shown for that chord.

This allows you to use the square brackets for other notations, like the "shout" here:

![Using chord line for other notations](/assets/images/ukechords-notation-on-chord-line.png)

Which is created like so:

```txt
<!-- ukechords:start -->

[G]Ta - tou, [A7]ta - tou [D]E!
[shout]Hi aue hi!

<!-- ukechords:end -->
```

