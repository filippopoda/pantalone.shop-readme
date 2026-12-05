# Pantalone Shop

E-commerce di abbigliamento vintage e second-hand, dove ogni capo è un **pezzo unico**.
Ho progettato e sviluppato il sito da solo, dalla UI/UX al database e ai pagamenti, per una start-up nata su Vinted che si sta spostando sul proprio sito.

## Demo

| Desktop | Mobile |
|:---:|:---:|
| <img src="docs/desktop.gif" alt="Demo desktop" width="560"> | <img src="docs/mobile.gif" alt="Demo mobile" width="230"> |
| [▶ Video completo desktop](LINK_VIDEO_DESKTOP) | [▶ Video completo mobile](LINK_VIDEO_MOBILE) |

## Funzionalità

**Catalogo**
- Ricerca per nome e filtro per categoria (accessori, camicie, giacche, jeans, scarpe…)
- Filtri per taglia, brand e condizione; ordinamento per ultimi arrivi e prezzo
- I pezzi venduti spariscono dal catalogo invece di restare in grigio
- Skeleton loading durante il caricamento delle pagine

**Scheda prodotto**
- Galleria immagini a scorrimento, condizione, brand, taglia e categoria
- Misure reali del capo in cm, perché una L anni '90 non è una L di oggi
- "Compra ora", che salta il carrello, o "Aggiungi al carrello", che lascia sulla scheda
- Pezzi correlati in fondo alla pagina

**Carrello e checkout**
- Gestione dei pezzi unici: il carrello non blocca il capo, che viene riservato solo quando inizia il pagamento e torna in vendita se il pagamento non arriva entro 30 minuti
- Se qualcuno arriva prima, un messaggio chiaro ("questo pezzo è appena stato venduto") al posto di un errore
- Pagamento dentro il sito con Stripe Payment Element: carta, Apple Pay, Google Pay, PayPal, Klarna, Satispay
- Indirizzi di spedizione salvati e riepilogo dell'ordine con numero leggibile (`FND-0001`)
- Email di conferma d'ordine e di spedizione con Resend

**Account utente**
- Registrazione con conferma email, recupero e cambio password
- Storico ordini con stato, corriere e codice di tracciamento
- Carrello salvato sull'account

**Conformità**
- Recesso online direttamente dall'ordine (art. 54-bis Codice del Consumo), con ricevuta via email
- Avviso UE armonizzato sulla garanzia legale al checkout e nella conferma d'ordine
- Pagine legali: termini di vendita, privacy, cookie, resi, spedizioni, contatti
- Solo cookie tecnici, quindi nessun banner da accettare

**Pannello admin**
- Caricamento e modifica dei pezzi da un'unica scheda, con foto trascinabili e ridimensionate nel browser prima dell'upload
- Gestione dei recessi: rimborso su Stripe con un pulsante e pezzo rimesso in vendita in automatico

**Design**
- Identità visiva da manifesto teatrale, ispirata al logo: inchiostro, carta e un solo rosso
- Pensato prima per mobile: barra di navigazione in basso con badge del carrello, categorie scorrevoli, barra d'acquisto fissa
- Tema chiaro e scuro
- SEO: sitemap, metadati e dati strutturati dei prodotti

## Tecnologie

| Area | Strumento |
|---|---|
| Frontend | Next.js 16 (App Router), React, TypeScript, Tailwind CSS v4 |
| Database e autenticazione | Supabase (PostgreSQL, Row Level Security, Storage) |
| Pagamenti | Stripe (Checkout Sessions + Payment Element, webhook) |
| Email | Resend |
| Hosting | Vercel (con Cron Jobs) |

## Dietro le quinte

- **Il pezzo lo assegna il database, non l'app:** la riserva è un update atomico dentro un trigger PostgreSQL, quindi due clienti non possono pagare lo stesso capo
- **Pagamenti verificati due volte:** il webhook segna un ordine come pagato solo se Stripe conferma l'incasso e l'importo coincide con quello dell'ordine
- **Nessuna riserva bloccata:** un job pianificato libera i pezzi dei pagamenti abbandonati, ma prima chiede a Stripe se il pagamento è ancora in corso
- **Prezzi solo dal server:** ogni importo viene ricalcolato dal database e gestito in centesimi, senza passare da numeri decimali

## Il mio ruolo

Ho curato l'intero progetto da solo:
- **UI/UX:** struttura delle pagine, identità visiva, versione mobile e tema scuro
- **Database:** modellazione di prodotti, ordini e utenti su Supabase, con policy di sicurezza e trigger
- **Pagamenti:** integrazione Stripe, riserva dei pezzi unici e rimborsi
- **Email:** conferma d'ordine, spedizione e ricevuta di recesso con Resend
