# **Stručný popis**
Náplň mojí semestrální práce bude platformová skákací hra inspirovaná tituly jako Mario nebo Manic Miner. Hráč bude ovládat hlavního hrdinu, který se bude pohybovat po různých úrovních, sbírat předměty a porážet nepřátele. Úrovně budou různě tvarované, od rovných lineárních úrovní až po více komplikované úrovně s různými překážkami a nástrahami.

Hráč bude moci sbírat různé předměty, jako jsou mince nebo jiné bonusy, které mu pomohou získat vyšší skóre nebo lépe se vypořádat s nepřáteli.

K poražení nepřátel bude muset skočit na jejich hlavu, stejně jako ve hře Mario. Hráč bude mít k dispozici několik různých pohybů, včetně běhu, skákání a padání, které mu pomohou překonat různé překážky a nástrahy na úrovních.

Hra bude postavena na systému externích souborů, kde každá úroveň bude popsána v jednom souboru. Tento přístup umožní snadnou úpravu úrovní, bez nutnosti měnit kód samotné hry.

**Technické požadavky:**

* Bude dokladovatelný progres projektu na Gitlabu
* Projekt bude v Mavenu
* V projektu budou rozumně použita vlákna
* Několik netriviálních tříd bude pokryto unittesty
* Budou použity loggery
* Javadoc - Veškeré public prvky v programu musí mít smysluplný Javadoc
* Kód bude vhodně okomentován
* Návod/Popis - Na wiki FEL GitLabu musí být návod na používání programu (uživatelský manuál) a popis programu
* Angličtina - všechno kromě dokumentace na GitLabu musí být v angličtině. Anglicky musí být i Javadoc

**Konkrétní požadavky pro Herní Engine:**

* Cílem není vytvořit hru jako takovou, ale engine na tvorbu této hry
* Hra bude umět načítat seznam předmětů ze souboru
* Na konci hry bude umět hra uložit seznam předmětů ve stejném formátu
* Každý level bude popsaný v externím souboru v rozumném formátu (jeden až dva levely)
* V rámci hry bude implementován způsob souboje s příšerami
* Hrdina bude umět pomocí sebraných předmětů interagovat s dalšími předměty (otevře dveře klíčem, rozbije truhlu palicí atd.)
* Herní engine musí být vybaven GUI

# **Uživatelský manuál**
[uživatelská příručka.pdf](https://github.com/thephenom00/Java-Herni-Engine/files/11860332/PJV.-.uzivatelska.prirucka.pdf)<br />
<br />
**Menu:**  
V menu bude možnost kliknout na 3 tlačítka "**PLAY**" (začne hrát samotnou hru), "**LOAD**" (načíst), "**SAVE**" (uložit), "**QUIT**" (vypnout hru).

**Pohyb:**   
Hra se bude moci ovládat pouze klávesami "A D Mezerník". Pomocí kláves "A D" se bude hráč moci pohybovat doprava a doleva. Pomocí klávesy Mezerník bude moci skákat.

**Mince:** 
Hráč bude moci sbírat bonusy ve formě diamantů, které budou potřeba posbírat všechny, za účelem dokončení levelu a zvýšení hráčovo skóre.

**Životy:** 
Různě po mapě budou také rozmístěny životy, které po sebrání zvýší hráčův celkový počet životů o 1.

**Boj:**
Ve hře bude možnost zabít nepřítele jediným způsobem jimž je skok na jeho hlavu. V případě že se příšera hráče dotkne, budou mu odečteny životy a v případě že hráč nemá životy žádné zemře.