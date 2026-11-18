---
title: 'Laravel: job in background con le code'
date: '2026-11-18T08:16:00+01:00'
author: Fabio Mattei
layout: page
---

## Perché serve un job in background

Alcune operazioni (inviare una email, generare un file pesante, chiamare un
servizio esterno lento) possono richiedere diversi secondi. Se venissero
eseguite direttamente dentro un metodo del controller, l'utente resterebbe
con il browser bloccato in attesa fino al termine. Le **code** (*queue*) di
Laravel permettono di "mettere in coda" queste operazioni, chiamate
**job**, ed eseguirle in un secondo momento, lasciando l'applicazione
libera di rispondere subito.

## Generare un job

{% highlight bash %}
php artisan make:job InviaNotifica
{% endhighlight %}

{% highlight php %}
<?php
// app/Jobs/InviaNotifica.php
namespace App\Jobs;

use App\Mail\NuovoCommento;
use App\Models\Commento;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Support\Facades\Mail;

class InviaNotifica implements ShouldQueue
{
    use Queueable;

    public function __construct(public Commento $commento)
    {
    }

    public function handle(): void
    {
        Mail::to('autore@esempio.it')->send(new NuovoCommento($this->commento));
    }
}
{% endhighlight %}

Il metodo `handle` contiene il codice che verrà effettivamente eseguito. I
dati necessari si passano al costruttore: se si tratta di un model Eloquent,
nella coda viene salvato solo il suo `id`, e il record viene ricaricato dal
database al momento dell'esecuzione.

## Mettere in coda un job

{% highlight php %}
<?php
InviaNotifica::dispatch($commento);
{% endhighlight %}

* **dispatch**: accoda il job per l'esecuzione in background (è esattamente
  quello che fa `Mail::...->queue()` visto nella pagina precedente, che
  internamente usa proprio le code);
* **dispatchSync**: esegue il job subito, in modo sincrono (utile soprattutto
  nei test).

## I driver delle code

Chi si occupa di conservare i job in attesa è un **driver**, configurabile
nel file `.env`:

{% highlight bash %}
QUEUE_CONNECTION=database
{% endhighlight %}

* **sync**: in realtà non è una coda, esegue i job subito, nella stessa
  richiesta. Comodo per fare prove, ma l'utente torna ad aspettare;
* **database**: il driver predefinito nelle nuove applicazioni, salva i job
  in una tabella del database (`jobs`), così sopravvivono ai riavvii;
* **redis**, **sqs**: driver più veloci, pensati per applicazioni con molto
  traffico.

## Il worker

A differenza di quanto accade con l'adapter `:async` di Rails, i job
accodati non vengono eseguiti da soli: serve un processo separato, chiamato
**worker**, che resta in ascolto e li esegue uno dopo l'altro:

{% highlight bash %}
php artisan queue:work
{% endhighlight %}

In sviluppo basta lasciarlo aperto in un secondo terminale. In produzione
va tenuto sempre in esecuzione con uno strumento come **Supervisor**, che lo
fa ripartire automaticamente in caso di errore o riavvio del server. Se un
job fallisce, viene salvato nella tabella `failed_jobs` e lo si può
rieseguire con `php artisan queue:retry`.

## Job programmati nel tempo

Un job può anche essere accodato per essere eseguito non subito, ma dopo un
certo intervallo, o ad un orario preciso:

{% highlight php %}
<?php
InviaNotifica::dispatch($commento)->delay(now()->addMinutes(10));
InviaNotifica::dispatch($commento)->delay(now()->addDay()->setTime(12, 0));
{% endhighlight %}
