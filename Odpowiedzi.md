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

## `BooleanResponse`

**Pola**

|nazwa          |typ                            |opis                                                 |
|---------------|-------------------------------|-----------------------------------------------------|
|`success`      |`boolean`                      |`true` jeśli się powiodło, `false` w przeciwnym razie|

## `SetNicknameResponse`
**Alias** [`BooleanResponse`](#booleanresponse) 

Odpowiedź na ustawienie nazwy użytkownika. 

## `RequestGameResponse`
Odpowiedź na prośbę o zagarnie partii. 

**Pola**

|nazwa          |typ                            |opis                                                 |
|---------------|-------------------------------|-----------------------------------------------------|
|`success`      |`boolean`                      |`true` jeśli się powiodło, `false` w przeciwnym razie|
|`nickname`     |`string`                       |nazwa gracza do którego wysłano prośbę               |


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
