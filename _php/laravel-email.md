---
title: 'Laravel: inviare email'
date: '2026-11-18T08:15:00+01:00'
author: Fabio Mattei
layout: page
---

## Le classi Mailable

In Laravel ogni tipo di email che l'applicazione può inviare è descritto da
una classe chiamata **Mailable**: una classe che riceve i dati necessari e
indica oggetto, destinatario e view da usare per comporre il messaggio.
Il contenuto della email, invece, si scrive come una normale view Blade.

## Generare una Mailable

{% highlight bash %}
php artisan make:mail NuovoCommento
{% endhighlight %}

Questo comando crea il file `app/Mail/NuovoCommento.php`.

## La Mailable

{% highlight php %}
<?php
// app/Mail/NuovoCommento.php
namespace App\Mail;

use App\Models\Commento;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Mail\Mailables\Envelope;
use Illuminate\Queue\SerializesModels;

class NuovoCommento extends Mailable
{
    use Queueable, SerializesModels;

    public function __construct(public Commento $commento)
    {
    }

    public function envelope(): Envelope
    {
        return new Envelope(
            subject: 'Nuovo commento su "' . $this->commento->articolo->titolo . '"',
        );
    }

    public function content(): Content
    {
        return new Content(view: 'mail.nuovo-commento');
    }
}
{% endhighlight %}

* **envelope** descrive la "busta": oggetto, mittente, eventuali
  destinatari in copia;
* **content** indica quale view Blade usare per il corpo della email.

Tutte le proprietà pubbliche della classe (qui `$commento`, dichiarata
direttamente nel costruttore) sono automaticamente disponibili nella view.

## La view della email

{% highlight html %}
{% raw %}
{{-- resources/views/mail/nuovo-commento.blade.php --}}
<h1>Nuovo commento</h1>

<p>
  {{ $commento->testo }}
</p>

<p>
  <a href="{{ route('articoli.show', $commento->articolo) }}">Vai all'articolo</a>
</p>
{% endraw %}
{% endhighlight %}

Nelle email i link devono contenere l'indirizzo completo, comprensivo di
dominio: un link relativo non avrebbe senso all'interno di un client di
posta. In Laravel non serve fare niente di speciale, perché la funzione
`route()` genera già, per default, indirizzi completi (a partire dal valore
di `APP_URL` nel file `.env`).

## Spedire la email

Dal controller, tipicamente dopo aver salvato un nuovo commento:

{% highlight php %}
<?php
use App\Mail\NuovoCommento;
use Illuminate\Support\Facades\Mail;

public function store(Request $request, Articolo $articolo)
{
    $commento = $articolo->commenti()->create(
        $request->validate(['testo' => 'required'])
    );

    Mail::to('autore@esempio.it')->queue(new NuovoCommento($commento));

    return redirect()->route('articoli.show', $articolo)
        ->with('notice', 'Commento aggiunto');
}
{% endhighlight %}

* **queue**: mette l'invio in coda per essere eseguito in background (lo
  vedremo nella prossima pagina, dedicata alle code), senza far attendere
  l'utente;
* **send**: invia subito la email, bloccando la richiesta fino a quando
  l'invio non è completato (da evitare quasi sempre in produzione).

## Configurazione in sviluppo

In ambiente di sviluppo, per non inviare davvero email mentre si sta
programmando, Laravel è già configurato per **scrivere le email nel file di
log** (`storage/logs/laravel.log`) invece di spedirle:

{% highlight bash %}
# .env
MAIL_MAILER=log
{% endhighlight %}

Per vedere le email in modo più comodo, come apparirebbero in un client di
posta, si può usare **Mailpit**: un finto server di posta che raccoglie
tutti i messaggi e li mostra in una pagina web.

Per controllare velocemente come appare una email senza inviarla, si può
anche restituire la Mailable direttamente da una rotta: Laravel la
disegnerà nel browser.

{% highlight php %}
<?php
Route::get('/anteprima-email', function () {
    return new App\Mail\NuovoCommento(App\Models\Commento::first());
});
{% endhighlight %}

In produzione, invece, si configura un vero servizio SMTP (o un servizio
come Mailgun, Postmark, Amazon SES...) impostando le variabili `MAIL_...`
nel file `.env`.
