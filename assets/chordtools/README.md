# Chord Converter Tools

## Core files

The only two files in here you really need are:

* `chordconverter.html`
* `chordconverter.md`

Add both to any directory in your Docsify instance. You will need to edit the `href` path in the `iframe` of `chordconverter.md`:

```html
<iframe src="/directory/path/chordconverter.html" width="100%" height="900px"></iframe>
```

## Reference files

The other two files included in this directory are:

* `chords.js` - A standalone version of the `chordSVGs` constant. Reference only.
* `chordlibrary.json` - The full JSON of the current chord library. This is what is fed into the Chord Converter, and the `chords.js` is essentially the output.

They are for reference only and are not necessary for the plugin or the Chord Converter.
