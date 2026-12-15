# Ročníkový projekt: Databáze pro fotbal

```mermaid
erDiagram
    TYMY {
        int id_tym PK
        varchar nazev
        varchar mesto
        int rok_zalozeni
        varchar stadion
    }

    SOUTZE {
        int id_soutez PK
        varchar nazev
        varchar sezona
        varchar uroven
    }

    TYMY_SOUTZE {
        int id_tym_soutez PK
        int id_tym FK
        int id_soutez FK
        date datum_zarazeni
    }

    HRACI {
        int id_hrac PK
        int id_tym FK
        varchar jmeno
        varchar prijmeni
        date datum_narozeni
        varchar post
    }

    ZAPASY {
        int id_zapas PK
        int id_soutez FK
        int id_tym_domaci FK
        int id_tym_hoste FK
        datetime datum_cas
        varchar skore
    }

    HRACI_ZAPASY {
        int id_hrac_zapas PK
        int id_hrac FK
        int id_zapas FK
        int goly
        int zlute_karty
    }

    TYMY ||--o{ TYMY_SOUTZE : "je zařazen (1:N)"
    SOUTZE ||--o{ TYMY_SOUTZE : "zahrnuje (1:N)"
    TYMY ||--o{ HRACI : "má (1:N)"
    SOUTZE ||--o{ ZAPASY : "má na programu (1:N)"
    TYMY ||--o{ ZAPASY : "hraje doma (1:N)"
    TYMY ||--o{ ZAPASY : "hraje venku (1:N)"
    HRACI ||--o{ HRACI_ZAPASY : "nastupuje (1:N)"
    ZAPASY ||--o{ HRACI_ZAPASY : "obsahuje statistiky (1:N)"
    TYMY ||--o{ SOUTZE : "ma (M:N)" 
