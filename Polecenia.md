# Format poleceń
Polecenia są w formacie JSON. Polecenie składa się z nazwy polecenia, unikalnego dla połączenia id polecenia i argumentów polecenia. 

Format polecenia:

    {
        "command":  NAZWA_POLECENIA,
        "id":       UNIKALNE_ID_POLECENIA,
        "args":     ARGUMENTY_POLECENIA
    }

Przykładowe polecenie:

    {
        "command": "put_card",
        "id": 123,
        "args": {
                "card_id": 123456,
                "row": 1
         }
    }

# Lista poleceń

## `set_nickname`
Ustawia nazwę użytkownika

**Argumenty**

|nazwa          |typ     |opis                                       |
|---------------|--------|-------------------------------------------|
|`nickname`     |`string`|nazwa użytkownika                          |

**Odpowiedź:** [`BooleanResponse`](Odpowiedzi#booleanresponse)

`true` - jeśli się powiodło, `false` - w przeciwnym razie

## `get_players`
Pobiera listę graczy

**Argumenty**
Brak

**Odpowiedź:** Lista [`Players`](Odpowiedzi#player)

## `put_card`
Wykłada kartę na stół

**Argumenty**

|nazwa          |typ    |opis                                       |
|---------------|-------|-------------------------------------------|
|`card_id`      |`int`  |unikalne id karty                          |
|`row`          |`int`  |numer rzędu do którego kładzie się kartę   |

**Odpowiedź:** [`PutCardResponse`](Odpowiedzi#putcardresponse)
