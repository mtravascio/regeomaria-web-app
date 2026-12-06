# Rege O Maria — web app

La web app di **Rege O Maria**: la stessa applicazione Flutter di Android e iOS,
compilata per il browser e pubblicata su **https://webapp.regeomaria.net**.

Contiene le 33 lezioni con testo, video, quiz e PDF, i quattro percorsi, la
consacrazione e i contatti.

## Come è fatta

Questa cartella è **output di compilazione** (`flutter build web --release`),
non si modifica a mano. Il codice sta nel repository privato dell'app
(`mtravascio/rege-o-maria`), che non viene toccato: la compilazione parte da
una copia di lavoro, con un piccolo insieme di modifiche necessarie al browser.

Le modifiche sono poche e isolate:

- `lib/main.dart` — l'installazione del certificato Let's Encrypt
  (`SecurityContext`) è racchiusa in `if (!kIsWeb)`: sul web quell'oggetto non esiste
  e la pagina restava bianca;
- `lib/web/youtube_view.dart` — su mobile resta il player dell'app, sul web un
  iframe YouTube (`flutter_inappwebview` non funziona nel browser);
- `lib/screens/consacrazione/components/pdfpinchview.dart` — il salvataggio del PDF
  usa `path_provider`/`File`, che sul web non esistono: nel browser il PDF si scarica
  con un link temporaneo.

Il resto dell'app è identico alla versione Android/iOS.

## Pubblicare una nuova versione

```bash
cd ~/Documenti/RegeOMaria/webapp && ./build.sh
```

poi si sostituisce il contenuto di questa cartella con `publish/` e si fa commit.

Contenuti (testi, video, audio, PDF): Istituto del Verbo Incarnato.
