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

## Procházíme pole od druhého prvku dál (cyklus for).
Porovnáváme každý prvek s dosud nalezeným maximem a minimem.

## Když najdeme větší číslo než je aktuální maximum:
- uložíme ho jako nové maximum,
- a uložíme si jeho pozici.

```csharp
if (pole[i] > max)
{
    max = pole[i];
    posMax = i;
}
```

## Když najdeme menší číslo než je aktuální minimum:
- uložíme ho jako nové minimum,
- a uložíme si jeho pozici.

```csharp
if (pole[i] < min)
{
    min = pole[i];
    posMin = i;
}
```

## Na konci cyklu máme
- max → největší číslo
- min → nejmenší číslo
- posMax a posMin → jejich umístění v poli

---

## Příklad hledání maxima a minima v poli

**Pole:** `{5, 2, 8, 3, 9}`

| Krok | i | hodnota (`pole[i]`) | `max` | `min` | `posMax` | `posMin` |
|:----:|:-:|:--------:|:---:|:---:|:----------:|:----------:|
| start | 0 | 5 | 5 | 5 | 0 | 0 |
| 1 | 1 | 2 | 5 | 2 | 0 | 1 |
| 2 | 2 | 8 | 8 | 2 | 2 | 1 |
| 3 | 3 | 3 | 8 | 2 | 2 | 1 |
| 4 | 4 | 9 | 9 | 2 | 4 | 1 |
