# Dopis Ježíškovi

Jednostránkový vánoční dopis: interaktivní sněžení, seznam přání na linkovaném papíře,
krájení jablka, lodičky ze skořápek a zlaté prasátko. Všechno je v jediném souboru `public/index.html`.

## Úprava seznamu dárků

V `public/index.html` najdi blok `TADY SI UPRAV DOPIS` (na začátku `<script>`) a uprav pole `darky`:

```js
{ nazev: "Sáňky", poznamka: "nejlíp červené", dulezitost: 3, odkaz: "https://..." }
```

`poznamka`, `odkaz` a `dulezitost` (1–3 hvězdičky) jsou nepovinné. Jméno pod dopisem je v `podpis`.

## Nasazení na Cloudflare

**Workers (z GitHubu):** Workers & Pages → Create → Workers → Import a repository → tento repozitář.
Build command nech prázdný, deploy command `npx wrangler deploy`, root directory `/`.
Název Workeru musí odpovídat `name` ve `wrangler.jsonc` (`dopis-jeziskovi`).

**Pages (z GitHubu):** Pages → Connect to Git. Framework preset *None*, build command prázdný,
output directory `public`.

**Ručně:** Pages → Upload assets → přetáhni složku `public`.

**Z příkazové řádky:** `npx wrangler deploy`
