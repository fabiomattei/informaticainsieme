---
title: 'Laravel: struttura di un progetto'
date: '2026-11-18T08:01:00+01:00'
author: Fabio Mattei
layout: page
---

## Le cartelle generate da laravel new

Quando si crea una nuova applicazione con `laravel new`, Laravel genera una
struttura di cartelle molto precisa. Seguirla è importante perché è proprio
grazie a questa organizzazione che il framework riesce a trovare
automaticamente model, view e controller senza bisogno di configurazione
manuale (il principio "Convention over Configuration" visto nella pagina
precedente).

{% highlight text %}
mio_blog/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   ├── Models/
│   └── Providers/
├── bootstrap/
├── config/
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
├── public/
│   └── index.php
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
├── routes/
│   ├── web.php
│   └── console.php
├── storage/
├── tests/
├── vendor/
├── .env
├── artisan
├── composer.json
└── composer.lock
{% endhighlight %}

## La cartella app/

Contiene la logica della propria applicazione:

* **app/Models/**: le classi che rappresentano i dati (tipicamente collegate
  alle tabelle del database tramite Eloquent);
* **app/Http/Controllers/**: le classi che gestiscono le richieste HTTP;
* **app/Providers/**: classi che configurano i servizi dell'applicazione
  all'avvio.

A differenza di Rails, le viste **non** stanno dentro `app/`, ma in
`resources/views/`: sono template HTML con estensione `.blade.php`.
Accanto ad esse, in `resources/css/` e `resources/js/`, si trovano fogli di
stile e file JavaScript.

## La cartella routes/

Contiene le rotte, cioè quali indirizzi web corrispondono a quali controller:

* **routes/web.php**: le rotte delle pagine web (lo vedremo in dettaglio
  nella prossima pagina);
* **routes/console.php**: comandi personalizzati da riga di comando e
  operazioni pianificate.

## La cartella config/ e il file .env

La cartella `config/` contiene i file di configurazione dell'applicazione
(database, email, code, file...). La maggior parte dei valori però non è
scritta direttamente lì, ma letta dal file **.env**, posto nella cartella
principale:

{% highlight bash %}
APP_NAME="Il mio blog"
APP_ENV=local
APP_DEBUG=true

DB_CONNECTION=sqlite
{% endhighlight %}

Il file `.env` cambia da computer a computer (sviluppo, produzione...) e
contiene informazioni riservate: per questo **non va mai messo su git**
(è già escluso nel `.gitignore` di default).

## La cartella database/

Contiene tutto quello che riguarda il database:

* **database/migrations/**: le migrazioni, cioè i file che descrivono passo
  dopo passo come è cambiata la struttura del database nel tempo;
* **database/seeders/**: i dati di partenza da inserire nel database;
* **database/factories/**: "fabbriche" di dati finti, usate soprattutto nei
  test.

## La cartella public/

È l'unica cartella che il server web deve rendere visibile all'esterno. Il
file `public/index.php` è il punto di ingresso unico: **ogni** richiesta
passa da lì, e da lì Laravel decide quale controller chiamare.

## composer.json

Il file `composer.json` elenca tutte le librerie PHP usate dal progetto
(installate nella cartella `vendor/`). Dopo averlo modificato si esegue:

{% highlight bash %}
composer install
{% endhighlight %}

per installare o aggiornare le librerie elencate.

## php artisan: il comando principale

Quasi tutte le operazioni su un progetto Laravel passano dal comando
`php artisan`. Alcuni esempi utili fin da subito:

{% highlight bash %}
php artisan serve        # avvia il server di sviluppo
php artisan tinker       # apre una console interattiva collegata all'applicazione
php artisan route:list   # elenca tutte le rotte definite
php artisan make:...     # genera codice (controller, model, migrazioni...)
php artisan list         # elenca tutti i comandi disponibili
{% endhighlight %}
