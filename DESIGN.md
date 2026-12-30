---
name: CREA 20072
description: Associazione di genitori e cittadini che organizza eventi, cultura e momenti di comunità a Pieve Emanuele.
colors:
  honey: "#E3A500"
  honey-deep: "#C28D00"
  honey-ink: "#8A6400"
  honey-wash: "#FFF8E6"
  night-ink: "#111111"
  slate-ink: "#1F2933"
  muted-slate: "#6B7280"
  hive-paper: "#F7F7F7"
  white: "#FFFFFF"
  night: "#000000"
  night-muted: "#A1A1AA"
typography:
  display:
    fontFamily: "Montserrat, system-ui, sans-serif"
    fontSize: "4.5rem"
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Montserrat, system-ui, sans-serif"
    fontSize: "3rem"
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Montserrat, system-ui, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  body:
    fontFamily: "Montserrat, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
  lead:
    fontFamily: "Montserrat, system-ui, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Montserrat, system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "0.08em"
rounded:
  input: "12px"
  card: "20px"
  modal: "28px"
  feature: "40px"
  full: "999px"
spacing:
  xs: "8px"
  sm: "16px"
  md: "24px"
  lg: "48px"
  section-mobile: "40px"
  section-tablet: "80px"
  section-desktop: "120px"
components:
  button-primary:
    backgroundColor: "{colors.honey}"
    textColor: "{colors.night-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: "16px 40px"
    height: "52px"
  button-primary-hover:
    backgroundColor: "{colors.honey-deep}"
    textColor: "{colors.night-ink}"
  button-secondary:
    backgroundColor: "{colors.white}"
    textColor: "{colors.slate-ink}"
    rounded: "{rounded.full}"
    padding: "10px 22px"
  chip-filter:
    backgroundColor: "{colors.white}"
    textColor: "{colors.slate-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: "10px 22px"
  chip-filter-active:
    backgroundColor: "{colors.honey}"
    textColor: "{colors.night-ink}"
  card-event:
    backgroundColor: "{colors.white}"
    textColor: "{colors.slate-ink}"
    rounded: "{rounded.card}"
  card-featured:
    backgroundColor: "{colors.hive-paper}"
    textColor: "{colors.slate-ink}"
    rounded: "{rounded.feature}"
  input-dark:
    backgroundColor: "#1A1A1A"
    textColor: "{colors.white}"
    rounded: "{rounded.input}"
    padding: "16px"
  date-badge:
    backgroundColor: "{colors.honey}"
    textColor: "{colors.night-ink}"
    rounded: "{rounded.input}"
    width: "70px"
---

# Design System: CREA 20072

## Overview

**Creative North Star: "L'Alveare di Pieve"**

CREA 20072 è un alveare: tante persone diverse (genitori, amici, vicini) che lavorano insieme e producono qualcosa di dolce per tutto il quartiere. Il sito deve sembrare fatto da loro, non da un'agenzia. Il miele è l'unico colore della marca e segna i momenti in cui si agisce o ci si ritrova: prenotare, seguire, scrivere, la data del prossimo evento. Tutto il resto è carta bianca, inchiostro scuro e soprattutto **le foto vere degli eventi**: il falò di Sant'Antonio, il cinema sotto le stelle, lo schiuma party, i bambini alla festa di Natale.

Il tono è caldo e familiare. Chi arriva è un genitore con il telefono in mano, spesso dal link di un gruppo WhatsApp: deve capire in cinque secondi cos'è CREA, qual è il prossimo appuntamento e come prenotare. La densità è bassa, i testi sono brevi e diretti, l'interfaccia è morbida (angoli arrotondati, bottoni a pillola) ma senza decorazioni: niente glow, sfumature, emoji nell'interfaccia o righe di icone tutte uguali (unica eccezione gli esagoni, vedi "Esagoni d'alveare").

Il restyling è online da dicembre 2026. Questo documento descrive il sito com'è e le regole per le modifiche future: dove codice e DESIGN.md divergono, vale il DESIGN.md.

