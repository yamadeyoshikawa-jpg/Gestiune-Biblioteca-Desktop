# Gestiune-Biblioteca-Desktop

Aplicație desktop destinată gestionării fondului de carte și evidenței împrumuturilor/returilor dintr-o bibliotecă.

## 1. Structura proiectului

```text
Gestiune-Biblioteca-Desktop/
├── docs/          # Documentația tehnică și descrierea arhitecturii modulare
├── diagrams/      # Diagrama UML Use Case
├── prototype/     # Exportul prototipului Figma (PDF / PNG)
└── README.md      # Prezentarea generală a proiectului
```

## 2. Prototip Interactiv (Figma)

* **Link prototip Figma:** [Deschide prototipul interactiv în Figma]([LINK_FIGMA_AICI](https://www.figma.com/design/35OSL6NVMRHr4KM5CQ6YYS/Untitled?node-id=0-1&t=Wdn3Z6AYsXRzpNzI-1))

Ecrane implementate și conectate în modul *Prototype*:
1. **Catalogul principal al cărților** — vizualizare fond de carte, căutare și filtrare după gen/status.
2. **Fereastră modală „Adaugă carte nouă”** — înregistrarea unei cărți noi (Titlu, Autor, ISBN, An, Gen).
3. **Fereastră „Împrumut / Retur”** — înregistrarea împrumuturilor și a returilor, cu actualizarea automată a statusului cărții.

## 3. Diagrama UML — Cazuri de utilizare (Use Case)

```mermaid
flowchart LR
    B((Bibliotecar))

    subgraph Sistem["Aplicația Desktop: Gestionarea unei biblioteci"]
        UC1([Vizualizare catalog cărți])
        UC2([Căutare și filtrare cărți])
        UC3([Adăugare carte nouă])
        UC4([Editare / ștergere carte])
        UC5([Înregistrare împrumut])
        UC6([Înregistrare retur])
        UC7([Verificare disponibilitate])
    end

    B --- UC1
    B --- UC2
    B --- UC3
    B --- UC4
    B --- UC5
    B --- UC6
    UC5 -. "<<include>>" .-> UC7
```

## 4. Arhitectura modulară a aplicației

Aplicația este structurată pe **3 straturi separate** pentru a asigura mentenanța ușoară și independența componentelor:

```mermaid
flowchart TD
    UI["1. Stratul de Prezentare (UI Layer)<br/>Catalog Cărți • Modal Adăugare Carte • Fereastră Împrumut/Retur"]
    BL["2. Stratul de Logică a Aplicației (Business Logic Layer)<br/>Serviciu Cărți (filtrare, validare) • Serviciu Împrumuturi (reguli, termene)"]
    DA["3. Stratul de Acces la Date (Data Access Layer)<br/>Repository Cărți • Repository Împrumuturi • Bază de date (SQLite)"]

    UI --> BL
    BL --> DA
```

* **Stratul de Prezentare (UI Layer):** Gestionează ferestrele aplicației desktop, interacțiunea cu bibliotecarul și validarea inițială a câmpurilor din formulare.
* **Stratul de Logică a Aplicației (Business Logic Layer):** Conține regulile de funcționare — verificarea disponibilității cărților înainte de împrumut, calcularea termenelor de retur, căutarea și filtrarea catalogului.
* **Stratul de Acces la Date (Data Access Layer):** Realizează operațiile CRUD (Create, Read, Update, Delete) și persistarea datelor pentru entitățile *Carte*, *Cititor* și *Împrumut*.
