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
        "response": true
    }

# Typy odpowiedzi

## `boolean`
Odpowiedź typu boolean. Przyjmuje wartości `true` lub `false`.

## `SetNicknameResponse`
Alias [`boolean`](#boolean)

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
