---
title: 'Laravel: migrazioni e database'
date: '2026-11-18T08:06:00+01:00'
author: Fabio Mattei
layout: page
---

## Cosa sono le migrazioni

Le **migrazioni** sono il modo in cui Laravel gestisce le modifiche alla
struttura del database (creare tabelle, aggiungere colonne, eccetera) in
modo ordinato e tracciabile nel tempo, un po' come fa git con il codice
sorgente. Ogni migrazione è un file PHP con un nome che inizia con data e
ora, salvato in `database/migrations/`.

## Configurare il database

I dati di connessione si trovano nel file `.env`. Per iniziare, la scelta
più semplice è **SQLite**, che salva tutto il database in un unico file
(`database/database.sqlite`) e non richiede di installare nessun server:

{% highlight bash %}
DB_CONNECTION=sqlite
{% endhighlight %}

Per usare MySQL, invece:

{% highlight bash %}
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=mio_blog
DB_USERNAME=root
DB_PASSWORD=
{% endhighlight %}

## Generare un model con la sua migrazione

Il modo più comodo per iniziare è generare model e migrazione insieme, con
l'opzione `-m`:

{% highlight bash %}
php artisan make:model Articolo -m
{% endhighlight %}

Questo comando crea sia il file `app/Models/Articolo.php` sia una
migrazione in `database/migrations/`. A differenza di Rails le colonne non
si indicano da riga di comando, ma si scrivono nel file della migrazione
(ricordandosi di correggere il nome della tabella, che Laravel avrà
calcolato in inglese come `articolos`):

{% highlight php %}
<?php
// database/migrations/2026_11_18_080600_create_articoli_table.php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('articoli', function (Blueprint $table) {
            $table->id();
            $table->string('titolo');
            $table->text('testo');
            $table->boolean('pubblicato')->default(false);
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('articoli');
    }
};
{% endhighlight %}

* `$table->id()` crea la chiave primaria `id`, auto-incrementale;
* `$table->timestamps()` aggiunge due colonne, `created_at` e `updated_at`,
  gestite in automatico da Eloquent.

Ogni migrazione ha due metodi: **up**, che applica la modifica, e **down**,
che la annulla. In Rails spesso basta il solo metodo `change`; in Laravel
il metodo `down` va scritto a mano.

## Eseguire le migrazioni

Scrivere una migrazione non modifica ancora il database: per applicarla
davvero serve il comando:

{% highlight bash %}
php artisan migrate
{% endhighlight %}

Laravel tiene traccia di quali migrazioni sono già state eseguite (in una
tabella chiamata `migrations`), così anche se si esegue il comando più volte
non verranno applicate due volte le stesse modifiche. Per vedere lo stato
di ogni migrazione:

{% highlight bash %}
php artisan migrate:status
{% endhighlight %}

## Aggiungere una colonna in un secondo momento

Se il database esiste già e serve aggiungere una nuova colonna, si genera
una nuova migrazione dedicata, indicando su quale tabella lavorare:

{% highlight bash %}
php artisan make:migration aggiungi_autore_ad_articoli --table=articoli
{% endhighlight %}

{% highlight php %}
<?php
return new class extends Migration
{
    public function up(): void
    {
        Schema::table('articoli', function (Blueprint $table) {
            $table->string('autore')->nullable();
        });
    }

    public function down(): void
    {
        Schema::table('articoli', function (Blueprint $table) {
            $table->dropColumn('autore');
        });
    }
};
{% endhighlight %}

Da notare `Schema::table` (modifica una tabella esistente) al posto di
`Schema::create` (crea una nuova tabella). E poi, come sempre:

{% highlight bash %}
php artisan migrate
{% endhighlight %}

## Annullare una migrazione

Se ci si accorge di un errore nell'ultima migrazione eseguita, la si può
annullare (Laravel eseguirà il suo metodo `down`) con:

{% highlight bash %}
php artisan migrate:rollback
{% endhighlight %}

A questo punto si può correggere il file della migrazione e rieseguire
`php artisan migrate`.

Durante lo sviluppo è utile anche `php artisan migrate:fresh`, che
**cancella tutte le tabelle** e riesegue da capo tutte le migrazioni: da
non usare mai su un database con dati veri!
