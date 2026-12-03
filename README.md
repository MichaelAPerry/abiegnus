# ABIEGNUS, The Vault of the Adepti

This project is a 3D interactive reconstruction in the browser of the Vault of the Adepti: the seven-sided tomb of Christian Rosenkreutz from the *Fama Fraternitatis* (1614), which the Hermetic Order of the Golden Dawn built in the 1890s as a ritual room for the Adeptus Minor (5°=6°) grade. The site runs without accounts or tracking; your notes stay in your own browser (localStorage).

## Try it

- Live: https://michaelperry.org/abiegnus/
- GitHub Pages (the same page): https://michaelaperry.github.io/abiegnus/

## What's in it

The application offers three modes: Journey, Study and Contemplation. Journey gives short guided visits with a field guide. Study lets you click any of the 280 wall squares (7 walls × 40) to read its record: position, colour, sources, and a space for your own notes. Contemplation shows the room alone, without panels.

A twelve-minute guided meditation is included. The voice leads you through the door, around the seven walls in Westcott's rainbow order starting at Venus, up to the white ceiling and down to the black floor. Press "Begin in the Vault" and the camera turns to each wall as the voice names it.

Controls: drag to look, WASD or two fingers to move, arrow keys to turn. A small plan of the seven walls can be clicked to turn to a wall, there are Ceiling and Floor buttons, and Browse squares opens with a "Start here" list (the door, the Spirit wheel, the altar).

## How it was made

The application was designed by Codex (OpenAI) and refined by Claude (Claude Code, Anthropic). It is a Vite + three.js build. The meditation voice is ElevenLabs, the voice "AImee". The music under the voice was generated in code: a low C drone, one note per wall from the colour-to-note scale (red C, orange D, yellow E, green F, blue G, indigo A, violet B) and a bell at each turn. The research was done by Codex, with my help. My role was the idea, the direction and the final calls, and I approved what went public.

## What is checked and what isn't

The square positions follow Westcott's rules in Flying Roll XVII (1893) rule by rule: the Tree of Life in the centre column, planets beside their Sephiroth, zodiac signs by triplicity, the Kerubic signs, and the Spirit wheel at the top centre of each wall in black on white. The wall order and planet colours follow his rainbow ring: Venus is the door in the West; Mars and Jupiter meet at the East corner. The other sources are *The Equinox* I(3) (1910), pp. 219-222, and Vaughan's 1652 English *Fama*; the page quotes and links all three.

The square colours are estimated from a later printed colour plate whose edition is unconfirmed. Some floor and ceiling names are incomplete, and the altar is provisional. The app labels these items as such.

## Repo layout

The repository holds the built, static site that runs on the web, not the original Vite source project, which is not included here. The JavaScript is minified. It needs no build step: serve `docs/` with any static web server and open `index.html`. The `docs/` folder holds `index.html`, `assets/`, `audio/vault-meditation.mp3`, `emblems/` and `notices/three.txt`. GitHub Pages serves `docs/`.

## Credits and licence

The 3D rendering uses three.js under the MIT licence; its notice is in `docs/notices/three.txt`. The voice is by ElevenLabs. My code and text are licensed under MIT (see LICENSE). The meditation audio is not covered by MIT: the voice was made with ElevenLabs and its use follows their terms.
