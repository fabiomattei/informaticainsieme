---
title: 'Laravel: popolare il database con i seeder'
date: '2026-11-18T08:11:00+01:00'
author: Fabio Mattei
layout: page
---

## A cosa servono i seeder

Durante lo sviluppo è scomodo dover creare a mano, ogni volta, degli
articoli di prova da Tinker per poter vedere qualcosa nell'applicazione.
Laravel offre delle classi dedicate, i **seeder**, pensate apposta per
descrivere dei dati di partenza in modo ripetibile. Si trovano nella
cartella `database/seeders/`, e il punto di partenza è il file
`DatabaseSeeder.php`.

## Scrivere i seeder

{% highlight php %}
<?php
// database/seeders/DatabaseSeeder.php
namespace Database\Seeders;

use App\Models\Articolo;
use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        Articolo::create([
            'titolo' => 'Benvenuti nel blog',
            'testo'  => 'Questo è il primo articolo di esempio.',
        ]);

        Articolo::create([
            'titolo' => 'Come funzionano le migrazioni',
            'testo'  => 'In questo articolo parliamo di Eloquent...',
        ]);
    }
}
{% endhighlight %}

Per eseguire il seeder e popolare il database:

{% highlight bash %}
php artisan db:seed
{% endhighlight %}

## Evitare duplicati: firstOrCreate

Il problema di `create` è che, eseguendo il comando più volte, si finirebbe
per creare gli stessi articoli più volte. Per rendere i seeder
**idempotenti** (eseguibili più volte senza effetti indesiderati) si usa
`firstOrCreate`, che crea il record solo se non ne esiste già uno con quei
valori:

{% highlight php %}
<?php
Articolo::firstOrCreate(
    ['titolo' => 'Benvenuti nel blog'],                        // come cercarlo
    ['testo' => 'Questo è il primo articolo di esempio.']      // valori aggiuntivi, usati solo se va creato
);
{% endhighlight %}

## Seeder più complessi, con relazioni

Ricordando le relazioni viste in precedenza, si possono generare anche dati
collegati tra loro:

{% highlight php %}
<?php
$articolo = Articolo::firstOrCreate(
    ['titolo' => 'Benvenuti nel blog'],
    ['testo' => 'Primo post!']
);

$articolo->commenti()->firstOrCreate(['testo' => 'Complimenti per il blog!']);
$articolo->commenti()->firstOrCreate(['testo' => 'Molto interessante.']);
{% endhighlight %}

## Tanti dati finti con le factory

Quando servono molti dati di prova (ad esempio cinquanta articoli per
provare la paginazione) scriverli uno per uno è scomodo. Le **factory**
descrivono come generare un record con dati inventati:

{% highlight bash %}
php artisan make:factory ArticoloFactory
{% endhighlight %}

{% highlight php %}
<?php
// database/factories/ArticoloFactory.php
public function definition(): array
{
    return [
        'titolo' => fake()->sentence(),
        'testo'  => fake()->paragraphs(3, true),
    ];
}
{% endhighlight %}

Perché il model possa usarla, deve includere il trait `HasFactory`:

{% highlight php %}
<?php
use Illuminate\Database\Eloquent\Factories\HasFactory;

class Articolo extends Model
{
    use HasFactory;
    // ...
}
{% endhighlight %}

A questo punto, nel seeder:

{% highlight php %}
<?php
Articolo::factory()->count(50)->create();
{% endhighlight %}

Le factory torneranno molto utili anche nella pagina dedicata ai test.

## Ricreare il database da zero

Durante lo sviluppo è comodo, ogni tanto, ripartire da un database pulito e
ripopolato con i seeder. Questo comando cancella tutte le tabelle, riesegue
tutte le migrazioni e infine esegue i seeder:

{% highlight bash %}
php artisan migrate:fresh --seed
{% endhighlight %}
