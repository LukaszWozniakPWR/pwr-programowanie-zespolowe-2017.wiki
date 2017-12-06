# Format odpowiedzi
Odpowiedzi są w formacie JSON. Polecenie składa się z typu odpowiedzi i właściwej odpowiedzi. 

Format odpowiedzi:

    {
        "type":         TYP_ODPOWIEDZI,
        TYP_ODPOWIEDZI: ODPOWIEDŹ
    }

Przykładowa odpowiedź:

    {
        "type": "SetNicknameResponse",
        "SetNicknameResponse": {
            "success": true
        }
    }


# Typy odpowiedzi

## `Ping`
Serwer wysyła `ping` aby sprawdzić czy klient jest podłączony. Klient musi odpowiedzieć na to żądanie (zalecane [`Pong`](Polecenia#pong)). 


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

## `RequestGame`
Prośba o zagarnie partii. 

**Pola**

|nazwa          |typ                            |opis                                                 |
|---------------|-------------------------------|-----------------------------------------------------|
|`nickname`     |`string`                       |nazwa gracza, który wysłał prośbę                    |

## `PlayerList`
Lista graczy

**Pola**

|nazwa          |typ                            |opis                                                 |
|---------------|-------------------------------|-----------------------------------------------------|
|`players`      |[`Player[]`](#player)          |Lista graczy                                         |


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
