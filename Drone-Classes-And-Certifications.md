# PROPISI I UREDBI
### Uredba 2018/1139
Zaednička pravila u području civilnog zrakoplovstva, a što uključuje i bespilotne zrakoplove bez obzira na njihovu operativnu masu

### EU 2019/945 - Delegirana uredba
- Zahtevi za projektiranje i prozvodnju sustava bespilotnih zrakoplova
- Pravila za stavljanje bespilotnih zrakoplova namenjenih za rad u otvorenoj kategoriji i dodatka za daljinsku identifikaciju na raspologanje na tržištu i za njihovo slobodno kretanje u EU
- Pravila za operatore bespilotnih letala iz trećih zemlja

### EU 2019/947 - Provedbena uredba
Sadrži pravila i postupci za rad bespilotnih zrakoplova

### EU 2016/679 - Okvira zakonodavstva za zaštitu podataka
Svaka uporaba bespilotnog zrakoplova kojom se snimaju slika kojima se može identificirati pojedinac nalazi se u ovom okviru. Isto se primenuje i ako se bespilotnim zrakoplovom bilo koja vrsta podataka koja se može povezati s pojedincem (lokacija, pročela kuće, telefonski broj, registarski broj tablice vozila, infracrvena slika, itdl).

### EZ 785/2004 - Uredba o zahtevima zračne prijevoznike i operatora zrakoplova u vezi s osiguranjem
Takođe ovom uredbom utvrđuju minimalne razine pokrića osiguranja po nesreći, ovisno o maksimalnoj uzletnoj masi bespilotne lejelice.

### EU 376/2014
- Uredba o izvješćivanju, analizi i naknadnom postupanju u vezi s događajima u civilnom zrakoplovstvu.
- **Cilj** - Poboljšati sigurnost civilnog zrakoplovstva osiguravanjem da se relevantne informacije o sigurnosti prijavljuju, prikupljaju, pohranjuju, štite, razmjenjuju, šire i analiziraju. Jedini cilj izvješćivanja je prevencija nesreća i incidenata — ne pripisivanje krivnje ili odgovornosti.
- Uredba je relevantna za sve koji su uključeni u civilno zrakoplovstvo u EU/EEA i za države koje usklađuju propise s EASA standardima (uključujući Sjevernu Makedoniju u kontekstu zrakoplovnih propisa i certifikata).


# Drone Classes and Certifications (EASA Open Category)

