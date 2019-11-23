Welcome to the zeton wiki!
- piszemy commity po angielsku 


Konwencja nazewnictwa branchy:
* zaczynamy od nr issue. Pomijając wyraz iss np. **39/user_registration**

* Fajnie jest też mieć konwencję nazywania branchy, dla przykładu nowa funkcjonalność jest poprzedzana `feature `a poprawka `hotfix`. Wtedy, dla przykładu jak ktoś zrobi poprawkę to nazwie sobie brancha `hotfix/fix_migrations` i CI odpali jedynie testy a jak będzie pracował nad nową funkcjonalnością to nazwie brancha `feature/new_view` i CI automatycznie po każdym komicie będzie deployować apkę na osobisty adres komitującego, np. zeton-leszekm.heroku.com.


***
### Procedura wprowadzania Bugs:

1. Bugs wprowadzamy jako issues i dodajemy label `bug`
2. Następnie wchodzimy na zakładkę `Projects` i dodajemy do board'a bug zgodnie z jego priorytetem.

***
### Konwencja nazywania branchy w celu deploy w CI/CD:

np.: Bartłomiej Janiszewski -> 39/nazwa_brancha**_bjan** deploy na -> zeton-**bjan**.herokuapp.com 