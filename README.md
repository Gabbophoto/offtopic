# offtopic

Fotografie di Gabriel. Sito statico: `index.html` + `foto.json` + cartella `img/`.

- `foto.json` contiene le serie e le foto. L'ordine delle foto nel file è l'ordine sul sito; `tolta:true` nasconde una foto senza cancellarla.
- `gestione.html` è la pagina da cui Gabriel sposta e toglie le foto. Chiunque può aprirla, ma per pubblicare serve la sua chiave GitHub, salvata solo nel suo browser.
- Gabriel modifica `foto.json` direttamente su `main`: prima di toccarlo, partire sempre dall'ultima versione. Il formato (una riga per foto) è quello della funzione `scrivi` in `gestione.html`.
- `img/<id>.jpg` è la foto grande (1600 px), `img/<id>-xl.jpg` 2560 px, `img/<id>-s.jpg` la miniatura.
- `sortable.min.js` è [SortableJS](https://github.com/SortableJS/Sortable) 1.15.7, licenza MIT.
