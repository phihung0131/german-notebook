# German Notebook

Learn German from zero. Each lesson is a web page with English and Vietnamese translations, browser text-to-speech and self-graded exercises.

**Start learning:** [phihung0131.github.io/german-notebook](https://phihung0131.github.io/german-notebook/)

## Structure

```
index.html          table of contents, built from assets/lessons.js
games.html          games
lich-hoc-a1.html    A1 study schedule
lessons/            one HTML file per lesson
anki/               Anki deck for A1
assets/
  style.css         shared styles
  app.js            lesson rendering, speech, exercises
  lessons.js        lesson list
```

## Add a lesson

1. Copy an existing file in `lessons/` and give it the next number.
2. Edit `window.LESSON = { ... }` in the new file.
3. Add one line to `assets/lessons.js`.

### Section types

| Type | Use | Data |
|---|---|---|
| `vocab` | Words and phrases | `items: [[de, pronunciation, en, vi, note?], ...]` |
| `grammar` | Grammar, tables, comparisons | `html: "..."` (add `data-say="..."` for click to listen) |
| `dialog` | Dialogues | `lines: [[speaker, de, en, vi], ...]` |
| `alphabet` | Letter grid | `letters: [[letter, name, example, pronunciation, en, vi, note?], ...]` |

### Exercises (`quiz`)

- `kinds`: `meaning`, `listen`, `reverse`, `article`, `letter`. Questions are generated from the `vocab` sections.
- `custom`: your own questions, such as `{ q: "Ich ___ Nam.", opts: [...], a: "heiße", en, vi, why }`.
- `count`: number of questions per round.
