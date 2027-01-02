# offtopic

Fotografie di Gabriel. Sito statico: `index.html` + `foto.json` + cartella `img/`.

- `foto.json` contiene le serie e le foto. L'ordine delle foto nel file è l'ordine sul sito; `tolta:true` nasconde una foto senza cancellarla.
- Le foto di animali e fiori possono avere `specie` (nome italiano) e `latino` (nome scientifico), mostrati a schermo intero. Per la fauna selvatica `luogo` resta sempre vuoto: il repository è pubblico.
- `gestione.html` è la pagina da cui Gabriel sposta e toglie le foto. Chiunque può aprirla, ma per pubblicare serve la sua chiave GitHub, salvata solo nel suo browser.
- Gabriel modifica `foto.json` direttamente su `main`: prima di toccarlo, partire sempre dall'ultima versione. Il formato (una riga per foto) è quello della funzione `scrivi` in `gestione.html`.
- `video.json` contiene i video di YouTube, nell'ordine del sito, più il link al canale. Un video per riga: `{"id":"<11 caratteri del link>","titolo":"…","luogo":"…","dettagli":"5c · 15 m","data":"AAAA-MM-GG"}` (`luogo`, `dettagli` e `data` si possono omettere), con `"verticale":true` per i video in verticale. Finché l'elenco è vuoto la sezione Video non si vede. Non va messo in `foto.json`, perché `gestione.html` lo cancellerebbe.
- `storie.json` contiene le foto che scorrono in apertura (dopo la `copertina` di `foto.json`) e le sotto-storie di ogni serie: una foto entra in una sotto-storia se il suo `luogo` è in `luoghi` o il suo file è in `foto`. Le altre finiscono in fondo. L'ordine resta quello di `foto.json`. Le serie sul sito si chiamano "Storie".
- `img/<id>.jpg` è la foto grande (1600 px), `img/<id>-xl.jpg` 2560 px, `img/<id>-s.jpg` la miniatura.
- `sortable.min.js` è [SortableJS](https://github.com/SortableJS/Sortable) 1.15.7, licenza MIT.
- Indirizzo: https://offtopicadventure.com (dominio su Cloudflare, sito su GitHub Pages). Il file `CNAME`, quando c'è, lo gestisce GitHub: non cancellarlo.
- `robots.txt` e `sitemap.xml` servono ai motori di ricerca.
