## Co znamená najít maximum a minimum

Když máme sadu čísel (např. v poli nebo seznamu), často nás zajímá:
- maximum → největší hodnota v celé sadě
- minimum → nejmenší hodnota v celé sadě

## Co znamená pozice maxima nebo minima
Pozice (nebo index) říká, na kterém místě se tato hodnota v poli nachází.

## Proč to hledáme
Hledání maxima a minima je základní algoritmus, který se často používá:
- při vyhodnocování dat (největší známka, nejvyšší teplota),
- při porovnávání,
- v řazení nebo statistice (rozsah hodnot).

---

# Postup

## Na začátku vezmeme první číslo z pole.
Předpokládáme, že je největší i nejmenší.

Uložíme ho do proměnných:
```csharp
max = pole[0];
min = pole[0];
posMax = 0;
posMin = 0;
```



