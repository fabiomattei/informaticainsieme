---
title: 'Laravel: caricare file con Storage'
date: '2026-11-18T08:14:00+01:00'
author: Fabio Mattei
layout: page
---

## Il file system di Laravel

Laravel offre un sistema integrato per gestire il caricamento di file
(immagini, PDF, allegati...) senza dover scrivere a mano la gestione dei
percorsi sul disco o su un servizio cloud. Il cuore di questo sistema è la
classe **Storage**, che lavora con dei **dischi**: spazi di archiviazione
con un nome, configurati nel file `config/filesystems.php`.

* il disco **local** salva i file in `storage/app/private`, non
  raggiungibili dal browser;
* il disco **public** salva i file in `storage/app/public`, pensati per
  essere visibili a tutti (ad esempio le immagini di copertina).

## Rendere visibile il disco public

Come visto nella pagina sulla struttura, il browser può raggiungere solo la
cartella `public/`. Per rendere visibili i file del disco `public` si crea
un collegamento simbolico, una volta sola:

{% highlight bash %}
php artisan storage:link
{% endhighlight %}

## Collegare un file ad un model

A differenza di ActiveStorage in Rails, che usa tabelle di appoggio
dedicate, in Laravel la soluzione più semplice è salvare nel model il
**percorso** del file caricato, in una normale colonna:

{% highlight bash %}
php artisan make:migration aggiungi_copertina_ad_articoli --table=articoli
{% endhighlight %}

{% highlight php %}
<?php
Schema::table('articoli', function (Blueprint $table) {
    $table->string('copertina')->nullable();
});
{% endhighlight %}

Ricordarsi poi di aggiungere `'copertina'` all'array `$fillable` del model.

Se invece un record può avere più file collegati (ad esempio più foto in una
galleria), si crea una tabella separata (ad esempio `immagini`, con le
colonne `articolo_id` e `percorso`) e una relazione `hasMany`, come visto
nella pagina sulle relazioni.

## Il campo file nel form

{% highlight html %}
{% raw %}
<form method="POST" action="{{ route('articoli.store') }}" enctype="multipart/form-data">
  @csrf

  <label for="titolo">Titolo</label>
  <input type="text" id="titolo" name="titolo">

  <label for="copertina">Copertina</label>
  <input type="file" id="copertina" name="copertina">

  <button type="submit">Salva</button>
</form>
{% endraw %}
{% endhighlight %}

Perché il file venga effettivamente inviato al server, il form deve avere
l'attributo `enctype="multipart/form-data"`: senza di esso il browser
invierebbe solo il nome del file, e non il suo contenuto.

## Salvare il file nel controller

{% highlight php %}
<?php
public function store(Request $request)
{
    $dati = $request->validate([
        'titolo'    => 'required',
        'testo'     => 'required',
        'copertina' => 'nullable|image|max:2048',   // immagine, al massimo 2 MB
    ]);

    if ($request->hasFile('copertina')) {
        $dati['copertina'] = $request->file('copertina')->store('copertine', 'public');
    }

    $articolo = Articolo::create($dati);

    return redirect()->route('articoli.show', $articolo);
}
{% endhighlight %}

Il metodo `store('copertine', 'public')` salva il file nella cartella
`copertine` del disco `public`, gli assegna un nome univoco (così due file
con lo stesso nome non si sovrascrivono) e restituisce il percorso, che
salviamo nel database.

Le regole di validazione `image` e `max` sono molto importanti: senza di
esse un utente potrebbe caricare qualunque tipo di file, di qualunque
dimensione.

## Mostrare il file caricato

{% highlight html %}
{% raw %}
@if ($articolo->copertina)
  <img src="{{ Storage::url($articolo->copertina) }}" alt="Copertina">
@endif
{% endraw %}
{% endhighlight %}

Il controllo con `@if` evita errori quando un articolo non ha ancora una
copertina. `Storage::url` trasforma il percorso salvato nel database in un
indirizzo raggiungibile dal browser.

## Dove vengono salvati i file

Per default, in sviluppo, i file vengono salvati sul disco locale. Il file
`config/filesystems.php` permette di collegare, in produzione, un servizio
cloud come Amazon S3 o compatibili, cambiando solo la configurazione nel
file `.env` e senza dover riscrivere il codice dell'applicazione: basta
usare il nome del disco (ad esempio `'s3'` al posto di `'public'`). Un
ottimo esempio del principio "Convention over Configuration" applicato
anche all'archiviazione dei file.
