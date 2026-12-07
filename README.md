# Katalog modelů procesů katedry informatiky PřF UJEP

Katalog obsahuje modely deseti procesů katedry informatiky v jazyce BPMN 2.0, jejich profily a dokumenty, ze kterých modely vycházejí.

## Procesy v katalogu

| ID  | Zkrácený název           | Složka |
|-----|--------------------------|--------|
| P19 | Registrace na cvičení    | Rezervování termínů cvičení KI-PCA a KI-ZPS |
| P20 | Rušení výuky             | Rušení výuky |
| P27 | Zkouškové období         | Vypisování a hodnocení zkoušek |
| P28 | Mimořádné stipendium     | Vyřizování návrhu na mimořádné stipendium |
| P31 | Studium v zahraničí      | Vyřizování studijního pobytu v zahraničí |
| P34 | Odborná praxe            | Vyřizování žádosti o odbornou praxi |
| P37 | Třetí zápis předmětu     | Vyřizování žádosti o třetí zápis předmětu |
| P38 | Uznávání předmětů        | Vyřizování žádosti o uznání předmětů |
| P40 | Zápis mimo předzápis     | Vyřizování žádosti o zápis předmětu mimo předzápis |
| P43 | Nástup zaměstnance       | Zajišťování nástupu nového zaměstnance |

## Struktura

Každý proces má vlastní složku pojmenovanou úplným názvem procesu. Složka obsahuje vždy tři části:

```
<úplný název procesu>/
├── Pxx-<zkrácený název>-profil.docx      profil procesu
├── Diagramy/
│   ├── Pxx-<zkrácený název>-diagram.bpmn / .png           podrobná verze
│   ├── Pxx-<zkrácený název>-diagram-ID.bpmn / .png        podrobná verze s identifikátory prvků
│   ├── Pxx-<zkrácený název>-diagram-lite.bpmn / .png      zjednodušená verze
│   └── Pxx-<zkrácený název>-diagram-lite-ID.bpmn / .png   zjednodušená verze s identifikátory prvků
└── Zdroje/                                       kopie dokumentů, ze kterých vychází profil a modely
```

Přípona „lite“ označuje zjednodušenou verzi modelu, přípona „ID“ verzi s identifikátory prvků.

## Validační workflow

Složka „Validační workflow“ obsahuje model postupu, podle kterého byly modely v katalogu ověřovány.

## Jak modely otevřít

Soubory .bpmn (formát BPMN 2.0 XML) lze otevřít a upravovat v nástroji [Camunda Modeler](https://camunda.com/download/modeler/), ve kterém byly vytvořeny (verze 5.52), nebo je prohlížet v prohlížeči na stránce [demo.bpmn.io](https://demo.bpmn.io) přetažením souboru.

## Platnost

Modely zachycují stav procesů ke konci listopadu 2026. Dokumenty ve složkách Zdroje jsou uloženy ve znění, podle kterého byly modely vytvořeny. Jejich aktuální znění se může lišit.
