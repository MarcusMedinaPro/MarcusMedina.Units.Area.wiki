# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Units.Area
```

**Requirements:** .NET 10.0+, C# 14.0+

## How it works

The whole library rests on one idea: **`Area` always stores its value in square metres internally**, no matter which unit you created it from. Every unit family (metric, US, British, historical Swedish) is just a pair of extension methods:

- a **creation** extension, e.g. `4.Tunnland()`, that turns a number into an `Area`
- a **conversion** extension, e.g. `area.ToHectares()`, that reads the `Area` back out in a chosen unit

Because the underlying storage is always the same (square metres), you can freely mix units in the same expression — add a plot measured in tunnland to a room measured in square metres — without ever risking a silent unit-mismatch bug. That's the whole point of wrapping a `double` in a struct: the compiler and the type system do the bookkeeping a hand-written formula would leave to you.

Import only the namespace(s) for the unit families you actually use — there's no need to pull in `US` or `British` if you're only working in metric.

## First example

```csharp
using MarcusMedina.Units.Area.Metric;
using MarcusMedina.Units.Area.US;

// Create areas from different unit families
Area garden = 120.SquareMeters();
Area field  = 2.Acres();

// Add them together — safe, because both resolve to square metres internally
Area totalLand = garden + field;

// Read the total back out in whichever unit is useful
double totalHectares = totalLand.ToHectares();
double totalAcres    = totalLand.ToAcres();

Console.WriteLine(totalLand); // ToString() -> "<value> m²"
```

## Arithmetic and comparisons

`Area` supports `+`, `-`, `*` (by a scalar `double`), `/` (by a scalar, and `Area / Area` for a ratio), plus the full set of comparison operators (`<`, `>`, `<=`, `>=`, `==`, `!=`) and `IComparable<Area>` / `IEquatable<Area>`.

```csharp
using MarcusMedina.Units.Area.SwedishOld;

Area plot   = 1.Tunnland();
Area doubled = plot * 2;
bool bigger  = doubled > plot; // true
```

## Next steps

See the [[API Reference]] for the full list of supported units, grouped by family.
