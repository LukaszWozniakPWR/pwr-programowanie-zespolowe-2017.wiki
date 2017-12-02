# Format odpowiedzi
Odpowiedzi są w formacie JSON. Polecenie składa się z typu odpowiedzi i właściwej odpowiedzi. 

Format odpowiedzi:

    {
        "type":     TYP_ODPOWIEDZI,
        "response": ODPOWIEDŹ
    }

Przykładowa odpowiedź:

    {
        "type": "SetNicknameResponse",
        "response": {
            "success": true
        }
    }


# Typy odpowiedzi

## `SetNicknameResponse`
Odpowiedź na ustawienie nazwy użytkownika

**Pola**

|nazwa          |typ                            |opis                                                 |
|---------------|-------------------------------|-----------------------------------------------------|
|`success`      |`boolean`                      |`true` jeśli się powiodło, `false` w przeciwnym razie|

## `PlayerList`
Lista [`Player`](#player)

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
