---
title: 'Laravel: relazioni tra modelli'
date: '2026-11-18T08:07:00+01:00'
author: Fabio Mattei
layout: page
---

## Perché servono le relazioni

Quasi nessuna applicazione reale ha una sola tabella isolata: un blog ha
articoli **e** commenti, un negozio ha prodotti **e** ordini. Eloquent
mette a disposizione dei metodi che descrivono le relazioni tra le tabelle
in modo dichiarativo, senza dover scrivere query SQL con `JOIN` a mano.

## belongsTo e hasMany

Il caso più comune è la relazione **uno-a-molti**: un articolo ha molti
commenti, ma ogni commento appartiene ad un solo articolo.

Prima si genera il model del commento con la sua migrazione:

{% highlight bash %}
php artisan make:model Commento -m
{% endhighlight %}

{% highlight php %}
<?php
Schema::create('commenti', function (Blueprint $table) {
    $table->id();
    $table->text('testo');
    $table->foreignId('articolo_id')->constrained('articoli');
    $table->timestamps();
});
{% endhighlight %}

Il metodo `foreignId` crea la colonna `articolo_id` nella tabella
`commenti`, e `constrained('articoli')` aggiunge la **chiave esterna** verso
la tabella `articoli`.

{% highlight bash %}
php artisan migrate
{% endhighlight %}

Poi si dichiarano le relazioni nei due model, sotto forma di metodi:

{% highlight php %}
<?php
// app/Models/Articolo.php
use Illuminate\Database\Eloquent\Relations\HasMany;

class Articolo extends Model
{
    protected $table = 'articoli';

    public function commenti(): HasMany
    {
        return $this->hasMany(Commento::class);
    }
}
{% endhighlight %}

{% highlight php %}
<?php
// app/Models/Commento.php
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Commento extends Model
{
    protected $table = 'commenti';

    protected $fillable = ['testo'];

    public function articolo(): BelongsTo
    {
        return $this->belongsTo(Articolo::class);
    }
}
{% endhighlight %}

## Usare la relazione

Una volta dichiarata, la relazione mette a disposizione dei metodi molto
comodi:

{% highlight php %}
<?php
$articolo = Articolo::find(1);

// leggere tutti i commenti di un articolo (senza parentesi!)
$articolo->commenti;

// creare un nuovo commento già collegato all'articolo (con le parentesi)
$articolo->commenti()->create(['testo' => "Bell'articolo!"]);

// risalire dal commento all'articolo
$commento = Commento::first();
$commento->articolo->titolo;
{% endhighlight %}

Attenzione alla differenza, tipica di Laravel:

* `$articolo->commenti` (come se fosse una proprietà) esegue la query e
  restituisce la collezione dei commenti;
* `$articolo->commenti()` (come metodo) restituisce la relazione stessa, su
  cui si possono aggiungere condizioni o creare nuovi record:
  `$articolo->commenti()->latest()->get()`.

## hasOne

Simile a `hasMany`, ma per una relazione **uno-a-uno**. Ad esempio, ogni
utente ha un solo profilo:

{% highlight php %}
<?php
class User extends Authenticatable
{
    public function profilo(): HasOne
    {
        return $this->hasOne(Profilo::class);
    }
}

class Profilo extends Model
{
    protected $table = 'profili';

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
{% endhighlight %}

## belongsToMany — relazioni molti-a-molti

Quando due tabelle sono collegate da una relazione **molti-a-molti** (ad
esempio articoli e tag: un articolo può avere più tag, e un tag può essere
usato in più articoli) serve una terza tabella "ponte", chiamata in Laravel
**tabella pivot**. Per convenzione si chiama con i nomi dei due model al
singolare, in ordine alfabetico: `articolo_tag`.

{% highlight php %}
<?php
Schema::create('articolo_tag', function (Blueprint $table) {
    $table->foreignId('articolo_id')->constrained('articoli');
    $table->foreignId('tag_id')->constrained('tags');
    $table->primary(['articolo_id', 'tag_id']);
});
{% endhighlight %}

A differenza di Rails, non serve un model per la tabella ponte: basta
dichiarare `belongsToMany` da entrambe le parti.

{% highlight php %}
<?php
class Articolo extends Model
{
    public function tags(): BelongsToMany
    {
        return $this->belongsToMany(Tag::class);
    }
}

class Tag extends Model
{
    public function articoli(): BelongsToMany
    {
        return $this->belongsToMany(Articolo::class);
    }
}
{% endhighlight %}

{% highlight php %}
<?php
$articolo->tags()->attach($tag->id);    // collega un tag
$articolo->tags()->detach($tag->id);    // scollega un tag
$articolo->tags()->sync([1, 2, 3]);     // lascia collegati solo questi tag
{% endhighlight %}

## Cancellare a cascata

Quando si cancella un articolo, è opportuno decidere cosa succede ai
commenti collegati. In Laravel questo si decide di solito direttamente nella
migrazione, sulla chiave esterna: con `cascadeOnDelete()` il database stesso
cancellerà automaticamente tutti i commenti dell'articolo, evitando dati
"orfani":

{% highlight php %}
<?php
$table->foreignId('articolo_id')->constrained('articoli')->cascadeOnDelete();
{% endhighlight %}
