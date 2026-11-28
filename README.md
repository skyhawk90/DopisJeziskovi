# Dopis Ježíškovi

Jednostránkový vánoční dopis: interaktivní sněžení, seznam přání na linkovaném papíře,
krájení jablka, lodičky ze skořápek a zlaté prasátko. Všechno je v jediném souboru `index.html`.

## Úprava seznamu dárků

V `index.html` najdi blok `TADY SI UPRAV DOPIS` (na začátku `<script>`) a uprav pole `darky`:

```js
{ nazev: "Sáňky", poznamka: "nejlíp červené", dulezitost: 3, odkaz: "https://..." }
```

`poznamka`, `odkaz` a `dulezitost` (1–3 hvězdičky) jsou nepovinné. Jméno pod dopisem je v `podpis`.

## Nasazení na Cloudflare Pages

**Nejrychleji (bez instalace):** Cloudflare dashboard → Workers & Pages → Create → Pages →
*Upload assets* → přetáhni složku s `index.html` → Deploy.

**Z GitHubu:** Pages → *Connect to Git* → vyber tento repozitář. Framework preset: *None*,
build command nech prázdný, output directory `/`.

**Přes Wrangler:** `npx wrangler pages deploy . --project-name dopis-jeziskovi`
