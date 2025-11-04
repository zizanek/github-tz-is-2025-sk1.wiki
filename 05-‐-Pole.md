# Datová struktura: Pole (Array)

**Pole** (angl. array) je datová struktura, která umožňuje uložit více hodnot **stejného typu** pod jedním názvem. Každý prvek má své pořadové číslo (**index**), podle kterého k němu přistupujeme.  

Místo toho, abychom měli několik proměnných pro jednotlivá čísla, můžeme použít jedno pole, které všechny hodnoty uloží přehledně na jednom místě.

---

## Příklad
Místo pěti proměnných:

```csharp
int number1, number2, number3, number4, number5;
```

použijeme jedno pole:

```csharp
int[] number = new int[5];
```

---
  

Indexy v poli **začínají od nuly**, všechny prvky mají **stejný datový typ** (např. všechna čísla nebo všechny texty) a **velikost pole se určuje při jeho vytvoření** – později ji už nelze měnit.  

Pole nám umožňuje efektivně zpracovávat více hodnot najednou – můžeme je procházet pomocí cyklu, sčítat, hledat maximum nebo minimum, či počítat průměr.  

Je to jedna ze základních datových struktur, na které později navazují složitější typy, jako jsou **seznamy (List)**, **matice** nebo různé **kolekce**.

---

### Ukládání hodnot do pole

```csharp
int[] number = new int[5]; // pole s 5 prvky
number[0] = 10;            // první prvek
number[1] = 25;
```


### Základ generátoru
```csharp
Random rnd = new Random();
int[] number = new int[10];

for (int i = 0; i < number.Length; i++)
{
    number[i] = rnd.Next(1, 100); // náhodné číslo 1–99
    Console.WriteLine(number[i]);
}
```
