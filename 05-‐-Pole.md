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

---
---

## Pole jednoduše – příklad z reálného života

Pole lze chápat jako **řadu přihrádek**, kde je v každé uložena jedna hodnota.  
Každá přihrádka má své **číslo (index)**, podle kterého se dá zjistit, co v ní je.  
Například přihrádka číslo 0 může obsahovat první číslo, přihrádka číslo 1 druhé atd.  

Všechny přihrádky v poli jsou určeny pro **stejný typ dat** – například všechna čísla nebo všechny texty.  
Pole se často používá, pokud je potřeba uchovat **více hodnot najednou**, například deset náhodných čísel, deset známek nebo seznam jmen studentů.  

**Shrnutí:**  
Pole je sada přihrádek, které drží podobné věci pohromadě a umožňují k nim snadný přístup podle pořadí.

---
## Asociativní pole

Představme si šuplík na příbory.  
V jednom šuplíku jsou **lžičky**, v druhém **vidličky** a v dalším **nože**.  
Každý šuplík obsahuje několik stejných věcí – přesně jako **pole** v programování.

Pro příklad s příbory by deklarace vypadala takto:

```csharp
Dictionary<string, int> pribory = new Dictionary<string, int>();
pribory["lžičky"] = 12;
pribory["vidličky"] = 10;
pribory["nože"] = 8;
```

Nebo stručněji pomocí inicializátoru:

```csharp
var pribory = new Dictionary<string, int>
{
    { "lžičky", 12 },
    { "vidličky", 10 },
    { "nože", 8 }
};
```

### Vysvětlení:

Každý prvek má klíč (např. "lžičky") a hodnotu (např. 12).

K hodnotě se přistupuje pomocí klíče:
```csharp
Console.WriteLine(pribory["vidličky"]); // vypíše 10
```
Pokud bychom se pokusili použít klíč, který neexistuje, dojde k chybě — proto se často používá kontrola `ContainsKey()`.
