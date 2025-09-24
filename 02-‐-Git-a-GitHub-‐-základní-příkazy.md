## Kontrola přihlášení k nástroji GitHub ve **Správci pověření**

Pokud využíváme školní počítače, je třeba na začátku i na konci hodiny zkontrolovat,
zda v systému nezůstalo uložené přihlášení do GitHubu.

### Postup:
1. Otevřeme **Ovládací panely**.
2. Klikneme na **Uživatelské účty**.
3. Otevřeme **Správce pověření**.
4. Zvolíme **Pověření systému Windows** nebo **Přihlašovací údaje systému Windows".
5. Najdeme všechny položky související s `github.com`.
6. Tyto položky **odstraníme**.
   - Tím zajistíme, že na počítači nezůstane aktivní přihlášení jiného studenta.

### Doporučení:
- Kontrolu provádíme **vždy na začátku hodiny** (abychom nezačali pracovat pod cizím účtem).
- Kontrolu provádíme **vždy na konci hodiny** (aby po nás nezůstalo přihlášení pro další studenty).

## Základní GIT příkazy

`git --version`

`git clone <HTTPS adresa repozitáře>`

`git config --list`

`git config user.name`

`git config user.email`

`git config --local user.name "Vaše jméno"`

`git config --local user.email "vas@email.cz"`

`git config --local --unset user.name`

`git config --local --unset user.email`

`git config --global --unset user.name`

`git config --global --unset user.email`

`git fetch`

`git pull`



## Související příkazy

Otevření složky pomocí VS CODE: **`code .`**
