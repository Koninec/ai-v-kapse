# AI v kapse: kde pracovat

Všechno k projektu AI v kapse žije v tomto repu: `C:\Users\david\Desktop\projects\cznic\ai-v-kapse`
(GitHub https://github.com/Koninec/ai-v-kapse, větev `main`). Pracuj jen tady, nic mimo repo.

- `index.html`: žákovská prezentace (reveal.js), hlavní věc projektu.
- `prezentace-ucitele/index.html`: učitelská prezentace, obrázky v `prezentace-ucitele/img/`.
- `metodika/metodika.html` + `metodika/metodika_lektori.pdf`: metodika a poznámky pro lektory.
  `metodika/ai-v-kapse-ke-kopirovani.pdf`: interní texty ke kopírování (prompty, odkazy, texty pro Napkin).
  Poznámky pro lektory patří sem, ne do poznámek ve slajdech, pokud o to uživatel výslovně nežádá.
- `psi-a-kocky/`: 30 psů a 30 koček pro Teachable Machine, licence a autoři v `ZDROJE.txt`.
- `ai-v-kapse-zaloha.pdf`: záloha žákovské prezentace do PDF.

Neplatné staré kopie, nesahat: `C:\Users\david\Desktop\projects\mikro-projects\cznic\` a jakékoli
`metodika/` nebo `prezentace/` mimo toto repo.

## Pravidla

- Do učitelské ani žákovské prezentace nesahej, pokud o to uživatel nepožádá.
- Po změně `metodika.html` přegeneruj PDF (headless Edge, kvůli webovým písmům s časovou rezervou):
  `"C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe" --headless=new --disable-gpu --no-pdf-header-footer --virtual-time-budget=10000 --print-to-pdf=metodika/metodika_lektori.pdf file:///<plná cesta>/metodika/metodika.html`
- Commity a PR bez řádků o Claude (žádné Co-Authored-By ani „Generated with“).
- Dotazník zpětné vazby: https://forms.gle/oexvnrjHU18uReVD8 (QR na posledním slajdu obou prezentací).
