# Kako Pandocom pretvoriti Markdown datoteku u HTML

## Cilj

Ova uputa objašnjava kako pomoću alata Pandoc iz postojeće Markdown datoteke dobiti samostalnu HTML datoteku koju možete otvoriti u pregledniku.

## Preduvjeti

- Instaliran Pandoc
- Pristup bash terminalu
- Markdown datoteka koju želite pretvoriti (u ovoj uputi `ulaz.md`)

## Koraci

1. Instalirajte Pandoc preko upravitelja paketa svojeg sustava, na primjer na Debianu i Ubuntuu naredbom `sudo apt install pandoc`, a na macOS-u naredbom `brew install pandoc`.
2. Provjerite je li Pandoc ispravno instaliran:

   ```bash
   pandoc --version
   ```

3. Otvorite terminal i prijeđite u mapu u kojoj se nalazi datoteka `ulaz.md`.
4. Pokrenite pretvorbu naredbom:

   ```bash
   pandoc ulaz.md -s -o izlaz.html
   ```

   Zastavica `-s` (`--standalone`) stvara cjelovit HTML dokument sa zaglavljem i `<body>` elementom, a zastavica `-o` određuje ime izlazne datoteke.
5. Provjerite da se u mapi pojavila datoteka `izlaz.html`.
6. Otvorite datoteku `izlaz.html` u web-pregledniku.

## Očekivani rezultat

U mapi se nalazi datoteka `izlaz.html` koja sadrži sadržaj izvorne Markdown datoteke pretvoren u HTML: naslovi su postali elementi `<h1>`–`<h6>`, popisi elementi `<ul>` i `<ol>`, a blokovi koda elementi `<pre><code>`. Datoteka se u pregledniku prikazuje ispravno, bez dodatnih alata.
