# Getting started

Install in Claude Code:

```
/plugin marketplace add m4bwav/studywright
/plugin install studywright@studywright
```

Then give Claude photos of a worksheet and ask for a study game. Or build one yourself (Python 3, no packages):

```
python skills/studywright/scripts/sw.py check skills/studywright/decks/texas-filibusters.json
python skills/studywright/scripts/sw.py build skills/studywright/decks/texas-filibusters.json games/texas-filibusters.html
```

Open the `.html` file in a browser. Examples ship in `games/`.