**Key Characteristics:**
- Un solo accento, il miele (#E3A500), sempre con testo scuro sopra.
- Le foto degli eventi di CREA sono il materiale principale della pagina, non un dettaglio dentro le schede.
- Un solo carattere, Montserrat, con grandi titoli 800 e testo 400 leggibile.
- Superfici piatte separate da tono (bianco / carta d'alveare / notte), non da ombre e bordi.
- Mobile first: barra "Prenota" fissa in basso, prenotazione via WhatsApp con messaggio già scritto.

## Colors

Una palette d'alveare: miele, carta chiara e inchiostro notte, con il miele usato poco perché si faccia notare.

### Primary
- **Miele d'Alveare** (#E3A500): bottoni principali (Prenota, Invia, Seguici), filtro attivo, badge data, il numero della community. Mai come colore del testo su sfondo chiaro, dove il contrasto è 2,2:1. Unica eccezione voluta: i numeri del Decalogo.
- **Miele Scuro** (#C28D00): stato hover e premuto dei bottoni miele.
- **Miele Inchiostro** (#8A6400): quando serve il miele *come testo* su bianco o carta (date nelle card, link evidenziati). Contrasto 5,4:1 su bianco.
- **Velo di Miele** (#FFF8E6): sfondo tenue per evidenziare (hover delle opzioni di prenotazione, badge "partecipanti"). Il testo sopra resta Ardesia o Miele Inchiostro.

### Neutral
- **Inchiostro Notte** (#111111): testo su tutti i fondi miele (8,7:1) e sfondo della sezione community.
- **Ardesia** (#1F2933): tutto il testo corrente, i titoli e le descrizioni su fondi chiari (14,8:1 su bianco).
- **Ardesia Tenue** (#6B7280): solo note secondarie su bianco (4,8:1). È il grigio più chiaro ammesso su fondo chiaro.
- **Carta d'Alveare** (#F7F7F7): fondo alternato delle sezioni (Decalogo, archivio) e dell'evento in evidenza, per separare senza righe.
- **Bianco** (#FFFFFF): fondo principale, card.
- **Notte** (#000000): footer e contatti.
- **Notte Tenue** (#A1A1AA): testo secondario su fondi notte (8,2:1).

### Named Rules
**The Dark-on-Honey Rule.** Sul miele si scrive sempre in Inchiostro Notte (#111111), mai in bianco. Vale per bottoni, filtri attivi, badge data, banner. Il bianco sul miele è 2,2:1 e fallisce WCAG AA.

**The One Honey Rule.** Il miele occupa al massimo il 10% di una schermata. Se tutto è giallo, niente è un invito. Le eccezioni sono un solo banner pieno per pagina (il banner social su mobile) e il numero della community.

**The Full Ink Rule.** Il testo da leggere è in Ardesia piena. Il grigio (#555, #9CA3AF) per i paragrafi fa sembrare la pagina sbiadita e su bianco scende sotto 4,5:1.

**The No Category Rainbow Rule.** Le categorie (famiglie, tradizioni, spettacoli) non hanno un colore proprio: niente blu, arancio o viola. Si distinguono per la parola, scritta in un chip bianco o miele.

## Typography

**Display Font:** Montserrat (con system-ui, sans-serif)
**Body Font:** Montserrat (con system-ui, sans-serif)

**Character:** Un solo carattere geometrico, robusto nei titoli (800, tracking stretto) e tranquillo nel testo (400). Diretto e popolare, come una locandina ben fatta.

### Hierarchy
- **Display** (800, 4.5rem desktop / 2.25rem mobile, 1.05): solo il titolo dell'hero e il titolo dell'evento in evidenza. Massimo due righe a ogni larghezza.
- **Headline** (800, 3rem desktop / 1.875rem mobile, 1.1): titoli di sezione (Perché lo facciamo, Il Decalogo, I momenti di comunità).
- **Title** (700, 1.25rem, 1.2): titoli delle card evento e delle voci del decalogo.
- **Lead** (400, 1.25rem, 1.6): la frase sotto l'hero e il testo "Chi siamo". Massimo 65 caratteri per riga.
- **Body** (400, 1rem, 1.6): descrizioni degli eventi, testo del decalogo, form. Mai sotto 16px per il testo da leggere.
- **Label** (700, 0.75rem, 0.08em, maiuscolo ammesso): solo date, categorie e nomi dei campi del form. Mai sotto 12px.

### Named Rules
**The Two-Line Title Rule.** Nessun titolo supera due righe, a nessuna larghezza. Si accorciano le parole prima di ridurre la dimensione. Il titolo scelto per l'hero è "Non aspettiamo. Lo organizziamo.".

**The Few Capitals Rule.** Il maiuscolo è per i titoli e per le etichette brevi (date, categorie). Sottotitoli, slogan e frasi di servizio ("La nostra storia, un evento alla volta", "Scorri per esplorare") vanno in minuscolo normale, a dimensione leggibile.

**The 16px Floor Rule.** Il testo da leggere parte da 16px. Le scritte a 9, 10 e 11px vanno eliminate o portate a 12px se sono etichette.

## Layout

Contenitore centrato largo fino a 1280px, con margini laterali di 20px su mobile e 24px da tablet in su. Lo spazio tra le sezioni cresce con lo schermo: 40px su mobile, 80px su tablet, 120px su desktop. Lo spazio dentro una sezione è sempre più piccolo di quello tra le sezioni.

Su mobile le griglie diventano una colonna, Decalogo compreso. Fa eccezione la striscia di foto "Dai nostri eventi", che scorre di lato: l'ultima foto visibile è tagliata, così si capisce che continua. Sotto i 1024px compare la barra fissa in basso con il prossimo evento e il bottone Prenota. Il footer lascia spazio sotto (144px) perché la barra non copra il form.

Breakpoint: 640px (sm), 768px (md), 1024px (lg), come Tailwind.

### Named Rules
**The Real Photos First Rule.** Le foto degli eventi di CREA sono il contenuto principale. L'hero usa una foto vera di un evento CREA (non una texture o un'immagine stock). Le card dell'archivio mostrano sempre la locandina, mai una foto della galleria. Le gallerie non restano chiuse nelle schede: una selezione di foto è visibile nella striscia "Dai nostri eventi".

**The Never Empty Rule.** Quando non c'è un evento in programma la pagina non mostra un riquadro vuoto: il riquadro in evidenza sparisce e il bottone dell'hero porta all'archivio. Su mobile restano il banner social e la barra in basso con "Seguici". L'ultimo evento non si ripete in evidenza: è già il primo dell'archivio.

## Elevation & Depth

Il sistema è piatto. La profondità si ottiene con tre toni di fondo (bianco, carta d'alveare #F7F7F7, notte #000/#111) e con la scala. Le ombre esistono solo per ciò che galleggia davvero sopra la pagina: la barra di navigazione dopo lo scroll, la barra Prenota in basso, le finestre (scheda evento, prenotazione, galleria).

### Shadow Vocabulary
- **Barra fissa** (`box-shadow: 0 -4px 6px -1px rgba(0,0,0,0.1)`): barra Prenota in basso su mobile.
- **Navigazione dopo lo scroll** (`box-shadow: 0 10px 15px -3px rgba(0,0,0,0.1)`): nav quando la pagina scorre oltre 30px.
- **Hover card** (`box-shadow: 0 20px 40px rgba(0,0,0,0.12)`): card evento al passaggio del mouse, insieme a un sollevamento di 6px.

### Named Rules
**The Flat-At-Rest Rule.** Card, bottoni e badge sono piatti quando nessuno li tocca. L'ombra compare solo al passaggio del mouse o su elementi fissi. Niente glow colorati (l'ombra miele sotto i bottoni va tolta).

**The One Blur Rule.** La sfocatura dello sfondo (backdrop-blur) è ammessa solo sulla barra di navigazione. Niente effetto vetro su badge, card o bottoni.

## Shapes

Forme morbide e amichevoli, scelte una volta: i bottoni e i chip sono pillole piene (999px), le card evento hanno angoli da 20px, l'evento in evidenza 40px, le finestre 28px, i campi del form 12px. Le immagini dentro le card seguono gli angoli della card (overflow nascosto) e in archivio usano un formato costante 4:3 (o quadrato), con `object-position` regolabile dall'admin per non tagliare i volti.

I bordi sottili sono ammessi solo nei campi del form, nei bottoni secondari, nei chip non attivi e tra le voci del Decalogo. Card e sezioni si separano con il fondo, non con righe da 1px.

## Components

### Buttons
Pieni, sicuri, facili da premere col pollice.
- **Shape:** pillola (999px), altezza minima 52px (44px nella barra fissa).
- **Primary:** fondo Miele (#E3A500), testo Inchiostro Notte (#111111), Montserrat 700, maiuscolo con 0.05em di spaziatura, 16px 40px di padding.
- **Hover / Focus:** fondo Miele Scuro (#C28D00), sollevamento di 2px. Focus visibile con anello da 3px in Inchiostro Notte a 2px di distanza. Niente ombra colorata.
- **Secondary:** fondo bianco, testo Ardesia, bordo da 1px #E5E7EB; su fondo notte, fondo bianco e testo Inchiostro Notte.
- **Un solo bottone primario per schermata.** Sui social si usa un bottone primario e gli altri secondari.

### Chips
- **Style:** filtri dell'archivio a pillola, fondo bianco, testo Ardesia, 12px 700 maiuscolo, bordo #E5E7EB.
- **State:** l'attivo ha fondo Miele e testo Inchiostro Notte, con `aria-pressed="true"`. Hover: bordo Miele Inchiostro, testo Miele Inchiostro.

### Cards / Containers
- **Corner Style:** 20px (card evento), 40px (evento in evidenza).
- **Background:** card evento bianche su Carta d'Alveare; evento in evidenza in Carta d'Alveare su fondo bianco, senza etichette sopra il titolo.
- **Shadow Strategy:** piatte a riposo, vedi Elevation & Depth.
- **Border:** nessuno; la separazione viene dal fondo della sezione.
- **Internal Padding:** 16px su mobile, 28px su desktop.
- **Contenuto della card evento:** locandina in alto (a sinistra su mobile, 112px di larghezza), data in Miele Inchiostro, titolo, una riga di descrizione, numero partecipanti. Tutta la card è un link o un bottone accessibile da tastiera (Invio e Spazio).

### Inputs / Fields
- **Style:** sul fondo notte del footer, campo #1A1A1A, testo bianco, bordo rgba(255,255,255,0.2), angoli 12px, 16px di padding.
- **Focus:** bordo Miele e fondo leggermente più chiaro; il focus è sempre visibile.
- **Placeholder:** rgba(255,255,255,0.6) almeno, così da restare leggibile (4,5:1).
- **Error / Success:** messaggio sotto il bottone, in parole ("Messaggio inviato", "Non siamo riusciti a inviarlo, scrivici a…"), senza emoji.

### Navigation
- **Desktop:** logo + "CREA 20072" a sinistra, quattro link (Chi siamo, Decalogo, Eventi, Contatti) e icone social a destra. Link in Montserrat 700, 13px, Ardesia; hover in Miele Inchiostro. Fondo bianco al 95% con sfocatura (l'unica ammessa).
- **Mobile:** logo, social e hamburger da 44px. Il menu a tutto schermo, quando è chiuso, non deve essere raggiungibile col tasto Tab (`inert` o `visibility:hidden`).

### Date Badge (signature)
Il quadratino miele con giorno e mese ("17 / OTT") in alto a sinistra sulla foto dell'evento in evidenza. Fondo Miele, testo Inchiostro Notte, giorno a 30px 800, mese a 12px 700, angoli 12px, senza ombra. È la firma visiva del "prossimo appuntamento" e può tornare sulla barra fissa e nelle card.

### Booking Sheet (signature)
Il pannello "Prenota il tuo posto": da sotto su mobile, al centro su desktop. Due opzioni grandi (WhatsApp, Email), ognuna con icona su quadrato colorato, nome e una riga di spiegazione. WhatsApp è la prima scelta, perché è il canale delle famiglie. Quando è chiuso non deve ricevere il focus.

### Esagoni d'alveare (signature)
Esagono miele chiaro (#FCEBB8) con icona in Miele Scuro; al passaggio del mouse diventa Miele con icona Inchiostro Notte. Si usa solo in due punti:
- **Decalogo:** lista di frasi su due colonne da tablet in su, una su mobile. Ogni voce ha esagono, numero in Miele (#E3A500), titolo e testo, con una riga sottile #E5E7EB sopra.
- **Comunità, Creatività e Condivisione:** esagono più grande sopra il titolo.

### Striscia di foto
Cinque foto verticali uguali (4:5, angoli 20px), una per evento, con il nome dell'evento sotto. L'etichetta è "Dai nostri eventi", non "feste". Su mobile scorre di lato. Un tocco apre la galleria.

### Etichetta "Sold out"
Pillola con fondo Inchiostro Notte e testo Miele, 12px 800 maiuscolo. Compare nelle card, nella scheda dell'evento e al posto del bottone Prenota.

### Barretta miele
Linea corta (80px per 4px) in Miele, solo sotto il titolo "Perché lo facciamo". Non si ripete nelle altre sezioni.

### Ape (signature)
Disegno SVG leggero ripreso dal logo, con caschetto arancio (#E07F3A, usato solo qui). Si posa sui titoli e non copre i testi. Sta ferma per chi ha chiesto meno animazioni. Niente 3D.

## Do's and Don'ts

### Do:
- **Do** scrivere in Inchiostro Notte (#111111) su ogni fondo miele: bottoni, filtri attivi, badge data.
- **Do** usare Miele Inchiostro (#8A6400) quando il miele deve essere testo su fondo chiaro (tranne i numeri del Decalogo).
- **Do** mettere le foto vere degli eventi CREA in primo piano: nell'hero, nella striscia "Dai nostri eventi" e nelle gallerie. Le card dell'archivio usano la locandina.
- **Do** mantenere ogni titolo entro due righe e il testo da leggere ad almeno 16px.
- **Do** dare a ogni schermata una sola azione principale, con un bottone pieno miele.
- **Do** rispettare `prefers-reduced-motion`: chi lo chiede vede il contenuto subito, senza dissolvenze né sollevamenti.
- **Do** rendere ogni elemento cliccabile un vero `button` o `a`, raggiungibile e attivabile da tastiera.
- **Do** mostrare sempre un'azione nell'hero, anche quando non ci sono eventi in programma.

### Don't:
- **Don't** usare testo bianco sul miele (#FFFFFF su #E3A500 è 2,2:1).
- **Don't** usare foto stock o immagini generiche (Unsplash, texture) al posto delle foto degli eventi CREA.
- **Don't** colorare le categorie con blu, arancio o viola.
- **Don't** usare emoji nell'interfaccia (✅, ❌, 🐝, 🔥 nei bottoni o nei messaggi del form).
- **Don't** costruire sezioni con righe di card identiche con un'icona in cima. Uniche eccezioni volute: gli esagoni del Decalogo, che resta una lista di frasi, e quelli di Comunità, Creatività e Condivisione.
- **Don't** usare grigi più chiari di #6B7280 su fondo bianco o carta.
- **Don't** mettere ombre colorate (glow miele) o sfumature su bottoni e card.
- **Don't** scrivere etichette sotto i 12px o frasi intere in maiuscolo spaziato.
