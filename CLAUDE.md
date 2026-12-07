# Brass Score Pad

A browser app for writing and playing back short five-part brass band scores. You enter notes at concert pitch, see either the concert score or each player's transposed part, and hear it played back with a built-in synth, metronome, dynamics and repeats.

## What it does

- **Five parts**, top to bottom:
  - Cornet 1 and Cornet 2 (or Trumpet 1 and 2)
  - Tenor horn
  - Euphonium (or Baritone, or Trombone)
  - E♭ tuba
- **Note entry**: tap a stave to add a note to the end of that part. Tap a note to select it, then change its:
  - length, from semibreve to demisemiquaver (dotted or not, or a rest)
  - pitch (↑ ↓) and accidental
  - tie, slur (select the first note, press Slur, tap the last), pause (fermata), tuplet (duplet, triplet, quintuplet, sextuplet, septuplet), articulation (accent, marcato, tenuto, staccato, accent and staccato, tenuto and staccato), dynamic (*pp*–*ff*, *mfp*, *fp*, *ffp*) and hairpin
- **Copy and paste**: Copy (Ctrl/⌘+C) the selected notes, then Paste (Ctrl/⌘+V) into the bar of the selected note (or the play line).
  - Paste **replaces** what is there, padding with rests if needed.
  - Music copied from one part pastes into the selected part; music from several parts pastes into the same parts.
- **Bar… dialog** for the bar of the selected note (or the play line):
  - the time signature from that bar;
  - the tempo (beat note and bpm) from that bar;
  - inserting an empty bar (rests) before or after it, in that part only or in all parts. An all-parts insert moves later repeat, time signature and tempo marks along.
- **Selecting several notes**: Ctrl-click (⌘-click on a Mac), Shift-click for a run in one part, or the **Select several** button on touch screens. Length, dot, rest, accidental, articulation, dynamic, hairpin, ↑ ↓, Tie, Slur, Tuplet and Delete then apply to all the selected notes.
- **Views**:
  - Concert pitch, or transposed parts.
  - Full score, or a single part.
  - Concert key (G♭–E major) and opening time signature (4/4, 3/4, 2/4, 6/8). The time signature can change at any bar.
- **Pages on screen**: at most 10 staves at a time, so 2 systems of the full score, or 10 lines when one part is shown.
  - ◀ Previous / Next ▶ buttons sit above and below the score, and PgUp and PgDn work too.
  - During playback the page turns by itself to follow the play line.
  - Adding a note shows the page it went on.
- **Printing** (Print…, or Ctrl/⌘+P): A4 portrait, laid out separately from the screen.
  - What can be printed: the full score (concert pitch or transposed, chosen when printing), any single part, or all parts one after another.
  - Parts always print transposed in treble clef.
  - Pages have the title and page numbers. A full score fits about 3 systems per page, and a part about 10 lines.
  - Printing from the browser's own menu prints the full score as shown.
- **Score marks**:
  - Bar numbers, from bar 2.
  - A metronome mark (beat note and bpm), shown above the first stave, and tempo changes shown above the bar where they start.
  - Pauses (fermatas), over the note or rest in every part at that moment.
  - Start and end repeats, and 1st and 2nd time bars.
- **Playback** (Web Audio synth):
  - Parts can be muted or unmuted at any time, even while playing, with the speaker beside each part's name on the score or the buttons under "Playing". Loop is available.
  - A gold play line can be set by clicking the score; it follows the music and stays where it stopped.
  - Live tempo changes: slider, number box, and − / + buttons that repeat while held. They edit **the tempo mark in force at the play line** (the opening mark, or a later change, labelled "from bar N").
  - Tempo changes take effect from their bar, and a pause holds the whole band for twice the paused note's length.
  - Metronome on the beat note.
  - Dynamics, hairpins and articulations change the sound.
  - Repeats are followed, including 1st and 2nd time bars.
  - Each part can use the built-in synth (the default) or a recorded General MIDI instrument: trumpet, muted trumpet, French horn, trombone, tuba or brass section. Choose them under **Sounds** at the bottom of the page.
- **Saving**:
  - New starts an empty score. If the current score has any notes or repeats, a dialog first offers Cancel, "Save, then start new" or "Start new without saving". Undo brings the old score back.
  - Autosaves to `localStorage` (key `bsp-score`).
  - Save / Load to a `.json` file.
  - Undo (up to 200 steps).

## Structure

The whole app is **one file, `index.html`**: there is no build step, no framework and no code dependencies. It makes two kinds of external request:

