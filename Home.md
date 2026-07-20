# MarcusMedina.Units.Area

Fluent area unit conversion for .NET 10+ — metric, US customary, British imperial, and historical Swedish units, all through a strongly-typed `Area` struct.

```bash
dotnet add package MarcusMedina.Units.Area
```

## Why this exists

> These came to me while I was sitting with upper-secondary students, helping them work through their maths homework. They saw calculations; I saw code. We'd break each problem down into small pieces so it was easier to grasp, and then they'd work through it themselves — usually landing on "oh, so that's all it was?" after sitting there feeling completely lost about what the task even wanted from them.
>
> I wanted each unit conversion to be broken into the same small, obvious steps I'd walk a student through by hand, not buried inside a single formula. A raw `double` can't tell you whether it's square metres or acres — the `Area` struct can.

## Who this is for

- **New to C#?** The library is small enough to read start to finish in a few minutes, and shows a clean example of extension methods and operator overloading.
- **Teaching or learning unit conversion?** Every conversion factor sits next to its unit, documented, instead of being hidden inside a formula.
- **Building something real?** Zero dependencies, strongly typed, no risk of silently mixing hectares with acres.

## Pages
- [[Getting Started]]
- [[API Reference]]

## Quick Example

```csharp
using MarcusMedina.Units.Area.Metric;
using MarcusMedina.Units.Area.SwedishOld;

// Create an Area from any supported unit
Area room = 24.5.SquareMeters();
Area plot = 4.Tunnland();

// Convert to whatever unit you need
double hectares = plot.ToHectares();   // ≈ 1.975
double kappland  = plot.ToKappland();  // 128

// Arithmetic works directly on Area values
Area total = room + 1.Ares();

// Comparisons
bool bigger = plot > room;
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Units.Area/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Units.Area)
