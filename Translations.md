Translations table must look like this

```
Schema::create('sc_plan_translations', function (Blueprint $table) {
    $table->increments('count');
    $table->datetime('created_at')->default(DB::raw('CURRENT_TIMESTAMP'));
    $table->datetime('updated_at')->default(DB::raw('CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP'));

    $table->uuid('record_id')->index();
    $table->string('language_code', 2)->index();

    // your fields
    $table->text('description')->nullable();
    ...
    ...
    // end of your fields

    $table->unique(['record_id', 'language_code']);

    $table->foreign('record_id')->references('id')->on('sc_plans')->onUpdate('CASCADE')->onDelete('CASCADE');
    $table->foreign('language_code')->references('iso_639_1')->on('hc_languages');
});
```