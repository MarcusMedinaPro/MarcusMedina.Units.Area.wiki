# API Reference

Every unit below exposes two extension methods: a **creation** method (`int`/`double` → `Area`) and a **conversion** method (`Area` → `double`), e.g. `Hectares()` / `ToHectares()`. The underlying `Area` struct always stores its value in square metres.

## `Area` struct (`MarcusMedina.Units.Area`)

| Member | Description |
|---|---|
| `SquareMeters` | The value in square metres — the struct's base unit. |
| `CompareTo`, `Equals`, `GetHashCode`, `ToString` | Standard comparison/equality/formatting; `ToString()` renders as `"<value> m²"`. |
| `==`, `!=`, `<`, `>`, `<=`, `>=` | Full comparison operator set. |
| `+`, `-` | Add/subtract two `Area` values. |
| `* double`, `/ double` | Scale an `Area` by a scalar. |
| `/ Area` | Divide two `Area` values to get a dimensionless ratio (`double`). |

## Metric (`MarcusMedina.Units.Area.Metric`)

| Method | Description |
|---|---|
| `SquareMillimeters()` / `ToSquareMillimeters()` | mm² |
| `SquareCentimeters()` / `ToSquareCentimeters()` | cm² |
| `SquareDecimeters()` / `ToSquareDecimeters()` | dm² |
| `SquareMeters()` / `ToSquareMeters()` | m² (base unit) |
| `Ares()` / `ToAres()` | Are — 1 are = 100 m² |
| `Hectares()` / `ToHectares()` | Hectare — 1 hektar = 10 000 m² |
| `SquareKilometers()` / `ToSquareKilometers()` | km² |

## US customary (`MarcusMedina.Units.Area.US`)

| Method | Description |
|---|---|
| `SquareInches()` / `ToSquareInches()` | Square inch — 0.00064516 m² |
| `SquareFeet()` / `ToSquareFeet()` | Square foot — 0.09290304 m² |
| `SquareYards()` / `ToSquareYards()` | Square yard — 0.83612736 m² |
| `Acres()` / `ToAcres()` | Acre — 4 046.8564224 m² |
| `SquareMiles()` / `ToSquareMiles()` | Square mile — 2 589 988.110336 m² |

## British imperial (`MarcusMedina.Units.Area.British`)

Same base units as US, plus the **rood**.

| Method | Description |
|---|---|
| `SquareInches()` / `ToSquareInches()` | Square inch — 0.00064516 m² |
| `SquareFeet()` / `ToSquareFeet()` | Square foot — 0.09290304 m² |
| `SquareYards()` / `ToSquareYards()` | Square yard — 0.83612736 m² |
| `Roods()` / `ToRoods()` | Rood — 1/4 acre = 1 011.7141056 m² |
| `Acres()` / `ToAcres()` | Acre — 4 046.8564224 m² |
| `SquareMiles()` / `ToSquareMiles()` | Square mile — 2 589 988.110336 m² |

## Historical Swedish (`MarcusMedina.Units.Area.SwedishOld`)

Units used for land measurement in Sweden before the metric system (pre-1889).

| Method | Description |
|---|---|
| `KvadratTum()` / `ToKvadratTum()` | Square tum — (0.026154 m)² ≈ 0.000684 m² |
| `KvadratFot()` / `ToKvadratFot()` | Square fot — (0.31385 m)² ≈ 0.098501 m² |
| `KvadratAln()` / `ToKvadratAln()` | Square aln — (0.6277 m)² ≈ 0.394007 m² |
| `Kappland()` / `ToKappland()` | Historical field-plot unit — 154.26 m² |
| `Tunnland()` / `ToTunnland()` | 32 kappland — 4 936.32 m² |

All method overloads accept both `int` and `double` inputs (e.g. `5.Hectares()` and `5.0.Hectares()` both work).
