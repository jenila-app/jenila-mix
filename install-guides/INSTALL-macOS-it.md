# Installare Jenila Mix su macOS

Jenila Mix è gratuito.

## 1. Scaricare e copiare

1. Apri l'**[ultima versione](https://github.com/jenila-app/jenila-mix/releases/latest)** e scarica
   `jenila-mix-<version>-macos-arm64.dmg`.
2. Apri il file scaricato.
3. Trascina **Jenila Mix** nella cartella **Applicazioni**.
4. Espelli il disco «Jenila Mix» dalla barra laterale del Finder.

## 2. Aprire

Apri **Jenila Mix** da Applicazioni. macOS lo controlla una volta e ti chiede di
confermare l'apertura di un'app scaricata da internet: fai clic su **Apri**.

## Verificare il download (opzionale)

Ogni versione riporta il checksum SHA-256 dell'immagine disco in `SHA256SUMS.txt`:

```sh
shasum -a 256 ~/Downloads/jenila-mix-*-macos-arm64.dmg
```

Il valore deve corrispondere a quello pubblicato con la versione.

## Primo utilizzo

- Jenila Mix richiede l'accesso alle cartelle musicali che aggiungi; non le carica mai online.
- Al primo avvio mostra un breve tour introduttivo. Puoi rivederlo da **Impostazioni › Informazioni**.
- I modelli IA si scaricano da soli al primo avvio, una sola volta, da Hugging Face, e vengono verificati prima dell'uso. La separazione degli stem e l'analisi neurale di tempo e tonalità ne hanno bisogno; nel frattempo gli stem non sono disponibili e l'analisi è più semplice. **Impostazioni › Analisi** mostra l'avanzamento e la licenza di ogni modello.

## Aggiornamento

Scarica la nuova versione e sostituisci l'app in Applicazioni. Libreria,
impostazioni e analisi vengono mantenute.

## Disinstallazione

Sposta Jenila Mix da Applicazioni nel Cestino. I suoi dati si trovano in
`~/Library/Containers/com.jenila.mix`; elimina quella cartella per rimuoverli del tutto.
