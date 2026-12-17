# Roberto Román Rodríguez: website options

Live: https://creativecravens.github.io/ROBERTO/

Two finished designs for Roberto to choose from. The chooser bar at the bottom
switches between them and sends the choice back.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The chooser shell. Loads both designs in frames, handles the "I like this one" flow. |
| `a/index.html` | **Option A**, the deep navy design. |
| `b/index.html` | **Option B**, the light editorial design. |
| `assets/i18n.js` | English and Spanish for both designs. One dictionary, shared. |
| `assets/roberto.jpg` | The portrait both designs use. |
| `assets/roberto-alt.jpg` | The other headshot, not currently used. |
| `assets/besley.woff2`, `assets/atkinson.woff2` | Fonts, shared by both designs. |

## Changing things

**Swap the portrait.** In `a/index.html` and `b/index.html`, change
`../assets/roberto.jpg` to `../assets/roberto-alt.jpg`.

**Change any Spanish wording.** Edit the entry in `assets/i18n.js` and nothing
else. The key is the exact English text on the page; the value is the Spanish.

**Change English wording.** Edit the page itself, then update the matching key
in `assets/i18n.js` so the Spanish still finds it.

**Send the choice somewhere.** At the top of the script in `index.html`, fill in
`SEND_TO_WHATSAPP` (digits with country code) and `SEND_TO_EMAIL`. Left blank,
the client picks the chat or types the address themselves.

## Notes

The language switch lives in each design's own header. Clicking it tells the
shell, which passes the choice to the other design, so both stay in step.
`?lang=es` on any URL opens that page in Spanish.
