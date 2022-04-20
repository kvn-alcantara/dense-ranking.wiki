> A definição das posições no ranking acontece sempre que um novo score é cadastrado.

Primeiro checamos se existe algum score naquele jogo com o valor maior ou igual ao novo score a ser inserido:
```php
$existingScore = Score::where('game_id', $event->score->game_id)
                      ->where('value', '>=', $event->score->value)
                      ->orderBy('value')
                      ->first();
```

Se não existir, simplesmente atribuímos a posição 1 ao novo score e abaixamos a posição no ranking dos scores de menor valor:
```php
if (is_null($existingScore)) {
   $event->score->position = 1;

   Score::where('game_id', $event->score->game_id)
        ->where('value', '<', $event->score->value)
        ->increment('position');
}
```

Se existir e for igual, atribuímos a mesma posição do score existente ao novo:
> Mesmo sendo de igual valor, o novo score será exibido abaixo do existente, pois foi inserido posteriormente.
```php
if ($existingScore->value == $event->score->value) {
    $event->score->position = $existingScore->position;
}
```

Se existir e for maior, atribuímos a posição do score existente + 1 ao novo score e abaixamos a posição no ranking dos scores de menor valor:
```php
if ($existingScore->value > $event->score->value) {
    $event->score->position = $existingScore->position + 1;

    Score::where('game_id', $event->score->game_id)
         ->where('value', '<', $event->score->value)
         ->increment('position');
}
```