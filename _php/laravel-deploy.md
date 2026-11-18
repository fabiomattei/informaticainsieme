---
title: 'Laravel: mettere online la applicazione (deploy)'
date: '2026-11-18T08:18:00+01:00'
author: Fabio Mattei
layout: page
---

## Sviluppo vs produzione

Finora abbiamo sempre lavorato in ambiente di **sviluppo**, con il server
avviato da `php artisan serve`: comodo durante la scrittura del codice
(mostra errori dettagliati, non usa cache...) ma non adatto a ricevere visite
reali. Per pubblicare l'applicazione online serve prepararla per l'ambiente
di **produzione**, più veloce, sicuro e stabile in esercizio.

## Il file .env in produzione

Password del database, chiavi API di servizi esterni e altre informazioni
sensibili non vanno mai scritte direttamente nel codice (che finisce
tipicamente su un repository git, magari pubblico). In Laravel tutte queste
informazioni stanno nel file `.env`, che **non va mai messo su git** e va
creato direttamente sul server di produzione:

{% highlight bash %}
APP_ENV=production
APP_DEBUG=false
APP_URL=https://www.mio-blog.it
APP_KEY=base64:...
{% endhighlight %}

* **APP_DEBUG=false** è fondamentale: con il valore `true`, in caso di
  errore Laravel mostrerebbe a chiunque pagine con dettagli del codice e
  della configurazione;
* **APP_KEY** è la chiave usata per cifrare sessioni e cookie. Si genera
  con `php artisan key:generate` e va tenuta segreta.

## Installare le dipendenze e ottimizzare

Sul server si installano le librerie senza quelle usate solo per lo
sviluppo (come PHPUnit):

{% highlight bash %}
composer install --no-dev --optimize-autoloader
{% endhighlight %}

Poi si chiede a Laravel di preparare delle versioni già pronte (*cache*)
della configurazione, delle rotte e delle viste, così da non doverle
rileggere ad ogni richiesta:

{% highlight bash %}
php artisan optimize
{% endhighlight %}

## Compilare gli asset

I fogli di stile e i file JavaScript, in produzione, vengono uniti,
minificati e "impacchettati" con un nome che include un codice univoco
(utile per la cache del browser). In Laravel se ne occupa **Vite**:

{% highlight bash %}
npm install
npm run build
{% endhighlight %}

Nella maggior parte delle piattaforme di hosting questo passaggio avviene
automaticamente durante il deploy, senza doverlo lanciare a mano.

## Il database in produzione

I dati di connessione al database di produzione si scrivono nel file
`.env` del server:

{% highlight bash %}
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=mio_blog
DB_USERNAME=mio_blog
DB_PASSWORD=una-password-robusta
{% endhighlight %}

Al primo avvio in produzione (e ogni volta che si aggiungono nuove
migrazioni) va eseguito:

{% highlight bash %}
php artisan migrate --force
{% endhighlight %}

L'opzione `--force` serve perché, in produzione, Laravel chiede conferma
prima di modificare il database: così il comando può essere eseguito anche
da uno script automatico.

## Dove pubblicare l'applicazione

Esistono diverse strade per mettere online una applicazione Laravel, dalla
più semplice alla più flessibile:

* **piattaforme "a consegna" (PaaS)**, come **Laravel Cloud** (il servizio
  ufficiale) o Render: basta collegare il repository git, la piattaforma si
  occupa di build, database, code e certificati HTTPS;
* **Laravel Forge**, un servizio ufficiale che configura e gestisce al
  posto nostro un proprio server (anche un semplice VPS), con deploy
  automatici ad ogni `git push`;
* **server tradizionale**, configurando a mano un server web come Nginx con
  **PHP-FPM**, impostando come cartella principale del sito la cartella
  `public/` del progetto: la strada più flessibile ma anche quella che
  richiede più conoscenze di amministrazione di sistema (compreso
  Supervisor per il worker delle code).

Un vantaggio di PHP rispetto a Ruby è che quasi tutti gli hosting, anche
quelli condivisi più economici, lo supportano già: in molti casi basta
caricare i file e puntare il dominio sulla cartella `public/`. Per i primi
progetti personali, però, una piattaforma PaaS rimane la scelta più
semplice per vedere online, in pochi minuti, la propria applicazione.
