# Teknisk feilsøkingsrapport: Isolering av defekt NVMe SSD og strømfeil på Acer Nitro N50-600

| Felt | Detaljer |
| :--- | :--- |
| **Rolle** | IT-tekniker / Feilsøking (Klientoppdrag) |
| **Plattform** | Acer Nitro N50-600 (`N50-600_H_ELP`, 2019) |
| **Lagring** | 256 GB SK hynix NVMe SSD (`HFM256GDJTNG-8310A`), 1 TB WDC SATA HDD |
| **Operativsystem** | Windows 10 / 11 (UEFI) |
| **Status** | Rotårsak isolert og bekreftet – avventer bytte av NVMe SSD |

---

## 1. Sammendrag (TL;DR)

* **Problem:** Systemet ville ikke boote til Windows (ingen ytterligere forhåndsinformasjon mottatt) og endte i `Reboot and Select proper Boot Device`.
* **Rotårsak:** En fysisk **defekt 256 GB M.2 NVMe SSD** (`SK hynix HFM256GDJTNG-8310A`) som feiler ved lesing og låser oppstartsprosessen, kombinert med **dårlig kontakt/slark i 24-pin ATX-strømkontakten** som sekundærfunn.
* **Løsning / Status:** Isolerte og bekreftet feilen ved å fjerne NVMe-disken fysisk, noe som umiddelbart gjenopprettet normal oppstart til Windows-installasjonsmedium. Avventer godkjenning for bestilling og montering av ny M.2 NVMe SSD.

---

## 2. Hendelsesforløp og feilsøking

### Fase 1: Innledende situasjon og BIOS-tilgang
PC-en ble levert inn med kun én opplysning: den startet ikke opp i Windows. Ved første oppstart viste maskinen Acer-logoen, men BIOS var sperret med et passord (`Invalid Password` → `Press <F1> to resume`). Videre oppstart endte i feilmeldingen `Reboot and Select proper Boot Device`.

* **Tiltak:** Åpnet kabinettet, kontrollerte fysiske kabeltilkoblinger og utførte en **CMOS-reset** ved å fjerne CR2032-batteriet. Dette fjernet passordkravet og ga full tilgang til BIOS.

### Fase 2: BIOS-inspeksjon og testing med Windows Recovery (WinRE)
Inne i BIOS under `Advanced` var både 256 GB NVMe SSD og 1 TB SATA HDD synlige, men under `Boot Options` var `Hard Disk Drive Priority` helt tom og `Windows Boot Manager` manglet. Standardinnstillingene ble verifisert (`Onboard SATA Mode: [RST with Optane]`, `Launch CSM: [Never]`, `Boot Filter: [UEFI]`).

* **Oppstartsreparasjon:** Opprettet oppstartbar Windows 11 USB-minnepinne via *Media Creation Tool*. Automatisk oppstartsreparasjon feilet umiddelbart med meldingen `Oppstartsreparasjon kan ikke reparere PCen` og tom loggfil.
* **Diskanalyse (`diskpart`):** Kjørte `list disk` og `list vol` fra Ledetekst i WinRE. Kun 1 TB SATA HDD (`Disk 0`) og USB-mediet (`Disk 1`) dukket opp – **256 GB NVMe SSD var helt fraværende**.

### Fase 3: Isolering av maskinvare og sekundærfunn
For å utelukke at manglende Intel RST-driver i Windows-minnepinnen skjulte NVMe-disken, testet jeg å endre `Onboard SATA Mode` til `[AHCI]`.

* **Systemlås:** Maskinen ble stående å loade i oppstarten mot USB i både `[AHCI]`- og `[RST with Optane]`-modus.
* **Sekundærfunn (24-pin ATX):** Under frakobling/reseat av disker opplevde PC-en umiddelbar avstenging etter ca. 1 sekund (vifte-spinn → strømbrudd). Feilen ble isolert til **dårlig kontakt/slark i 24-pin ATX-strømkontakten** på hovedkortet; justering av kabelbunten gjenopprettet stabil strømtilførsel.
* **Avgjørende isoleringstest:** Koblet fra SATA-kabelen og fjernet M.2 NVMe SSD-en fysisk. Uten NVMe-disken lastet Windows 11-installasjonsprogrammet rett inn til språkvalgskjermen – også etter at 1 TB SATA HDD ble koblet til igjen.

---

## 3. Konklusjon og anbefalte tiltak

* **Hovedårsak:** **Defekt 256 GB M.2 NVMe SSD (`HFM256GDJTNG-8310A`).** Kontroller- eller NAND-feil gjør at disken ikke lar seg lese av operativsystemet og låser oppstartsmiljøet selv fra eksternt USB-medium.
* **Sekundærfunn:** Slark i 24-pin ATX-kontakt bør inspiseres og utbedres før permanent bruk for å unngå ustabilitet eller varmgang.

**Anbefalt neste steg:**
1. Erstatte systemdisken med en ny **M.2 2280 NVMe SSD** (PCIe Gen 3/4).
2. Gjennomføre en ren installasjon av Windows 11 i UEFI-modus (`RST with Optane`, `Launch CSM: Never`).
3. Beholde 1 TB SATA HDD urørt uten formatering for å bevare eiers eksisterende data.

---

## 4. Læringspunkter og kompetanse

* **Systematisk feilisolering:** Metodikken med trinnvis fjerning av komponenter (CMOS-reset → WinRE/`diskpart` → fysisk diskisolering) bekreftet rotårsaken uten unødvendig utskifting av frisk maskinvare.
* **Hardware- og firmwareforståelse:** Praktisk erfaring med BIOS/UEFI-oppsett (`RST with Optane` vs. `AHCI`, `CSM`, `Secure Boot`), `diskpart`-analyse, feilsøking av PSU/ATX-kontakter og identifisering av NVMe-kontrollerfeil.