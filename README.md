# Scor Ținte

Aplicație web (PWA) pentru punctarea țintelor de **pistol aer comprimat 10 m**, pornind de la o poză făcută cu telefonul.

**Aplicația:** https://mihaichrapan.github.io/scor-tinte/

## Ce face
- Detectează automat găurile din ținta fotografiată și calculează scorul pe inele (1–10).
- Poți corecta cu degetul: muți, adaugi sau ștergi o gaură, iar totalul se recalculează.
- Poți ajusta centrul și mărimea inelelor, iar aplicația marchează găurile aflate la limita dintre două inele.
- Păstrează istoricul pe trăgător și pe dată, cu total, medie și graficul seriilor.
- Funcționează și fără internet după prima instalare.

## Instalare pe telefon
1. Deschide linkul de mai sus în Chrome sau Samsung Internet.
2. Meniu, apoi **Instalează aplicația** (sau **Adaugă pagină la ecranul de pornire**).
3. Pornește aplicația din ecranul de pornire.

## Cum se folosește
1. Apasă **Fă poză** (camera) sau **Galerie**.
2. Fotografiază ținta din față, drept de sus, pe o foaie albă și cu lumină uniformă.
3. Verifică găurile detectate și corectează-le dacă e nevoie.
4. Alege trăgătorul și data, apoi apasă **Salvează**.

## Date și copii de siguranță
Seriile se salvează **doar în telefonul** pe care ai folosit aplicația. Nu se trimite nimic pe niciun server.
În tab-ul **Istoric** ai **Salvează copie de siguranță** și **Importă copie**. Fă o copie din când în când, pentru că dacă ștergi datele browserului sau dezinstalezi aplicația, seriile se pierd.

## Limitări
- Găurile aflate în umbră pot fi ratate. Le adaugi manual cu un tap.
- Fără corecție de perspectivă și fără scor zecimal.
- Geometria țintei este cea standard ISSF pentru 10 m (inelul 10 cu diametrul de 11,5 mm).

## Actualizare
Înlocuiești fișierele din repository și mărești `VERSION` în `sw.js`, ca telefoanele să ia versiunea nouă.
