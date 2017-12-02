# Format odpowiedzi
Odpowiedzi są w formacie JSON. Polecenie składa się z id polecenia na które wysyłana jest odpowiedź i właściwej odpowiedzi. 

Format odpowiedzi:

    {
        "id":       UNIKALNE_ID_POLECENIA,
        "response": ODPOWIEDŹ
    }

Przykładowa odpowiedź:

    {
        "id": 123,
        "response": {
            "status": "success"
         }
    }

# Typy odpowiedzi

## `Player`
Gracz

**Pola**

|nazwa          |typ                            |opis                                       |
|---------------|-------------------------------|-------------------------------------------|
|`name`         |`string`                       |unikalna nazwa gracza                      |
|`state`        |[`PlayerState`](#playerstate)  |status gracza                              |

## `PlayerState`
**(typ wyliczeniowy)**

Stan gracza.

**Wartości**

|nazwa      |opis               |
|-----------|-------------------|
|FREE       |wolny              |
|PLAYING    |w trakcie gry      |
