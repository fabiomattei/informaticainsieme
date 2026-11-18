---
title: 'Laravel: introduzione'
date: '2026-11-18T08:00:00+01:00'
author: Fabio Mattei
layout: page
---

## Cos'è Laravel

**Laravel** è un framework per lo sviluppo di applicazioni web, scritto in
linguaggio PHP. È nato nel 2011 ed è oggi il framework PHP più diffuso.
Prende ispirazione da Ruby on Rails e ne riprende due principi che
semplificano moltissimo la vita di chi programma:

* **Convention over Configuration** (convenzione sulla configurazione): se si
  seguono le convenzioni di Laravel (nomi di file, di cartelle, di classi...)
  serve scrivere pochissima configurazione, perché il framework "indovina" da
  solo come collegare le varie parti dell'applicazione.
* **DRY - Don't Repeat Yourself** (non ripeterti): ogni informazione deve
  essere definita una sola volta nel codice, evitando duplicazioni.

Laravel è un framework di tipo **MVC** (Model - View - Controller), un modo di
organizzare il codice che separa:

* il **Model**: i dati e la logica per accedervi (tipicamente collegato ad un
  database);
* la **View**: quello che l'utente vede, ovvero le pagine HTML;
* il **Controller**: la logica che riceve le richieste del browser, chiede i
  dati al model e sceglie quale view mostrare.

## Installazione

Per usare Laravel serve prima di tutto PHP installato sul proprio computer
(vedi la guida su [come installare PHP]({{ site.baseurl }}{% link _php/come-installare-php.md %}.html)),
insieme a **Composer**, il gestore di pacchetti di PHP: è l'equivalente di
`gem` e `bundle` nel mondo Ruby.

Una volta installato Composer, si installa l'installer di Laravel:

{% highlight bash %}
composer global require laravel/installer
{% endhighlight %}

Per verificare che l'installazione sia andata a buon fine:

{% highlight bash %}
laravel --version
{% endhighlight %}

## Creare la prima applicazione

Per creare un nuovo progetto si usa il comando `laravel new` seguito dal nome
che si vuole dare all'applicazione:

{% highlight bash %}
laravel new mio_blog
cd mio_blog
{% endhighlight %}

In alternativa, senza installare l'installer, si può usare direttamente
Composer:

{% highlight bash %}
composer create-project laravel/laravel mio_blog
{% endhighlight %}

Questo comando genera automaticamente tutte le cartelle e i file necessari
per far partire una applicazione web completa (li vedremo nel dettaglio nella
prossima pagina).

## Avviare il server

Laravel include un server web pensato per lo sviluppo, che si avvia con
**Artisan**, lo strumento a riga di comando del framework:

{% highlight bash %}
php artisan serve
{% endhighlight %}

A questo punto, aprendo il browser all'indirizzo
[http://localhost:8000](http://localhost:8000) si vedrà la pagina di
benvenuto di Laravel: l'applicazione è online e pronta per essere sviluppata.

## Cosa impareremo

In questo piccolo manuale vedremo passo dopo passo come costruire una
applicazione Laravel completa: la struttura delle cartelle, il routing, i
controller, le viste con Blade, i modelli con Eloquent, le migrazioni, le
relazioni tra tabelle, le validazioni e un CRUD (Create, Read, Update,
Delete) completo con i form. Proseguiremo poi con i messaggi flash, i seeder,
l'autenticazione, i test, il caricamento di file, le email, le code, le API
in JSON e la pubblicazione online.

Chi ha già letto il [manuale su Ruby on Rails]({{ site.baseurl }}{% link _ruby/rails-introduzione.md %}.html)
troverà moltissime somiglianze: le due guide seguono lo stesso percorso e
costruiscono la stessa applicazione, un piccolo blog con articoli e commenti.
