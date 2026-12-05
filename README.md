# ⚡ ELEKTRO-SULTAN – Formler for elektrofag

Enkle forklaringer og regneeksempler for elever på **Vg1 Elektro og datateknologi**, **Vg2 Elenergi og ekom** og **Vg3 / lærling**. Alle formler med ett regneeksempel, steg for steg.

> Formlene er de vanlige i lærebøkene. Sjekk alltid krav og grenseverdier mot **NEK 400** og læreboka di.

---

## Innhold

1. [Ohms lov](#1-ohms-lov)
2. [Effektloven](#2-effektloven)
3. [Serie- og parallellkobling](#3-serie--og-parallellkobling)
4. [Resistans i en leder](#4-resistans-i-en-leder)
5. [Spenningsfall](#5-spenningsfall)
6. [Vekselstrøm og cos φ](#6-vekselstrøm-og-cos-φ)
7. [Trefase](#7-trefase)
8. [Energi og strømregning](#8-energi-og-strømregning)

---

## Symboler

| Symbol | Betyr | Enhet |
|---|---|---|
| U | Spenning | volt (V) |
| I | Strøm | ampere (A) |
| R | Resistans | ohm (Ω) |
| P | Aktiv effekt | watt (W) |
| S | Tilsynelatende effekt | voltampere (VA) |
| Q | Reaktiv effekt | var |
| W | Energi | wattimer (Wh) eller kWh |
| ρ | Resistivitet | Ω·mm²/m |
| L | Lengde på kabelen | meter (m) |
| A | Tverrsnitt | mm² |

---

## 1. Ohms lov

```
U = R · I        I = U / R        R = U / I
```

**Huskeregel:** Tegn en trekant med **U** øverst og **R · I** nederst. Dekk over det du skal finne.

**Eksempel:** En motstand på 46 Ω kobles til 230 V. Hvor stor blir strømmen?
`I = U / R = 230 V / 46 Ω = 5 A`

---

## 2. Effektloven

```
P = U · I        P = R · I²        P = U² / R
```

**Eksempel:** En vannkoker er merket 2000 W / 230 V.
- Strøm: `I = P / U = 2000 / 230 ≈ 8,7 A`
- Resistans: `R = U² / P = 230² / 2000 ≈ 26,5 Ω`

---

## 3. Serie- og parallellkobling

**Serie** (etter hverandre): samme strøm gjennom alle.
```
R_tot = R1 + R2 + R3 + ...
```

**Parallell** (ved siden av hverandre): samme spenning over alle.
```
1 / R_tot = 1 / R1 + 1 / R2 + 1 / R3 + ...
```
To motstander i parallell: `R_tot = (R1 · R2) / (R1 + R2)`

**Eksempel:** 10 Ω og 40 Ω i parallell:
`R_tot = (10 · 40) / (10 + 40) = 400 / 50 = 8 Ω`

> Tips: I parallell blir total resistans alltid **mindre** enn den minste motstanden.

---

## 4. Resistans i en leder

```
R = ρ · L / A
```

| Materiale | ρ ved 20 °C (Ω·mm²/m) |
|---|---|
| Kobber (Cu) | 0,0175 |
| Aluminium (Al) | ca. 0,028 |

Resistansen øker når lederen blir varm. Læreboka eller NEK 400 kan bruke en høyere verdi for driftstemperatur.

**Eksempel:** 30 m kobberleder, 2,5 mm²:
`R = 0,0175 · 30 / 2,5 = 0,21 Ω`

---

## 5. Spenningsfall

Strømmen går **fram og tilbake**, så i enfase regner vi med **to** ledere (2 · L).

**Enfase (ren resistiv last, cos φ = 1):**
```
ΔU = 2 · ρ · L · I / A
ΔU % = ΔU / U · 100
```

**Eksempel:** 230 V, 10 A, 30 m kabel, 2,5 mm² kobber:
1. `ΔU = 2 · 0,0175 · 30 · 10 / 2,5 = 4,2 V`
2. `ΔU % = 4,2 / 230 · 100 ≈ 1,8 %`

**Trefase (forenklet, bare resistans):**
```
ΔU = √3 · ρ · L · I · cos φ / A
```

> Grensen for hvor stort spenningsfallet kan være, står i **NEK 400**. Sjekk alltid den gjeldende utgaven.

---

## 6. Vekselstrøm og cos φ

Motorer og lysrør trekker også **reaktiv** effekt. Derfor:

```
S = U · I                 (tilsynelatende effekt, VA)
P = U · I · cos φ         (aktiv effekt, W)
Q = U · I · sin φ         (reaktiv effekt, var)
S² = P² + Q²              (effekttrekanten)
```

**cos φ** (effektfaktor) er et tall mellom 0 og 1. Jo nærmere 1, jo bedre.

---

## 7. Trefase

U er **linjespenningen** (for eksempel 400 V eller 230 V).

```
P = √3 · U · I · cos φ
I = P / (√3 · U · cos φ)
```

**Eksempel:** Motor 11 kW, 400 V, cos φ = 0,85:
`I = 11 000 / (1,732 · 400 · 0,85) ≈ 18,7 A`

---

## 8. Energi og strømregning

```
W = P · t
```

**Eksempel:** En ovn på 2 kW står på i 3 timer:
`W = 2 kW · 3 h = 6 kWh`
Med strømpris 1,50 kr/kWh: `6 · 1,50 = 9 kr`

---

## Bidra

Fant du en feil, eller vil du ha flere emner? Lag en *Issue* her på GitHub.

Laget av **Ahmad Sultan** · [Windows-verktøy: SULTAN-BOOST](https://github.com/ACG-SULTAN/SULTAN-BOOST)
