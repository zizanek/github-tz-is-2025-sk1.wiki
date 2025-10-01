# Základní pojmy

## Proměnná
Proměnná v informatice je naprosto totéž, je to místo v paměti počítače, kam si můžeme uložit nějaká data (jméno uživatele, aktuální čas nebo databázi článků). Toto místo má podle typu proměnné také vyhrazenou určitou velikost, kterou proměnná nesmí přesáhnout.

## Parsování
Parsování je převod z textové podoby na nějaký specifický typ, např. číslo.

## Datové typy

[Typový systém - IT Network](https://www.itnetwork.cz/csharp/zaklady/c-sharp-tutorial-typovy-system-podruhe-datove-typy-string)

## Vstup hodnot do programu
Do programu musíme většinou dostat nějakou hodnotu.


**Jednoduché řešení - není dobré ho používat**
```C#
// Vstup hodnot do programu - špatně řešený`
Console.Write("Zadejte první číslo řady: ");
int first = int.Parse(Console.ReadLine());
```

**Řešení s kontrolou typu**
Dokud nezadáme hodnotu správně, program nás nepustí dál.
```C#
// Vstup hodnot do programu - správně řešený
Console.Write("Zadejte první číslo řady (celé číslo): ");
int first;
while(!int.TryParse(Console.ReadLine(), out first)) {
    Console.Write("Nezadali jste celé číslo. Zadejte první číslo řady znovu: ");
}
```



## Výstup hodnot - výpis na konzoli

Zdroj: https://www.itnetwork.cz/csharp/zaklady/c-sharp-tutorial-typovy-system-podruhe-datove-typy-string

Toto je velmi užitečná a přehledná cesta, jak sestavovat řetězce, a určitě se ji vyplatí mnohdy použít místo běžné konkatenace pomocí operátoru +, pokud nebazírujeme na vysoké rychlosti. 

```C#
int a = 10;
int b = 20;
int c = a + b;
Console.WriteLine("Když sečteme {0} a {1}, dostaneme {2}", a, b, c);
Console.ReadKey();
```

**Interpolace řetězců**
Pokud chceme do řetězce v C# na určitá místa vložit nějaké proměnné, můžeme kromě zástupných znaků `{0}` apod. zapsat proměnné i přímo do řetězce obalením názvu proměnné do složených závorek. Takový řetězec poté musíme předsadit znakem `$`, aby C# věděl, že ve složených závorkách má očekávat proměnné a ejedná
se o běžný text.


```C#
int a = 10;
int b = 20;
int c = a + b;
Console.WriteLine($"Když sečteme {a} a {b}, dostaneme {c}");
Console.ReadKey();
```

## Způsob zápisu programu

1) Klasický - píšeme vše včetně `namespace`, `class Program`, `static void Main(string[] args)` – hlavní metoda, odtud se spouští kód

using System;
```C#
namespace MyConsoleApp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Ahoj světe!");
        }
    }
}
```

nebo

2) Jen "vnitřek" programu, tzv. **top-level statements**
To znamená, že můžeme psát rovnou příkazy, bez obalu, a překladač si Main metodu vytvoří sám. Ideální pro začátečníky...

```C#
using System;

Console.WriteLine("Ahoj světe!");
```



# Zdroje: 

Doporučuji zejména pro začínající seriál na "www.itnetwork.cz".

[C# - základy - IT Network ](https://www.itnetwork.cz/csharp/zaklady)