Based on Regulation (EU) 2019/945 (drone classes) and Regulation (EU) 2019/947 (operations), as consolidated in the [EASA Easy Access Rules for UAS, revision June 2026](https://www.easa.europa.eu/en/document-library/easy-access-rules/easy-access-rules-unmanned-aircraft-systems). Checked against the official text on 2026-11-29. Height limits are left out on purpose.

## 1. Drone Classes

| Class | Max. take-off mass (MTOM, incl. payload) | Key technical requirements | Direct remote ID / geo-awareness | Where it may fly |
|---|---|---|---|---|
| **C0** | **< 250 g** | Max. speed 19 m/s in level flight · electric only · follow-me mode stays within 50 m of the pilot · built to minimise injury (toys are exempt from some of these points) | Not required | Open: **A1** (can also fly in A3) |
| **C1** | **< 900 g**, *or* designed so that an impact transfers **< 80 J** to a human head | Max. speed 19 m/s · electric only · unique serial number · reliable lost-link behaviour (recover link or end the flight safely) · low-battery warning · lights for control + **green flashing light** for night · follow-me within 50 m · noise label | **Required** (must be active and up to date when flying) | Open: **A1** (can also fly in A3) |
| **C2** | **< 4 kg** | **Low-speed mode ≤ 3 m/s**, selectable by the pilot (except fixed-wing) · control link protected against unauthorised access · reliable lost-link behaviour · electric only · unique serial number · low-battery warning · lights + green flashing light · noise label · tether < 50 m if tethered | **Required** (active and up to date) | Open: **A2** (can also fly in A3) |
| **C3** | **< 25 kg** and max. characteristic dimension **< 3 m** | Reliable lost-link behaviour (unless tethered) · electric only · unique serial number · low-battery warning · lights + green flashing light · tether < 50 m if tethered | **Required** (remote ID not needed if tethered) | Open: **A3** |
| **C4** | **< 25 kg** | **No automatic control modes**, only flight-stabilisation assistance and lost-link assistance (typical for model aircraft) | Not required | Open: **A3** |
| **C5** | < 25 kg and < 3 m (meets the C3 requirements, with exceptions) | Low-speed mode **≤ 5 m/s** · flight-termination system independent of the autopilot · control-link quality monitoring with alerts · not fixed-wing unless tethered | Remote ID required; geo-awareness optional | **Specific** category, standard scenario **STS-01** (not Open) |
| **C6** | < 25 kg and < 3 m (meets the C3 requirements, with exceptions) | Max. ground speed **50 m/s** · keeps the drone inside a programmable flight volume · flight-termination system · need not be electric | Remote ID required; geo-awareness optional | **Specific** category, standard scenario **STS-02** (not Open) |
| *No class mark: "legacy" drone* (put on the market **before 1 Jan 2024**, not privately built) | < 250 g / < 25 kg | No class requirements | — | **< 250 g → A1** · **< 25 kg → A3** |
| *No class mark: privately built* (built for your own use, not from a ready-to-assemble kit) | < 250 g / < 25 kg | Under 250 g it must also stay below 19 m/s to fly in A1 | — | **< 250 g → A1** · **< 25 kg → A3** |

## 2. Certifications A1 to A3

| Subcategory | Drone classes allowed | Certificate / competency required | Minimum distance from people | Min. pilot age¹ |
|---|---|---|---|---|
| **A1** – "fly over people, but not over assemblies of people" | **C0**, legacy < 250 g, privately built < 250 g | **No certificate.** Be familiar with the manufacturer's instructions (user manual). | **No minimum distance:** may fly over uninvolved people (EASA advises avoiding it where possible). **Never over assemblies of people.** | 16 (no minimum for a C0 that is a toy, or a privately built drone < 250 g) |
| **A1** | **C1** | **A1/A3 "Proof of completion of online training":** online training + online theory exam (40 multiple-choice questions, pass mark **75 %**), with the national authority or an entity it designates. Also be familiar with the user manual. | **No fixed distance**, but you must reasonably expect **not to fly over any uninvolved person**. If it happens unexpectedly, keep the time over them as short as possible. **Never over assemblies of people.** | 16 |
| **A2** – "fly close to people" | **C2** only | **A2 "Certificate of remote pilot competency"**, earned in this order: ① A1/A3 proof of completion → ② self-practical training under A3 conditions → ③ declaring the training and passing an **additional theory exam** (≥ 30 multiple-choice questions on meteorology, UAS flight performance and ground-risk mitigations, pass mark **75 %**) with the national authority or an entity it designates | **Never over uninvolved people.** Keep at least **30 m** horizontally from uninvolved people, or **5 m** with the **low-speed mode active**, after assessing the weather, the drone's performance and how well the overflown area is segregated. | 16 |
| **A3** – "fly far from people" | **C2, C3, C4**, legacy < 25 kg, privately built < 25 kg (C0 and C1 may also fly in A3) | **A1/A3 "Proof of completion of online training"** (same certificate as for C1 in A1). Also be familiar with the user manual. | Fly only where you reasonably expect **no uninvolved person to be endangered** within the drone's range for the whole flight, and at least **150 m** horizontally from **residential, commercial, industrial or recreational areas**.² | 16 |

### Notes

1. **Minimum age (Art. 9):** the EU default is 16. There is no minimum age for a C0 toy in A1, for privately built drones under 250 g, or when flying under the direct supervision of a qualified remote pilot who is at least 16. A Member State may lower the Open-category age by up to 4 years, but such a pilot may then fly only in that country.
2. **A3 wording trap:** the regulation sets the 150 m distance from *residential, commercial, industrial or recreational areas*. People are covered by the separate rule that no uninvolved person may be endangered. EASA's own summary table shortens this to "150 m from uninvolved people and urban areas", so exam questions may be worded either way.
3. **Definitions (Art. 2):**
   - **Uninvolved persons** are people who are not taking part in the operation, or who are not aware of the operator's instructions and safety precautions.
   - **Assemblies of people** are gatherings where people cannot move away because of how crowded it is. Flying over them is never allowed in the Open category.
4. **Follow-me mode in A1:** the drone may fly up to 50 m from the remote pilot.
5. **C1, C2 and C3 drones** must be flown with direct remote ID and geo-awareness switched on and up to date.
6. **Operator registration (Art. 14)** is a separate requirement from the pilot certificate. You must register as an operator if your drone weighs 250 g or more, can transfer more than 80 J on impact, or carries a camera or other sensor able to capture personal data (unless it is a toy).

### Official sources

- Classes: [C0](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15499) · [C1](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15500) · [C2](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15501) · [C3](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15502) · [C4](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15503) · [C5](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-17344) · [C6](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-17523) (Annex to Regulation (EU) 2019/945, Parts 1–5, 16, 17)
- Subcategories: [UAS.OPEN.020 – A1](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15515) · [UAS.OPEN.030 – A2](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15516) · [UAS.OPEN.040 – A3](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15517)
- [Art. 9 – Minimum age](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15484) · [Art. 14 – Registration](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15489) · [Art. 20 – Drones without class mark](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15495) · [Art. 2 – Definitions](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15477)
- [EASA – Open Category summary table](https://www.easa.europa.eu/en/domains/drones-air-mobility/operating-drone/open-category-low-risk-civil-drones)
