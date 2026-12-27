# HTTP proxy server Teletextu ČT nejen pro tlačítkové telefony

## Specifikace

Program je webový server napsaný v jazyce Python, který transformuje moderní webový obsah teletextu České televize do podoby, kterou zvládnou i technicky omezené tlačítkové telefony.
Server načítá data z webového a HbbTV API České televize a kešuje je u sebe. S nimi pak vygeneruje dokument vhodného formátu.

## Podporované typy souborů

Server automaticky detekuje a vybere typ souboru vhodný pro klientské zařízení.
Detekci můžete vypnout zadáním formátu souboru v URL tak,
že na konec URL cesty přidáte příponu tohoto formátu.

|  Formát  | URL přípona |
|----------|------------|
|   HTML   |   `.html`  |
|   WML    |   `.wml`   |
|   Text   |   `.txt`   |

## Spuštění serveru

**Python** 3.9+ je potřeba pro spuštění serveru.

1. Naklonujte tento repozitář nebo si jej stáhněte jako zip archiv a rozbalte
2. V terminálu spusťte příkaz `python server.py [port]`

Pokud je Python nastavený pro otevírání souborů `.py`, pak lze program spustit také dvojklikem na soubor `server.py`.

Program se doptá na číslo portu, pokud jej nedostane jako parametr z příkazové řádky.

Server bude čekat na připojení na adrese ve tvaru: http://adresa_pc:zvolene_cislo_portu/

**Ukončení**: program lze kdykoli ukončit zavřením konzolového okna nebo pomocí `Ctrl+C`.

## Dokumentace

* [Uživatelská dokumentace](docs/user.md)
* [Programmer documentation](docs/programmer.md)
