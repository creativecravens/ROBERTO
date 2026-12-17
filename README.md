# Roberto Román Rodríguez: website options

Live: https://creativecravens.github.io/ROBERTO/

Four finished designs for Roberto to choose from. The bar at the bottom switches
between them and sends his pick back with notes.

## The four

| | Design | Folder |
| --- | --- | --- |
| **A** | Cream and mint, arch portrait, workshop work sample | `a/` |
| **B** | Bold teal, big name, patient handout and data chart | `b/` |
| **C** | Deep navy, career chart, full resume detail | `c/` |
| **D** | Light editorial, career chart, full resume detail | `d/` |

## Other files

| Path | What it is |
| --- | --- |
| `index.html` | The chooser shell. Loads all four in frames and handles the "I like this one" flow. |
| `assets/i18n.js` | English and Spanish for designs B, C and D. One dictionary, shared. Design A carries its own Spanish in `data-es` attributes. |
| `assets/roberto.jpg` | The portrait designs C and D use. |
| `assets/roberto-alt.jpg` | The other headshot, not currently used anywhere. |
| `assets/a-hero.webp` | Design A's portrait, cut out and set on a mint gradient. |
| `assets/b-bust.webp`, `assets/b-bust2.webp` | Design B's cut-out portraits. |
| `assets/*.woff2` | Fonts. A uses DM and Lora, B uses Archivo, C and D use Besley and Atkinson. |

## Changing things

**Swap the portrait in C or D.** Change `../assets/roberto.jpg` to
`../assets/roberto-alt.jpg` in `c/index.html` or `d/index.html`.

**Change Spanish wording in B, C or D.** Edit the entry in `assets/i18n.js` and
nothing else. The key is the exact English text on the page.

**Change Spanish wording in A.** Edit the `data-es` attribute on that element.

**Change English wording.** Edit the page itself, then update the matching key in
`assets/i18n.js` (or the `data-es` attribute, in A) so the Spanish still finds it.

**Send the choice somewhere.** At the top of the script in `index.html`, fill in
`SEND_TO_WHATSAPP` (digits with country code) and `SEND_TO_EMAIL`. Left blank,
the client picks the chat or types the address himself.

## Notes

The EN/ES switch sits in each design's own header. Clicking it tells the shell,
which passes the choice to the other three, so all four stay in step. `?lang=es`
on any URL opens that page in Spanish. Press 1, 2, 3 or 4 to switch designs.

Contact details across all four: rroman750@gmail.com, +506 8921 7923, Tibás,
Costa Rica, and the LinkedIn profile.

The work samples in designs A and B are Roberto's own exercises, not client work,
and they say so on the page.
