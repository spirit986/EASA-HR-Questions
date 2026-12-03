# Verification report: Croatian rules

Check of the suggested answers in [`EASA_A1A3_Questions_HR.md`](EASA_A1A3_Questions_HR.md), 2026-12-02, for someone preparing for the A1/A3 exam in Croatian. All 719 questions are kept; Serbian-language wording was not held against a question, only its content.

## What the answers were checked against

- Material of the Croatian Civil Aviation Agency (CCAA / HACZ) on ccaa.hr. No single PDF titled "Osposobljavanje za udaljene pilote za podkategorije A1/A3 otvorene kategorije" was found: CCAA publishes that course as 21 web pages, [ccaa.hr/1](https://www.ccaa.hr/1) to [ccaa.hr/21](https://www.ccaa.hr/21).
- The EU regulations that apply in Croatia, in their official Croatian text from the EU Publications Office (see [source codes](#source-codes)).
- Not used: EASA guidance material (the EASA site did not allow automated download), Serbian law, and the non-CCAA links listed in the question file (gov.hr, Montenegrin ACV).
- Questions those sources do not settle were then reviewed from Claude's general knowledge on 2026-12-03. Those marks are kept [separate](#questions-the-rules-do-not-settle-general-knowledge-review).
- For studying, [`EASA_A1A3_Study_HR.md`](EASA_A1A3_Study_HR.md) holds the questions without the Serbian-rule ones.

## Results of the check against the rules

| Section | Questions | ✅ Verified | ❌ Contradicted | 🇷🇸 Serbian rule | Not settled |
|---|---|---|---|---|---|
| 1 Aviation regulation | 152 | 87 | 1 | 22 | 42 |
| 2 Air safety | 24 | 16 | 1 | 4 | 3 |
| 3 Airspace restrictions | 79 | 48 | 1 | 5 | 25 |
| 4 Human performance | 24 | 8 | 0 | 2 | 14 |
| 5 Operational procedures | 39 | 22 | 0 | 0 | 17 |
| 6 UAS general knowledge | 74 | 17 | 0 | 0 | 57 |
| 7 Privacy and data protection | 33 | 28 | 0 | 0 | 5 |
| 8 Insurance | 16 | 9 | 2 | 1 | 4 |
| 9 Security | 13 | 7 | 0 | 0 | 6 |
| 10 Serbian national rules | 123 | 20 | 0 | 100 | 3 |
| 11 Serbian CAD sample test | 142 | 14 | 1 | 125 | 2 |
| **Total** | **719** | **276** | **6** | **259** | **178** |

"Verified" means the key content of the suggested answer is stated in a source or follows directly from it. Questions where the sources support several options equally were not marked as verified.

## Suggested answers that contradict the rules

**Learn these differently from the answer key.**

### HR-REG-123

Ko može biti operater bespilotnog vazduhoplova?

- Suggested: **A.** operater bespilotnog vazduhoplova je fizičko lice koje neposredno upravlja sistemom bespilotnog vazduhoplova, kontroliše njegov let, programira sistem za upravljanje bespilotnim vazduhoplovom i odgovorno je za njegov let;
- Matching the rules: none of the options
- Why: Serbian national definition. Under EU rules the operator can be a natural or a legal person and need not be the one flying; no listed option says this (EU947 Art.2, HOWTO, FAQ10).

### HR-SAF-011

Koji uslovi važe za let drona „u vidnom polju“ (VLOS) unutar kontrolisanog civilnog vazdušnog prostora?

- Suggested: **A.** Odobrenje jedinice kontrole letenja pri visini leta iznad 50 m
- Matching the rules: **D.** Odobrenje jedinice kontrole letenja nezavisno od visine leta
- Why: In Croatia HKZP approval is required for every drone operation regardless of height or mass; the 50 m line only separates automated approval (UAG) from the regular procedure (ULG) (T5, FAQ9).

### HR-AIR-060

Unutar oblasti informisanja u letu (FIR) mogu se razgraničiti posebni vazdušni prostori, to su:

- Suggested: **D.** Opasne zone, zabranjene zone, zone ograničenja letenja, TMA i CTR.
- Matching the rules: **B.** Opasne zone, zabranjene zone i zone ograničenja letenja.
- Why: Under EU rules the special-purpose areas are prohibited, restricted and danger areas. TMA and CTR are controlled airspace used for air traffic services, listed separately (EU373 aeronautical data catalogue, SERA Art.2).

### HR-INS-009

Da li je dozvoljeno koristiti UAS sa masom manjom od 250 grama bez osiguranja?

- Suggested: **C.** Ne, nikada
- Matching the rules: **A.** Da, ali samo za hobi (rekreativni) let
- Why: Insurance is not mandatory for drones up to 20 kg not used for aerial work. It is mandatory for any aerial work, including private photo and video (FAQ6, REG7-8, HOWTO, EU785).

### HR-INS-015

Osiguranje od odgovornosti za štetu pričinjenu trećim licima

- Suggested: **B.** je uvek obavezno.
- Matching the rules: none of the options
- Why: Third-party insurance is not always mandatory (exempt: up to 20 kg, pure sport or recreation). No listed option is correct (FAQ6, REG7-8, EU785).

### CAD-024

*(ref. 2/2)* Ko je operater bespilotnog vazduhoplova?

- Suggested: **A.** Operater bespilotnog vazduhoplova je fizičko lice koje neposredno upravlja sistemom bespilotnog vazduhoplova, kontroliše njegov let, programira sistem upravljanja bespilotnim vazduhoplovom i koje je odgovorno za njegov let
- Matching the rules: none of the options
- Why: EU rules: a UAS operator is any natural or legal person operating or intending to operate one or more UAS. The person flying is the remote pilot. None of the options says this (EU947 Art.2).

## Notes on other questions

| Question | Verified? | Note |
|---|---|---|
| HR-REG-012 | yes | The EU rules do not use the term "special status"; they define danger, prohibited and restricted areas separately from CTR and TMA, which are controlled airspace (SERA Art.2, SERA.3145). |
| HR-REG-039 | yes | In CCAA and EU terms this check falls on the remote pilot (T2, T7, EU947 UAS.OPEN.060(1)(d)). |
| HR-REG-048 | yes | CCAA: show the operator registration number on the drone but not the characters after the hyphen (GDPR Art.5(1)(c), CCAA-REG). |
| HR-REG-051 | no | BVLOS flights fall outside the open category under EU rules, and in Croatia every drone operation of any mass needs HKZP approval or an AMC portal notification, so no option fits cleanly (EU947 Art.4, T5, FAQ9). |
| HR-REG-107 | no | Serbian national definition. Under EU rules the operator is any natural or legal person operating or intending to operate a UAS, and the person flying is the remote pilot (EU947 Art.2, HOWTO, FAQ1-2). |
| HR-REG-114 | yes | The EU AIP layout calls ENR 5.6 "bird migration and areas with sensitive fauna". National parks are not named, but no other listed section fits (EU373 AIP contents, ENR 5.6). |
| HR-REG-150 | no | EU definition: a UAS is the unmanned aircraft and its control and monitoring unit. B, C and D all contain that; the extra wording about programming comes from the Serbian definition (EU947 Art.2(1)). |
| HR-REG-151 | yes | In CCAA and EU terms this duty falls on the remote pilot (T10, T16). |
| HR-SAF-018 | no | The wording matches no rule: 150 m is the A3 distance from residential, commercial, industrial and recreational areas, not from crowds (EU947 UAS.OPEN.040). |
| HR-AIR-066 | no | EU rules only say a NOTAM must be issued early enough for those affected to act (unforeseeable events excepted). They give no 7-day figure (EU373 AIS.TR.510). |
| HR-AIR-079 | no | SERA limits flight in restricted areas to the published conditions or a permission; it sets no permission rule for danger areas (SERA.3145). |
| HR-HUM-001 | yes | CCAA adds: check with your doctor or pharmacist whether the medicine affects safe flying (T2,T8). |
| HR-HUM-018 | no | Neither the EU rules nor the CCAA material seen require permission to overfly someone's property in A1; this looks like another country's national rule. Privacy and geographical-zone rules still apply (EU947 UAS.OPEN.020, Art.15). |
| HR-OPS-031 | yes | Checked against the operations-manual layout for EU standard scenarios (specific category) (EU947 Appendix 5). |
| HR-INS-001 | no | 750,000 SDR is the EU minimum where insurance is required, and the figure CCAA gives for flight operations (including private photography). CCAA says no insurance is mandatory for drones under 20 kg flown purely for sport or recreation (EU785 Art.7, REG7-8, FAQ6). |
| HR-NAT-001 | no | EU rules set the minimum insured sum by take-off mass; they say nothing about how premiums are priced (EU785). |
| HR-NAT-013 | yes | The question is framed for Serbia. The substance holds in the EU: area restrictions apply whatever the drone's mass and their activation must be checked (SERA.3145, EU947 Art.15, EU373 ENR 5.2). |
| HR-NAT-020 | yes | The question is framed for Serbia. CCAA gives the same rule for Croatia: protected areas need approval from the institution that manages them (FAQ30). |
| HR-NAT-028 | yes | The question names the Serbian authority; under the GDPR each country's supervisory authority has this role (GDPR Art.51, Art.57). |
| HR-NAT-042 | yes | The question is framed for Serbia; the EU limit that applies in Croatia is the same (EU947 UAS.OPEN.010, T3). |
| HR-NAT-046 | yes | The question is framed for Serbia; EU geographical zones work the same way (EU947 Art.15). |
| HR-NAT-051 | yes | The question is framed for Serbia. In Croatia, zones and their activity are shown on the Croatia Control AMC Portal (EU947 Art.15(3), T5). |
| HR-NAT-054 | yes | CCAA requires the aerodrome operator's consent and also HKZP approval through the AMC portal (T5). |
| HR-NAT-055 | yes | The question is framed for Serbia; the same publication system applies in Croatia (EU373 AIS.TR.330(a), ENR 5.2). |
| HR-NAT-060 | yes | The question is framed for Serbia; the EU rule that applies in Croatia is the same (EU947 UAS.OPEN.010, T3). |
| HR-NAT-066 | yes | The description of class E matches SERA. The remark about how common it is in Serbia was not checked (SERA.6001). |
| HR-NAT-068 | yes | Framed for Serbia; the EU definitions are the same. A prohibited area is marked P (SERA Art.2, SERA.3145). |
| HR-NAT-084 | yes | The question is framed for Serbia; EU states likewise publish their zones digitally (EU947 Art.15(3)). |
| HR-NAT-086 | yes | The question names the Serbian directorate platform. In Croatia use the Croatia Control AMC Portal and published aeronautical information (EU947 Art.15(3), EU373 AIS.TR.330(a)). |
| HR-NAT-093 | yes | The question names the Serbian directorate platform. In Croatia use the Croatia Control AMC Portal and the AIP (EU947 Art.15(3), EU373 ENR 5.1). |
| HR-NAT-109 | yes | The question is framed for Serbia; the EU rules that apply in Croatia also forbid flying over assemblies of people and, without permission, near an emergency response (EU947 Art.4(1)(c), UAS.OPEN.060(3), T1). |
| CAD-010 | no | This describes the person who flies. In EU and CCAA terms that is the remote pilot; the operator is a natural or legal person operating or intending to operate a UAS (EU947 Art.2, T7, FAQ10). |
| CAD-019 | no | EU definition: a UAS is the unmanned aircraft and its control and monitoring unit. A, B and D all contain that; the extra wording about programming comes from the Serbian definition (EU947 Art.2(1)). |
| CAD-130 | yes | In CCAA/EU terms this duty falls on the remote pilot (T2,T7). |

## Questions marked as Serbian rules

These rest on Serbian law, procedures, categories or places. Their Serbian answers were **not** checked for correctness. Where something different applies in Croatia, the note under the question says so, and sections 10 and 11 of the question file open with a list of the main differences.

| Why | Questions |
|---|---|
| Serbian flight areas I-IV do not exist in EU rules. | REG-042, REG-075, REG-103, REG-121, SAF-004, SAF-010, SAF-023, AIR-077, CAD-011–018 |
| Serbian categories 1-4 do not exist in EU rules; the EU uses classes C0-C6. | REG-072, REG-077, REG-099, REG-110, REG-113, REG-118, REG-137, REG-149, CAD-029, CAD-033–034, CAD-038–039, CAD-043–044, CAD-048 |
| Serbian classification. EU classes C0-C6 are set by take-off mass together with technical requirements (EU 2019/945). | REG-078 |
| Serbian definition of a model aircraft. | REG-091, REG-136, CAD-006–007 |
| Serbian rule about the administrative line with Kosovo. | REG-095, NAT-048, CAD-065–066 |
| Serbian airspace-allocation procedure. | REG-112, REG-119, AIR-065, HUM-013, HUM-024, NAT-038, NAT-043, NAT-047, NAT-056, NAT-102, NAT-116, CAD-080–081, CAD-083–088 |
| Serbian airspace-allocation concept. | REG-134 |
| Serbian categories. The EU uses categories open, specific and certified, and classes C0-C6. | REG-144, CAD-028 |
| Wording from Serbian law. EU rules do not list permitted purposes like this. | REG-146–147, CAD-025–026 |
| Serbian police notification procedure. | SAF-024, NAT-059, NAT-088, NAT-097, CAD-070–072, CAD-099 |
| Serbian wording. EU open category: no carriage of dangerous goods and no dropping of material; carrying people belongs to the certified category; animals are not mentioned. | AIR-044, CAD-113 |
| Serbian definition. | AIR-047, CAD-061 |
| Serbian definition. In Croatia the zones around aerodromes are set as UAS geographical zones (see the HKZP rules on CCAA pages). | AIR-067 |
| Asks about Serbian law. The principle is the same under Croatian rules: where insurance is mandatory, the operator must hold it (see INS-001, INS-009 and INS-015 for when it is mandatory). | INS-006 |
| Serbian airspace-management rules. | NAT-002, NAT-040, NAT-120, CAD-089–091 |
| Serbian rule. In the EU open category dropping material is not allowed at all, while payload is allowed within the maximum take-off mass. | NAT-003 |
| Serbian airspace-management unit (SMATSA). | NAT-004 |
| Serbian rule. In Croatia, occurrences are reported to CCAA (HACZ) within 72 hours. | NAT-005 |
| Serbian rule. For Croatian aerodrome zones see the HKZP rules on CCAA pages. | NAT-007, NAT-045, CAD-060, CAD-063 |
| Serbian category limits. | NAT-008, NAT-014, NAT-027, NAT-039, NAT-052, NAT-057–058, NAT-117, CAD-032, CAD-037, CAD-042, CAD-047 |
| Serbian rule on distance from the operator. | NAT-009 |
| Refers to a directorate platform and zone symbols that are not part of Croatian rules. | NAT-010 |
| Serbian category limits. EU open category: 120 m. | NAT-011, NAT-015, NAT-017, CAD-031, CAD-036, CAD-041, CAD-046 |
| Serbian provider (SMATSA). In Croatia aeronautical information comes from Croatia Control. | NAT-012 |
| Serbian airspace. | NAT-016 |
| Serbian categories and flight areas. | NAT-018, NAT-034, NAT-050, NAT-061, NAT-071–072, NAT-118–119, CAD-100–107 |
| Serbian procedure. Croatia: requests for the zones needing manual approval go through the HKZP AMC portal at least 7 days ahead. | NAT-019 |
| Serbian rule. | NAT-022 |
| Serbian category limits. EU open category: visual line of sight. | NAT-023, CAD-030, CAD-035, CAD-040, CAD-045 |
| Serbian rule. EU distances depend on subcategory A1, A2 or A3. | NAT-024 |
| Serbian distance rule. EU distances depend on subcategory (A2: 30 m, or 5 m in low-speed mode). | NAT-026, CAD-096–097 |
| Asks about Serbia, and Croatia differs: no insurance is mandatory for drones under 20 kg flown purely for sport or recreation (CCAA FAQ6). | NAT-029 |
| Serbian rule. EU open category: 120 m. | NAT-032, NAT-074, NAT-101, NAT-121, CAD-057–059 |
| Serbian authorisation procedure. | NAT-033, NAT-041, NAT-067, NAT-087, NAT-090, NAT-105, CAD-118–123 |
| Serbian criminal law. | NAT-035 |
| Asks about Serbian airspace. In Croatia, drone flights in a control zone need HKZP approval through the AMC portal. | NAT-036 |
| Serbian aerodrome codes. | NAT-037, CAD-067 |
| Serbian rule on indoor flights. | NAT-049, CAD-004 |
| Serbian list of prohibitions. | NAT-053, NAT-069, NAT-122, CAD-114–117 |
| Serbian provider (SMATSA). | NAT-062, NAT-070, NAT-079, NAT-082, NAT-110, CAD-069, CAD-078–079, CAD-082, CAD-133–134 |
| Serbian rulebook distances from roads, railways and waterways. | NAT-063 |
| Asks about airspace classes in Serbia. | NAT-064 |
| Serbian aircraft registration documents. | NAT-065, CAD-054 |
| Serbian list of operator duties. | NAT-073, NAT-077, CAD-131–132 |
| Serbian rule. In Croatia, night flights in the open category are allowed with a flashing green light (CCAA FAQ19, UAS.OPEN.060(2)(g)). | NAT-075 |
| Scope of the Serbian rulebook. | NAT-076, CAD-003 |
| Serbian definition. EU definition: night runs from the end of evening civil twilight to the start of morning civil twilight (SERA Art.2, EU947 Art.2). | NAT-078 |
| Serbian aerodromes. | NAT-080, CAD-068 |
| Serbian rule for military and mixed aerodromes. | NAT-081, CAD-064 |
| Serbian aircraft registration rules. EU registration applies to the operator (EU947 Art.14). | NAT-083, NAT-092, NAT-104, CAD-049–052 |
| Serbian radio regulator (RATEL). | NAT-085 |
| Serbian prohibited zone (Belgrade). | NAT-089, CAD-108 |
| Serbian list of documents to carry. | NAT-091, CAD-142 |
| Wording from the Serbian rulebook. | NAT-095, NAT-100, CAD-055, CAD-124–126, CAD-138–139 |
| Serbian occurrence reporting rule. In Croatia, occurrences are reported to CCAA (HACZ) within 72 hours. | NAT-096, CAD-135–137 |
| Asks about Serbian airspace. | NAT-098 |
| Asks about the Serbian rulebook. CCAA's no-overflight list for Croatia includes prisons and industrial plants, among others (T1). | NAT-099 |
| Serbian categories and authorisation conditions. | NAT-103 |
| Serbian rule on distance from the operator. EU open category: visual line of sight. | NAT-106, CAD-092–093 |
| List of Serbian laws. | NAT-107, CAD-002 |
| Asks about Serbian airspace. In Croatia, drone flights in a control zone need HKZP approval through the AMC portal; the open category limit is 120 m. | NAT-108 |
| Serbian distance rule. See CCAA's no-overflight list for Croatia (T1). | NAT-111, CAD-098 |
| Serbian authorisation rule. EU rules on overflying people depend on subcategory and class; assemblies may never be overflown in the open category. | NAT-112, CAD-094–095 |
| Serbian medical fitness rules. | NAT-113 |
| Serbian aerial photography approval. | NAT-114, CAD-005 |
| Serbian rule. In Croatia, night flights in the open category are allowed with a flashing green light (CCAA FAQ19). | NAT-115, CAD-109, CAD-112 |
| Serbian age and medical rules. EU minimum age in the open category is 16, with exceptions (EU947 Art.9). | NAT-123, CAD-140–141 |
| Serbian classification. EU classes C0-C6 are set by take-off mass together with technical requirements. | CAD-027 |
| Serbian aircraft registration rules. | CAD-053 |
| Serbian definition. In Croatia the zones around aerodromes are set as UAS geographical zones (T5). | CAD-062 |
| Serbian airspace-allocation procedure. EU open category limit: 120 m; for Croatian aerodrome zones see the HKZP rules on CCAA pages. | CAD-073–077 |

## Questions the rules do not settle: general-knowledge review

Neither the CCAA material nor the regulations read here settle these 178 questions. On 2026-12-03 Claude reviewed each one from its own general knowledge. **No source stands behind these marks**, so treat them as a second opinion, not as a verification.

| Section | Not settled | 🔷 Likely correct | ⚠️ Doubtful | ❔ Uncertain |
|---|---|---|---|---|
| 1 Aviation regulation | 42 | 38 | 0 | 4 |
| 2 Air safety | 3 | 2 | 0 | 1 |
| 3 Airspace restrictions | 25 | 19 | 0 | 6 |
| 4 Human performance | 14 | 13 | 0 | 1 |
| 5 Operational procedures | 17 | 16 | 0 | 1 |
| 6 UAS general knowledge | 57 | 55 | 1 | 1 |
| 7 Privacy and data protection | 5 | 5 | 0 | 0 |
| 8 Insurance | 4 | 3 | 0 | 1 |
| 9 Security | 6 | 6 | 0 | 0 |
| 10 Serbian national rules | 3 | 3 | 0 | 0 |
| 11 Serbian CAD sample test | 2 | 1 | 0 | 1 |
| **Total** | **178** | **161** | **1** | **16** |

### Doubtful and uncertain

| Question | Mark | Suggested | Note |
|---|---|---|---|
| HR-REG-051 | ❔ uncertain | A | No option fits cleanly. |
| HR-REG-081 | ❔ uncertain | D | Fixed obstacle lights are often red only, and flashing white lights are used on some obstacles, so B or D could be intended. |
| HR-REG-107 | ❔ uncertain | D | All options are Serbian-style definitions; none matches the EU definition of an operator. |
| HR-REG-129 | ❔ uncertain | D | This resembles a German national rule of 100 m beside motorways and railways. I know of no EU-wide figure. |
| HR-SAF-018 | ❔ uncertain | D | No option rests on a rule I know. |
| HR-AIR-008 | ❔ uncertain | A | Symbol colours depend on the legend of the chart in use, which I do not know well enough. |
| HR-AIR-010 | ❔ uncertain | A | The other options are implausible, but I am not sure of this chart convention. |
| HR-AIR-027 | ❔ uncertain | C | I am not sure of this chart convention. Compare AIR-061, which reads a number such as 13000 as the highest drop altitude. |
| HR-AIR-037 | ❔ uncertain | B | Symbol colours depend on the legend of the chart in use, which I do not know well enough. |
| HR-AIR-048 | ❔ uncertain | A | Airspace line colours depend on the legend of the chart in use, which I do not know well enough. |
| HR-AIR-079 | ❔ uncertain | B | B suits restricted areas. A danger area does not by itself require a permission. |
| HR-HUM-018 | ❔ uncertain | A | This resembles a German national rule on flying over residential property. I know of no EU-wide consent rule. |
| HR-OPS-001 | ❔ uncertain | A | Limits on transmitter power and permitted use are standard. A general cap on the amount of data (3) is doubtful unless duty-cycle limits are meant, so D could be intended. |
| HR-UAS-009 | ❔ uncertain | C | Terrain also blocks GPS signals, but no option combines it only with real causes. |
| HR-UAS-060 | ⚠️ doubtful, C looks better | D | The deliberate degradation of GPS by the USA (Selective Availability) was switched off in 2000. Terrain blocks satellite signals and does affect accuracy. |
| HR-INS-001 | ❔ uncertain | B | For a pure hobby drone under 20 kg, C may be what applies: Regulation 785/2004 Art. 2(2)(b) leaves out model aircraft under 20 kg. |
| CAD-010 | ❔ uncertain | A | All options are Serbian-style definitions; none matches the EU definition of an operator. |

### Likely correct, with a remark

| Question | Remark |
|---|---|
| HR-REG-132 | This means no height or position sensors; the gyroscopes of a multirotor still work in manual mode. |
| HR-REG-150 | B is the most complete of the options. |
| HR-AIR-066 | I recall ICAO guidance asking for at least seven days' notice of planned activities. |
| HR-OPS-002 | Strictly, this is the height above the take-off point. |
| HR-UAS-004 | Four satellites give a full 3D position; three are enough for latitude and longitude only (see UAS-033). |
| HR-NAT-001 | Insurers also look at the type of use and the sum insured, but this is the only sensible option. |
| CAD-019 | A is the most complete of the options. |

### Likely correct

| Section | Questions |
|---|---|
| 1 Aviation regulation | REG-001, REG-010, REG-013–014, REG-021–023, REG-026–027, REG-029, REG-031, REG-036–037, REG-040, REG-054, REG-056, REG-068, REG-070, REG-073–074, REG-083, REG-085, REG-090, REG-093, REG-097, REG-101, REG-116, REG-120, REG-122, REG-124–125, REG-132, REG-139, REG-141, REG-145, REG-148, REG-150, REG-152 |
| 2 Air safety | SAF-020, SAF-022 |
| 3 Airspace restrictions | AIR-009, AIR-011–012, AIR-015, AIR-017, AIR-020, AIR-028, AIR-030–031, AIR-035, AIR-049, AIR-053, AIR-057–058, AIR-061–062, AIR-066, AIR-069, AIR-073 |
| 4 Human performance | HUM-002, HUM-004, HUM-006–012, HUM-015–016, HUM-019–020 |
| 5 Operational procedures | OPS-002–003, OPS-005–006, OPS-012, OPS-014, OPS-021, OPS-023, OPS-025–027, OPS-029–030, OPS-034, OPS-036, OPS-038 |
| 6 UAS general knowledge | UAS-001–002, UAS-004–005, UAS-007–008, UAS-010, UAS-013, UAS-015–021, UAS-023, UAS-025–031, UAS-033–036, UAS-038–039, UAS-041–045, UAS-047–049, UAS-051, UAS-054–058, UAS-062–068, UAS-070–074 |
| 7 Privacy and data protection | PRV-013, PRV-016, PRV-021, PRV-025, PRV-033 |
| 8 Insurance | INS-002, INS-008, INS-016 |
| 9 Security | SEC-002–004, SEC-008, SEC-010, SEC-012 |
| 10 Serbian national rules | NAT-001, NAT-006, NAT-031 |
| 11 Serbian CAD sample test | CAD-019 |

## Limits of this check

- **General-knowledge marks are unverified.** A 🔷 can be wrong.
- **Some CCAA material is dated** (2019–2020) and does not fully agree with itself or with the current EU text. For example, course page 7 lists only C3/C4 for A3, while the current regulation (EU947 UAS.OPEN.040) and the CCAA summary table also allow C2 and privately built drones under 25 kg. Where they differ, rely on the current EU text.
- **Some checks go beyond A1/A3 material.** Airspace and publication questions were checked against the EU air traffic rules (SERA, EU373), and a few procedure questions against specific-category provisions (EU947 Appendix 5, UAS.SPEC.050). A checkmark there says the answer matches EU rules, not that the exam asks it.
- **The Serbian-rule tag is a judgement.** Some tagged questions touch topics the EU also regulates.
- All judgements were made by Claude and have not been reviewed by CCAA or a second person.

## Source codes

| Code | Source |
|---|---|
| EU947 | [Implementing Regulation (EU) 2019/947, rules and procedures for drone operations](https://eur-lex.europa.eu/legal-content/HR/TXT/?uri=CELEX:02019R0947-20250501) (consolidated version 20250501) |
| EU945 | [Delegated Regulation (EU) 2019/945, drone classes and requirements](https://eur-lex.europa.eu/legal-content/HR/TXT/?uri=CELEX:02019R0945-20250624) (consolidated version 20250624) |
| SERA | [Implementing Regulation (EU) No 923/2012, rules of the air](https://eur-lex.europa.eu/legal-content/HR/TXT/?uri=CELEX:02012R0923-20250501) (consolidated version 20250501) |
| EU373 | [Implementing Regulation (EU) 2017/373, air traffic services and aeronautical information](https://eur-lex.europa.eu/legal-content/HR/TXT/?uri=CELEX:02017R0373-20261004) (consolidated version 20261004) |
| GDPR | [Regulation (EU) 2016/679, data protection](https://eur-lex.europa.eu/legal-content/HR/TXT/?uri=CELEX:02016R0679-20160504) (consolidated version 20160504) |
| EU785 | [Regulation (EC) No 785/2004, aviation insurance](https://eur-lex.europa.eu/legal-content/HR/TXT/?uri=CELEX:02004R0785-20200730) (consolidated version 20200730) |
| EU376 | [Regulation (EU) No 376/2014, occurrence reporting](https://eur-lex.europa.eu/legal-content/HR/TXT/?uri=CELEX:02014R0376-20180911) (consolidated version 20180911) |
| EU1139 | [Regulation (EU) 2018/1139, basic aviation regulation](https://eur-lex.europa.eu/legal-content/HR/TXT/?uri=CELEX:02018R1139-20260802) (consolidated version 20260802) |
| T1–T21 | CCAA course page N: `https://www.ccaa.hr/N`, for example [T3](https://www.ccaa.hr/3) |
| REG*n* | [CCAA regulatory overview](http://www.ccaa.hr/file_inline.php?file=638fd62915172c429e101c3e9410af3f078), page *n* |
| SAZ | [CCAA summary table of requirements under EU 2019/947](https://www.ccaa.hr/file/1757f949d79fb3129c98c2d4beaa16355568) |
| FAQ*n* | [CCAA drone questions and answers](https://www.ccaa.hr/faq-25020), question *n* |
| UP | [CCAA UAS-UPUTE-005](https://www.ccaa.hr/file/2331c96434a5e1e950170b3f47975258ab14) |
| LEAF | [CCAA drone safety leaflet](https://www.ccaa.hr/file/9821506b66a084a9b61a1e8535a38651822) |
| HOWTO | [CCAA: Želim letjeti dronom – što moram napraviti?](https://www.ccaa.hr/zelim-letjeti-dronom-sto-moram-napraviti-35513) |
| CCAA-REG | [CCAA: Letenje dronom](https://www.ccaa.hr/letenje-dronom-98073) |

"T5 (dijagram)" refers to the airport geographical-zone diagram on course page 5. "HKZP" is Croatia Control.

## Verified questions and their sources

### 1 Aviation regulation

| Question | Answer | Sources |
|---|---|---|
| HR-REG-002 | D | GDPR Art.5(1)(c) |
| HR-REG-003 | A | T3 |
| HR-REG-004 | D | GDPR Art.5(1)(e)-(f), Art.32 |
| HR-REG-005 | D | T3,T5 |
| HR-REG-006 | D | T7,T12 |
| HR-REG-007 | B | T3 |
| HR-REG-008 | B | SERA Art.2, SERA.9001(a), SERA.10001(a) |
| HR-REG-009 | D | EU947 UAS.OPEN.050(3), UAS.OPEN.060(1)(a) |
| HR-REG-011 | A | SERA.3210(c)(2) |
| HR-REG-012 | B | SERA Art.2, SERA.3145 |
| HR-REG-015 | D | T2,T14 |
| HR-REG-016 | B | T5 (dijagram) |
| HR-REG-017 | C | SERA.3210(c)(3) |
| HR-REG-018 | A | T12 |
| HR-REG-019 | B | GDPR Art.5(1)(f), Art.32 |
| HR-REG-020 | B | T17,LEAF |
| HR-REG-024 | B | T19,FAQ35,FAQ36 |
| HR-REG-025 | C | T12 |
| HR-REG-028 | B | EU947 UAS.OPEN.060(1)(e), T14 |
| HR-REG-030 | A | T15 |
| HR-REG-032 | A | T3,REG3 |
| HR-REG-033 | A | T15,T3 |
| HR-REG-034 | D | T12,T14 |
| HR-REG-035 | B | T9,T11 |
| HR-REG-038 | B | T8 |
| HR-REG-039 | C | T2, T7, EU947 UAS.OPEN.060(1)(d) |
| HR-REG-041 | C | T8 |
| HR-REG-043 | A | T12 |
| HR-REG-044 | A | EU947 Art.20 |
| HR-REG-045 | B | EU947 UAS.OPEN.050(1) |
| HR-REG-046 | C | GDPR Art.5(1)(f), Art.32 |
| HR-REG-047 | C | T10 |
| HR-REG-048 | B | GDPR Art.5(1)(c), CCAA-REG |
| HR-REG-049 | B | T4,T16 |
| HR-REG-050 | B | EU376 Art.1 |
| HR-REG-052 | B | T1,T10 |
| HR-REG-053 | C | EU376 Art.1, Art.13 |
| HR-REG-055 | C | REG23,FAQ17 |
| HR-REG-057 | C | T5 |
| HR-REG-058 | B | SERA Art.2 (altitude) |
| HR-REG-059 | C | T10,UP |
| HR-REG-060 | A | T3,T10 |
| HR-REG-061 | C | T2 |
| HR-REG-062 | B | SERA Art.2 (apron) |
| HR-REG-063 | C | T10,UP |
| HR-REG-064 | C | EU1139 Art.3(30) |
| HR-REG-065 | C | T3,T7 |
| HR-REG-066 | C | REG8,FAQ35 |
| HR-REG-067 | B | T11 |
| HR-REG-069 | B | EU373 AIP contents, ENR 5.4 |
| HR-REG-071 | A | T17 |
| HR-REG-076 | B | T15 |
| HR-REG-079 | A | T16 |
| HR-REG-080 | A | T3,T11 |
| HR-REG-082 | C | T1,T3 |
| HR-REG-084 | A | T2,T11 |
| HR-REG-086 | D | REG23-30 |
| HR-REG-087 | C | T3 |
| HR-REG-088 | B | T15,FAQ25 |
| HR-REG-089 | A | EU373 AIS.TR.330(a) |
| HR-REG-092 | D | T15 |
| HR-REG-094 | B | T3,UP |
| HR-REG-096 | D | T2,T3 |
| HR-REG-098 | D | T2,T8 |
| HR-REG-100 | C | T17,T18,LEAF |
| HR-REG-102 | D | T16 |
| HR-REG-104 | D | T3 |
| HR-REG-105 | D | FAQ4,T19 |
| HR-REG-106 | D | EU373 AIP contents, GEN 3.6 |
| HR-REG-108 | C | T5,T10 |
| HR-REG-109 | B | T3,T16 |
| HR-REG-111 | A | EU373 definitions |
| HR-REG-114 | B | EU373 AIP contents, ENR 5.6 |
| HR-REG-115 | C | T3,FAQ21 |
| HR-REG-117 | C | T15 |
| HR-REG-126 | C | T15 |
| HR-REG-127 | B | T12 |
| HR-REG-128 | C | T15,T3,T10 |
| HR-REG-130 | C | T3,T7 |
| HR-REG-131 | C | T3 |
| HR-REG-133 | B | EU373 |
| HR-REG-135 | B | EU373 |
| HR-REG-138 | C | T12,T2 |
| HR-REG-140 | D | T4,T5,T10 |
| HR-REG-142 | A | T7,T8 |
| HR-REG-143 | A | SERA Art.2 (heading) |
| HR-REG-151 | A | T10, T16 |

### 2 Air safety

| Question | Answer | Sources |
|---|---|---|
| HR-SAF-001 | D | T3,T2 |
| HR-SAF-002 | A | T3,T7 |
| HR-SAF-003 | C | T3,REG32 |
| HR-SAF-005 | B | T2,T4 |
| HR-SAF-006 | D | T3 |
| HR-SAF-007 | A | T3,T4 |
| HR-SAF-008 | A | T11 |
| HR-SAF-009 | A | T3 |
| HR-SAF-012 | C | T3 |
| HR-SAF-013 | D | GDPR Art.4(1), Art.25 |
| HR-SAF-014 | D | T3,T7 |
| HR-SAF-015 | A | T5,FAQ9 |
| HR-SAF-016 | C | T7,T9 |
| HR-SAF-017 | B | T3,T4 |
| HR-SAF-019 | B | T11 |
| HR-SAF-021 | D | REG3,FAQ18 |

### 3 Airspace restrictions

| Question | Answer | Sources |
|---|---|---|
| HR-AIR-001 | D | T3 |
| HR-AIR-002 | D | SERA Art.2 |
| HR-AIR-003 | B | T5 |
| HR-AIR-004 | C | T5 (dijagram) |
| HR-AIR-005 | A | EU373 aeronautical data catalogue |
| HR-AIR-006 | B | T5,REG9 |
| HR-AIR-007 | B | T5 (dijagram) |
| HR-AIR-013 | D | T4,T5 |
| HR-AIR-014 | D | T5 |
| HR-AIR-016 | B | SERA Art.2 (restricted area) |
| HR-AIR-018 | D | T5,REG8 |
| HR-AIR-019 | C | SERA Art.2 (manoeuvring area) |
| HR-AIR-021 | C | EU373 AD 2.2 |
| HR-AIR-022 | B | T5 (dijagram) |
| HR-AIR-023 | C | EU373 AIP contents, ENR 5.1 |
| HR-AIR-024 | A | EU373 AIS.TR.305 |
| HR-AIR-025 | D | SERA.3145 |
| HR-AIR-026 | D | EU373 aeronautical data catalogue |
| HR-AIR-029 | C | EU373 definitions (AFIS unit) |
| HR-AIR-032 | D | EU373 AD 2.2 and WGS-84 requirement |
| HR-AIR-033 | D | T5,FAQ20 |
| HR-AIR-034 | D | EU373 aeronautical data catalogue |
| HR-AIR-036 | A | SERA Art.2 (restricted area) |
| HR-AIR-038 | C | SERA Art.2 (restricted area) |
| HR-AIR-039 | D | EU373 AIS.TR.330(a), ENR 5.1 |
| HR-AIR-040 | B | REG23-30,T5 |
| HR-AIR-041 | A | SERA.6001 |
| HR-AIR-042 | B | SERA Art.2 (controlled aerodrome) |
| HR-AIR-043 | D | SERA Art.2 (control zone) |
| HR-AIR-045 | A | SERA.6001 |
| HR-AIR-046 | B | EU947 Art.15(3) |
| HR-AIR-050 | D | SERA.3145, FAQ |
| HR-AIR-051 | B | T5 |
| HR-AIR-052 | A | REG23-30 |
| HR-AIR-054 | B | EU373 AIP contents, ENR 5.1 |
| HR-AIR-055 | A | SERA Art.2 (prohibited area) |
| HR-AIR-056 | A | SERA Art.2 (controlled airspace) |
| HR-AIR-059 | C | EU373 aeronautical data catalogue |
| HR-AIR-063 | C | EU373 definitions (AFIS unit) |
| HR-AIR-064 | A | SERA Art.2 (danger area) |
| HR-AIR-068 | B | SERA.6001, SERA.9001, SERA.10001 |
| HR-AIR-070 | B | EU373 aeronautical data catalogue |
| HR-AIR-071 | C | SERA Art.2 (prohibited area) |
| HR-AIR-072 | D | SERA.6001 |
| HR-AIR-074 | C | SERA Art.2 (control zone), SERA.6001 |
| HR-AIR-075 | D | EU373 AIP contents, ENR 5.1 |
| HR-AIR-076 | A | EU373 definitions (NOTAM, AIP supplement) |
| HR-AIR-078 | A | SERA Art.2 (prohibited area) |

### 4 Human performance

| Question | Answer | Sources |
|---|---|---|
| HR-HUM-001 | D | T2,T8 |
| HR-HUM-003 | A | T8,T2 |
| HR-HUM-005 | A | T3 |
| HR-HUM-014 | B | T10, T16 |
| HR-HUM-017 | C | T11 |
| HR-HUM-021 | B | T8 |
| HR-HUM-022 | A | T3 |
| HR-HUM-023 | B | EU947 UAS.OPEN.060(2)(a), T8 |

### 5 Operational procedures

| Question | Answer | Sources |
|---|---|---|
| HR-OPS-004 | B | T5,T7 |
| HR-OPS-007 | C | T10 |
| HR-OPS-008 | B | T3 |
| HR-OPS-009 | D | T4,T16 |
| HR-OPS-010 | C | T2,T10 |
| HR-OPS-011 | B | T15,REG23-30 |
| HR-OPS-013 | B | T2,T14 |
| HR-OPS-015 | B | EU947 Appendix 5, EU945 manufacturer instructions |
| HR-OPS-016 | A | T10 |
| HR-OPS-017 | C | EU947 Appendix 5 |
| HR-OPS-018 | D | T10,T14 |
| HR-OPS-019 | D | T16 |
| HR-OPS-020 | C | T10,T2 |
| HR-OPS-022 | B | FAQ19 |
| HR-OPS-024 | A | T2,T10 |
| HR-OPS-028 | A | EU947 UAS.SPEC.050 |
| HR-OPS-031 | D | EU947 Appendix 5 |
| HR-OPS-032 | A | T10 |
| HR-OPS-033 | A | T4,T10 |
| HR-OPS-035 | D | T11,T2 |
| HR-OPS-037 | C | T15 |
| HR-OPS-039 | A | T3 |

### 6 UAS general knowledge

| Question | Answer | Sources |
|---|---|---|
| HR-UAS-003 | A | T9,T10 |
| HR-UAS-006 | D | T11 |
| HR-UAS-011 | B | GDPR Art.4(1) |
| HR-UAS-012 | C | T10 |
| HR-UAS-014 | A | T15 |
| HR-UAS-022 | D | T12, T16 |
| HR-UAS-024 | C | T11,T2 |
| HR-UAS-032 | B | T10,T13 |
| HR-UAS-037 | A | T16 |
| HR-UAS-040 | B | T2,T10 |
| HR-UAS-046 | D | T12,T16 |
| HR-UAS-050 | D | T16,T10 |
| HR-UAS-052 | B | T15,T11 |
| HR-UAS-053 | A | T2,T10 |
| HR-UAS-059 | A | T12,T16 |
| HR-UAS-061 | B | T12,T16 |
| HR-UAS-069 | B | T15 |

### 7 Privacy and data protection

| Question | Answer | Sources |
|---|---|---|
| HR-PRV-001 | A | T17 |
| HR-PRV-002 | B | T18 |
| HR-PRV-003 | C | T18,LEAF |
| HR-PRV-004 | A | T2,T16 |
| HR-PRV-005 | B | GDPR Art.4(1) |
| HR-PRV-006 | B | GDPR Art.4(1) |
| HR-PRV-007 | C | LEAF |
| HR-PRV-008 | C | GDPR Art.5(1)(f), Art.32 |
| HR-PRV-009 | C | T17,LEAF |
| HR-PRV-010 | C | EU947 Art.2 (VLOS), UAS.OPEN.050(3), T9 |
| HR-PRV-011 | B | GDPR Art.5(1)(b) |
| HR-PRV-012 | D | GDPR Art.5(1)(c), Art.13 |
| HR-PRV-014 | A | T17 |
| HR-PRV-015 | B | GDPR Art.5(1)(e), Art.17 |
| HR-PRV-017 | B | T18,LEAF |
| HR-PRV-018 | A | T17 |
| HR-PRV-019 | C | GDPR Art.12(1) |
| HR-PRV-020 | B | GDPR Art.6(1)(f), Art.8 |
| HR-PRV-022 | A | T17 |
| HR-PRV-023 | C | T17,T18,LEAF |
| HR-PRV-024 | B | GDPR Art.5(1)(e) |
| HR-PRV-026 | A | GDPR Art.5(1)(b), Art.6(4) |
| HR-PRV-027 | D | T18,LEAF |
| HR-PRV-028 | D | T18,LEAF |
| HR-PRV-029 | A | T17,LEAF |
| HR-PRV-030 | A | T17,LEAF |
| HR-PRV-031 | A | GDPR Art.5(1)(c), Art.25 |
| HR-PRV-032 | A | EU947 UAS.OPEN.060(2) |

### 8 Insurance

| Question | Answer | Sources |
|---|---|---|
| HR-INS-003 | C | FAQ4,SAZ |
| HR-INS-004 | A | FAQ6 |
| HR-INS-005 | A | T5,FAQ6 |
| HR-INS-007 | B | FAQ4,SAZ |
| HR-INS-010 | B | T19,FAQ36 |
| HR-INS-011 | A | T19 |
| HR-INS-012 | D | T19 |
| HR-INS-013 | C | T19,FAQ6 |
| HR-INS-014 | A | T19 |

### 9 Security

| Question | Answer | Sources |
|---|---|---|
| HR-SEC-001 | C | T20 |
| HR-SEC-005 | B | GDPR Art.32(1)(a) |
| HR-SEC-006 | A | GDPR Art.5(1)(f), Art.32 |
| HR-SEC-007 | D | GDPR Art.32, Art.33 |
| HR-SEC-009 | D | SERA signals |
| HR-SEC-011 | C | T20 |
| HR-SEC-013 | C | T15 |

### 10 Serbian national rules

| Question | Answer | Sources |
|---|---|---|
| HR-NAT-013 | D | SERA.3145, EU947 Art.15, EU373 ENR 5.2 |
| HR-NAT-020 | C | FAQ30 |
| HR-NAT-021 | B | EU785 Art.4(2) |
| HR-NAT-025 | D | T19 |
| HR-NAT-028 | C | GDPR Art.51, Art.57 |
| HR-NAT-030 | B | T16 |
| HR-NAT-042 | D | EU947 UAS.OPEN.010, T3 |
| HR-NAT-044 | C | EU373 AD 2.2 |
| HR-NAT-046 | B | EU947 Art.15 |
| HR-NAT-051 | D | EU947 Art.15(3), T5 |
| HR-NAT-054 | A | T5 |
| HR-NAT-055 | C | EU373 AIS.TR.330(a), ENR 5.2 |
| HR-NAT-060 | B | EU947 UAS.OPEN.010, T3 |
| HR-NAT-066 | D | SERA.6001 |
| HR-NAT-068 | B | SERA Art.2, SERA.3145 |
| HR-NAT-084 | A | EU947 Art.15(3) |
| HR-NAT-086 | B | EU947 Art.15(3), EU373 AIS.TR.330(a) |
| HR-NAT-093 | D | EU947 Art.15(3), EU373 ENR 5.1 |
| HR-NAT-094 | D | SERA Art.2 (control area, TMA), SERA.6001 |
| HR-NAT-109 | D | EU947 Art.4(1)(c), UAS.OPEN.060(3), T1 |

### 11 Serbian CAD sample test

| Question | Answer | Sources |
|---|---|---|
| CAD-001 | A | EU1139 Art.3(30) |
| CAD-008 | A | T3 |
| CAD-009 | A | T3 |
| CAD-020 | A | EU373 AD 2.2 and WGS-84 requirement |
| CAD-021 | A | EU373 AD 2.2 and WGS-84 requirement |
| CAD-022 | A | EU373 |
| CAD-023 | A | EU373 AD 2.2 |
| CAD-056 | A | T16 |
| CAD-110 | A | T3 |
| CAD-111 | A | T3 |
| CAD-127 | A | T2,T7 |
| CAD-128 | A | T2,T16 |
| CAD-129 | A | T16 |
| CAD-130 | A | T2,T7 |
