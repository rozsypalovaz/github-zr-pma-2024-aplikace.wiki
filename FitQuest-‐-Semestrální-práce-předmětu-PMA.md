# Úvod

FitQuest je mobilní fitness aplikace navržená pro motivaci uživatelů ke sportu a zdravému životnímu stylu prostřednictvím výzev a úkolů. Aplikace je vyvíjena v programovacích jazycích Kotlin a Java a využívá cloudovou databázi Firebase pro ukládání uživatelských dat.


## Původní záměr a realita

Původním záměrem bylo vytvořit aplikaci, která bude fungovat na principu sportovních výzev. Aplikace měla nabízet různé sportovní úkoly rozdělené do kategorií, za jejichž splnění uživatelé získávají body. Každý úkol má specifická pravidla, která je nutné dodržet pro jeho uznání, a uživatelé mohou nahrávat důkazní materiály, jako jsou fotografie či videa. Po konzultacích byl projekt rozšířen o možnost uživatelsky definovaných výzev. Během vývoje bylo nutné některé plánované funkce zjednodušit kvůli náročnosti implementace.




***

# Popis aplikace

## Vizuální stránka

Před zahájením tvorby byla vizuální podoba konceptu zpracována pro lepší představu finální aplikace. Bylo vytvořeno logo, které odráží sportovní téma aplikace. Použité barevné schéma se zaměřuje především na modrou (#5271ff) a světle fialovou (#dfe5ff)

Návrh vybraných stránek:
![image](https://github.com/user-attachments/assets/bfe2f464-b831-45c2-bae7-d4a6c1112298)

## Funkcionality



* Seznam výzev: Uživatelé mají přístup k přehlednému seznamu sportovních výzev.

* Detail úkolu: Každá výzva obsahuje podrobný popis, pravidla splnění a bodové ohodnocení.

* Nahrávání důkazů: Uživatelé mohou nahrát fotografie nebo videa jako důkaz o splnění úkolu.

* Vytváření vlastních výzev: Uživatelé mohou tvořit a spravovat vlastní výzvy, včetně nastavení pravidel a bodového systému.


## Použité technologie:

1. Vývojové prostředí: Android Studio
2. Programovací jazyky: Kotlin a Java
3. Správa dat: Firebase Realtime Database
4. Verzovací systém: GitHub a GitHub Desktop: Projekt byl spravován pomocí platformy GitHub, přičemž byl používán i nástroj GitHub Desktop.


## Aktivity

* **MainActivity.kt**: Hlavní obrazovka aplikace s rozcestníkem.

* **LoginActivity.java**: Umožňuje uživatelům přihlášení pomocí e-mailu a hesla. Obsahuje pole pro zadání přihlašovacích údajů a tlačítko pro potvrzení.

* **SignupActivity.java**: Registrace nových uživatelů. Uživatelé vyplní formulář s uživatelským jménem, e-mailem a heslem.

* **VytvoritUkol.kt**: Spravuje vytvoření nové výzvy. Uživatel zadává název, kategorii, pravidla a bodové ohodnocení.

* **MujUcet.kt**: Zpracovává stránku uživatele. Pokud není přihlášen odkazuje na přihlášení nebo registraci.

* **HelperClass.java**: Obsahuje metody a funkce používané v různých částech aplikace pro usnadnění opakujících se operací.

* **LoginActivity.java** a SignupActivity.java: Aktivity pro přihlášení a registraci.

* **Ukoly.kt** a VytvoritUkol.kt: Správa existujících úkolů a vytváření nových.

* **Dukazy.kt**: Zpracování důkazů o splnění úkolů.


# Vybrané obrazovky aplikace
![White and Maroon Simple and Professional Photo-centric Home Interior Design Guide Listing Presentation (1)](https://github.com/user-attachments/assets/8732610a-07dc-45f1-b7e2-52fdd47edfb3)



# Závěr

Aplikace Sportovní challenge nabízí interaktivní způsob motivace ke sportu prostřednictvím výzev. Umožňuje nejen plnit úkoly, ale také vytvářet nové výzvy a sdílet je s ostatními uživateli.















