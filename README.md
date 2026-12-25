# italypilled memes

I meme della pagina Instagram [italypilled](https://www.instagram.com/italypilled/), per l'app «Scroll» di
[Bologna in 3D](https://github.com/leonardoman9/bologna-3d). Pubblicati con GitHub Pages; i contenuti sono
dell'autore della pagina.

`feed.json` e `media/` si scrivono dalla cartella del gioco, a partire dall'esportazione di Instagram
(solo «Media», formato JSON):

```sh
node tools/import-scroll.mjs <export.zip> all ../italypilled-memes
cd ../italypilled-memes && git add -A && git commit -m "Nuovi post" && git push
```