- **Google Fonts** (Barlow, Barlow Condensed).
- **Recorded sounds**, only when a part is set to one. These are the FluidR3_GM sound files from [MIDI.js Soundfonts](https://github.com/gleitz/midi-js-soundfonts) at `https://gleitz.github.io/midi-js-soundfonts/FluidR3_GM/<instrument>-mp3.js`, released under CC BY 3.0. The credit line in the help text must stay.

To run it, open the file in a browser, or serve the folder statically (GitHub Pages serves `main`).

Within `index.html`:

1. **Design tokens and page sections.** `:root` CSS custom properties hold the colours, using `light-dark()` so light and dark themes both work. Each UI section has its own `<style>` block placed just before its markup:
   - header
   - palette and settings toolbars
   - the score "stand" (`<svg id="score">`)
   - a collapsible **Keyboard shortcuts** box (`<details id="keys">`), right-aligned under the score
   - transport: play, metronome, tempo
   - click mode, mixer, edit and file buttons
   - help text
2. **One `<script>` with a block `{ … }`** so nothing leaks to `window`. It is organised in this order:
   - **Constants**:
     - **Bars and time signatures**:
       - `score.time` is the opening time signature, and `score.ts` holds changes.
       - `tsAt(k)` and `barLenAt(k)` give a bar's time signature and length, `barStart(k)` where it starts, `grid(T)` bar starts up to beat `T`, and `barAt(T)` the bar holding beat `T`.
       - **Never assume one bar length.** There is no `barLen()`; `layout()`, beaming, warnings, `perfRuns()` and the metronome all use these helpers.
     - `S`, `GAP`, `PADT`, `LABW`, `MMH`: stave spacing and layout sizes, in SVG units. `GAP` is a `let` because printing tightens it. `LABW` is the left margin that holds each part's name and mute speaker.
     - `DURS`, `DYN`/`DV`, `ARTS`, `HAIRS`, `MMU`, `KEYS`, `TIMES`: the musical vocabularies.
     - `PARTS`: per-instrument transposition and sound.
   - **Pitch helpers**:
     - `natS` and `keyAlt`: semitone and key-signature maths.
     - `view`, `toView`, `fromView`: convert between concert and written pitch.
     - `pOf`, `dOf`: stave position for each clef.
     - `pname`: pitch names for the status line.
   - **Model and persistence**:
     - `sample()` builds the default score.
     - `okMM` and `okRep` validate stored or loaded data.
     - `save()` writes to `localStorage`.
     - `change(fn)` is the one way to edit the score with undo. It pushes history, runs `fn`, saves and re-renders.
   - **Drawing**: all done by building SVG strings.
     - `artMarks()` draws articulations, stacked outwards from the notehead: the staccato dot nearest, then the tenuto line, then the accent or marcato.
     - `glyph()` draws a note or rest, with ledger lines, accidental, stem, flags, dot and articulation. For a beamed note it draws only the stem, to the end `beamBar()` worked out.
     - `beamGroups(items, ts)` and `beamBar(…, ts)` beam quavers and shorter notes automatically, using that bar's time signature:
       - Notes are grouped by crotchet beat, or by dotted crotchet in 6/8.
       - In 4/4 and 2/4, a half bar of four plain quavers is one group.
       - Rests and notes of a crotchet or longer break a group.
       - Each group has one stem direction, from its average height, and a gently sloped beam.
       - Semiquavers and demisemiquavers get extra beams, and a lone short note in a group gets a stub.
     - `clef()` and `keysig()` draw the stave start.
     - `layout()` splits each part into bars and gives shared horizontal positions to beats that line up across parts.
     - `build(W, {PP, page, print})` lays out the whole score at width `W`, wraps bars into lines (systems) and **draws only one page** of `PP` systems. Lines on other pages only add their columns (with `pg`) to `COLS`, which the play line and page turns use. It draws staves, notes, barlines, repeats, time bars, bar numbers, ties, slurs, dynamics, hairpins, the metronome mark and the play line. It returns the SVG and the geometry: `COLS`, `barPg` (each bar's page), `nPages`, and so on.
       - Ties, slurs and hairpins that cross a page turn are drawn up to the page edge, or from the line start.
       - With `print`, nothing interactive is drawn: no selection, mute speakers, play line or faded parts.
     - `render()` draws the current `page` for the screen, using `pageSize()` (`MAXST` = 10 staves), stores the result in `L` for hit-testing, and updates the pagers. `drawCursor()` turns the page while playing; `setPage()` turns it on request.
     - **Printing**: `buildPrint(what, pitch)` sets the view, shows one part or all parts, sets a tighter `GAP`, then calls `build()` at `PW`×`PH` units (A4 less 12 mm margins) for each page into `#print`.
       - On screen, `#print` is hidden. In print, the `@media print` rules hide everything else.
       - `printing` stops the `beforeprint` fallback (print the full score as shown) from replacing pages that Print… has just laid out.
   - **UI state and controls**:
     - `cur` holds the palette settings for the next note.
     - `sel` is the selected note, and `arm` holds one-shot dynamic or hairpin choices.
     - `msel` holds the keys (`'part-index'`) of a multi-selection, with `sel` as its latest note. `pick()` adds to it (Ctrl/⌘, Shift for a run, or the `many` "Select several" mode).
     - **Every edit to selected notes goes through `targets()`**, which returns the multi-selection or the single selected note. `byPart()` groups them by part.
     - `applyCur(f)` applies one palette field (`'dur'`, `'dot'`, `'rest'`, `'acc'` or `'art'`) to every target. It never copies the other fields from the latest note.
     - **Copy, paste and empty bars**:
       - `copySel()` stores the selection in `clip`, one contiguous run per part, keeping only the slurs and tuplets inside it.
       - `pasteAt()` replaces from `barStart(repBar())`.
       - `insertBar()` inserts `restsFor(bar length)`.
       - `idxAt()` finds the first note at or after a beat; a note crossing the barline is left whole.
     - `tupArm` and `pend` handle entering tuplets with nothing selected: the next notes added to a part are grouped `n` at a time.
     - `mode` is `'add'` or `'pos'`, and `cursorT` is the play line's written beat.
     - `sync()` updates the controls from that state.
     - `setMark()` applies a dynamic to every target, and a hairpin to each part's first target.
     - Pointer handlers use `pt()`, `staffAt()` and `setCursorAt()` to work out what was clicked.
   - **Audio**:
     - `perfRuns()` turns repeat marks into the playing order: runs of written bars, with mappings `w2p` and `p2w`.
     - **Tempo map**:
       - `markAt(k)` gives the tempo mark in force at bar `k`: `score.mm`, or the latest `score.tm` change.
       - `pauseSpans()` finds every onset with a paused note (`fe`), held for the shortest paused note there.
       - `buildSeg()` turns the runs, marks and pauses into segments of performed beats, each with its seconds per crotchet, with pauses at twice the time.
       - `cumAt()` and `pAtCum()` convert between performed beats and seconds. `timeOf()`, `playBeat()` and the scheduler use them, with `anchorT`/`anchorB`/`anchorC`.
     - `markNow()` is the mark at the play line, which the tempo controls show and edit. `drawCursor()` re-syncs them when the mark in force changes.
     - `play()` builds an event list for notes and metronome clicks in performed beats.
     - A look-ahead scheduler (`pump` every 25 ms, about 150 ms ahead) fires events through `voice()` (two detuned sawtooths, a low-pass filter and vibrato) and `click()`.
     - `retempo()` rebuilds the segments and re-anchors beat-to-time on tempo changes, re-times sounding notes (`retime`) and re-queues unstarted ones.
     - `dynCurve()` gives a part's volume at any beat from dynamics and hairpins.
     - **Muting**: each part plays through its own gain node (`partG`). Muted parts are still scheduled, and `toggleMute()` fades that part's gain, so muting and unmuting act at once during playback, even on a sounding note.
     - **Articulations in playback**:
       - staccato plays half length, tenuto and staccato three quarters, marcato slightly short, and tenuto full length;
       - accents start louder, and marcato louder still.
     - Slurred notes are played legato, running into the next note, and the notes slurred into get no extra attack.
     - **Recorded sounds**:
       - `loadSound(name)` fetches an instrument file, using the browser's Cache Storage (`bsp-sounds-v1`) so each sound downloads once per device. It reads the base64 MP3 notes out of the file with a regular expression, never `eval`, and decodes them.
       - `prep()` evens out each note's loudness and finds loop points, so notes longer than the 3-second recordings can loop.
       - `sampleVoice()` plays the nearest recorded pitch, shifted if needed, because some top notes are silent and are skipped. It follows the same envelope and dynamics as `voice()`.
       - `fire()` and `blip()` use the synth for any part whose sound isn't ready, or failed to download.
   - **Keyboard shortcuts and start-up**, at the end. A `ResizeObserver` re-renders when the width changes.

### Data model (`score`)

```js
{ title, key /* concert key, -6..4 = flats/sharps */, time: '4/4',
  mm: { unit /* beat note in crotchets: 2, 3, 1, 1.5, .5 */, bpm /* 20–240 */ },
  ts: { [barIndex>0]: '3/4' } /* time signature changes */, tm: { [barIndex>0]: {unit, bpm} } /* tempo changes */,
  rep: { [barIndex]: { s?:1 /* start repeat */, e?:1 /* end repeat */, v?:1|2 /* time bar */ } },
  snd: ['synth'|'trumpet'|'muted_trumpet'|'french_horn'|'trombone'|'tuba'|'brass_section', … ×5] /* per-part sound */,
  cnt: 'Cornet'|'Trumpet', low: 'Euphonium'|'Baritone'|'Trombone' /* checked by okInst() */, view: 'concert'|'transposed',
  show: 'all'|'0'..'4', on: [1,1,1,1,1] /* mixer */,
  parts: [ /* 5 arrays of notes, top part first */ ] }
```

Each note is `{ d, alt, dur, dot, rest, tie?, sl?, tq?, tg?, art?, dyn?, hair?, fe? }` (`fe`: a pause):

- **`d`**: the **concert** diatonic step, where `0` is middle C (C4), `1` is D4, `-7` is C3 and so on.
- **`alt`**: the **concert** alteration in semitones, from −2 to +2. It is stored in full, not relative to the key signature.
- **`dur`**: the written length in crotchets (4, 2, 1, .5, .25, .125). `dot` makes it 1.5 times as long. **Always use `beats(n)` for the actual length**, because it also applies the tuplet ratio.
- **`tie`**: ties the note to the next note in the same part. It only takes effect when the next note is the same pitch (`tied()`).
  - **Ties into a 2nd time bar**: `tieIns()` finds, for each 2nd time bar, a tied note ending where the 1st time bar starts, whose pitch matches the 2nd time bar's first note. There is no extra field; it is worked out from the tie and the repeat marks.
    - **Drawing**: a short tie leads into the 2nd time bar's note. A tie that only goes into the 2nd time bar draws a stub and gives no warning.
    - **Playback**: `play()` extends the tied note across the jump (`TIr`) and doesn't strike the 2nd time note again (`SKIP`).
- **`sl`**: on the first note of a slur, the number of following notes it covers. Slurs never overlap, and `del()` shortens or removes them when notes are deleted. `slurAt()` finds the slur covering a note.
- **`tq`**: on every note of a tuplet, `[n, m]` meaning n notes in the time of m. The kinds are listed in `TUPS`: 2:3, 3:2, 5:4, 6:4 and 7:4.
- **`tg`**: on the first note of a tuplet group, how many notes the group covers.
  - Groups never overlap. `tupAt()` finds a note's group; `makeTup()` and `clearTup()` create and remove groups.
  - **Delete notes through `delAt()`**, which shortens any slur or tuplet group the note belonged to.
  - A tuplet number is drawn on the stem side, with a bracket unless the group is exactly one beamed group.
- **`art`**: one of the values in `ARTS`: `'acc'`, `'marc'`, `'ten'`, `'stac'`, `'acc-stac'` or `'ten-stac'`. **`dyn`** is one of `DYN`. **`hair`** is `'<'` or `'>'`, running to the next dynamic marking.

Loading a file must put the file's title into the title box *before* calling `change()`, because `save()` copies the box into the score.

There are no bar objects: bars are worked out from the running beat total and each bar's length (`barLenAt()`). Saved files are `{ app: 'brass-score-pad', version: 1, score }`. Whenever you add a field:

- validate it in `loadFile()` and, where needed, at the `localStorage` load;
- give it a default in `sample()`, so older files and autosaves still open.

## Conventions

### British note names and terms

Use British terminology in the UI, code, comments and docs. Some score markings use the usual Italian or symbolic names alongside: *Cresc.*, *Dim.*, ‖:, and dynamic names such as forte-piano.

| Use | Not |
|---|---|
| semibreve, minim, crotchet, quaver, semiquaver, demisemiquaver | whole/half/quarter/eighth… note |
| bar, barline | measure |
| stave (plural staves) | staff |
| 1st / 2nd time bar | 1st/2nd ending |
| tie, accent, staccato, hairpin | |

Note letters are A–G with ♭ ♯ ♮ symbols. Octave numbers follow scientific pitch (C4 = middle C), and the default key is B♭ major.

### Concert pitch is stored internally

`score.parts` always holds **concert** pitch (`d`, `alt`). Transposition happens only when drawing (`toView`) and when entering or editing in the transposed view (`fromView`). Never store written pitch. Playback (`midiC`) reads concert pitch directly. Ties, chains (`chain()`) and pitch moves (`move()`) compare and change concert values. The concert key is `score.key`; a part's written key is `score.key + PARTS[i].fifths`.

### Brass band transpositions, all parts in treble clef

Brass band parts are written in **treble clef for every instrument**, including euphonium, baritone and tuba. Each is written above concert pitch by the interval in `PARTS` (`steps` is diatonic steps up, `semis` is semitones up, `fifths` is sharps added to the key signature):

| Part | Instrument | Written above concert | steps / semis / fifths |
|---|---|---|---|
| Cornet (or Trumpet) 1 and 2 | B♭ | major 2nd | 1 / 2 / +2 |
| Tenor horn | E♭ | major 6th | 5 / 9 / +3 |
| Euphonium, Baritone or Trombone | B♭ (treble clef) | major 9th | 8 / 14 / +2 |
| E♭ tuba | E♭ (treble clef) | octave + major 6th | 12 / 21 / +3 |

- **Transposed view**: every part is in treble clef with its transposed key signature (`view()` returns clef `'t'`).
- **Trombone**: the brass band tenor trombone reads B♭ treble clef, so it shares the euphonium's transposition. Its synth sound (`SOUNDS.trom`) is brighter and more direct; `PARTS[3].snd` is a getter that follows `score.low`.
- **Concert view**: only there do euphonium/baritone/trombone and tuba use bass clef (`cclef: 'b'`), like a conductor's concert-pitch score.

Keep these intervals and the treble-clef rule when adding instruments or views. If you add a bass-clef option for euphonium or tuba parts, it must be an explicit choice, not the default.

### Must work well on phone, tablet and desktop

Every change has to work with touch on a phone (about 360–430 px wide) and a tablet (about 768–1024 px), as well as mouse and keyboard on a laptop or desktop. In practice:

- **Touch targets** are at least 44 × 44 px: `.b` sets `min-height` and `min-width` to 44px. Don't add smaller controls.
- **Pointer handling**:
  - Use `click` and pointer events, never hover alone.
  - The ghost-note preview is mouse-only (`pointerType === 'mouse'`).
  - Press-and-hold controls use `pointerdown`/`pointerup`/`pointerleave`/`pointercancel`, and `touch-action: manipulation` to avoid double-tap zoom.
- **Layout wraps instead of overflowing**:
  - Toolbars are `flex-wrap` groups, and `.sep` dividers hide below 600px.
  - The score SVG takes the full width; `render()` wraps bars into lines to fit `wrap.clientWidth`, and the `ResizeObserver` re-renders when the width changes.
  - Don't introduce fixed widths or horizontal scrolling. Keep dropdown option text short, because a `<select>` is as wide as its longest option.
- **Hit-testing** must convert pointer coordinates through `pt()`, which scales from screen pixels to SVG units. The SVG is scaled by `viewBox`, so raw `clientX`/`clientY` are wrong on small screens.
- **Keyboard shortcuts are extras.** Every action must also be reachable by a visible control.
  - Mouse modifiers: Ctrl/⌘-click adds a note to the selection, and Shift-click selects a run. Touch users use the "Select several" button instead.
  - Shortcuts: Space (play/stop), `1`–`6` (note length), `D` (dot), `R` (rest), `T` (tie), `S` (slur), `P` (pause), `M` (metronome), `I` (switch click mode), PgUp/PgDn (page), ↑ ↓, Backspace/Delete, Esc, Home, and Ctrl/⌘ with Z, C, V, S, O or P (P opens the app's Print dialog instead of the browser's).
  - Shortcuts are ignored while focus is in an input or select.
  - **The Keyboard shortcuts box lists every shortcut.** When you add or change one, update its list (`#keys`) in the same change.
- **Other expectations**: honour `prefers-reduced-motion`, keep light and dark themes working, and keep `:focus-visible` outlines.

## Working on it

- Keep it a single self-contained `index.html` unless there's a strong reason to split it. Match the existing compact style: short helper names and template-string SVG.
- **Score edits go through `change(fn)`** so undo, autosave and re-render all happen. Settings that shouldn't be undoable (view, mixer, tempo) call `save()` and `render()` directly.
- **Test in a real browser at phone, tablet and desktop widths**, for example with Playwright at 430, 820 and 1100 px. Check that:
  - drawing looks right (take screenshots);
  - there are no console errors;
  - for audio changes, the scheduled notes and clicks are right: wrap `AudioContext.prototype.createOscillator` to record start times and frequencies.
- **Keep the in-page help text up to date**: when behaviour changes, update the `<p class="note">` under the score.
