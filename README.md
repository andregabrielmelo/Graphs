# Graphs

[![NuGet](https://img.shields.io/nuget/v/Redakas.Graphs)](https://www.nuget.org/packages/Redakas.Graphs)

A C# library for building graphs and running classic graph algorithms on them, published on NuGet as `Redakas.Graphs`. The repository also has two Windows desktop apps that show the algorithms step by step, on a map of Brazil's state capitals.

André Melo and [JordanLippert](https://github.com/JordanLippert) built it together ([who did what](#credits)).

## What it does

- **Graphs:** directed or undirected, weighted or not, with vertices that can hold a value and a position.
- **Path finding:** A*, breadth-first search and depth-first search. A* takes your own heuristic and records each step (open list, closed list, and the G, H and F costs), so you can display the search.
- **Coloring:** DSATUR, which returns the order in which the vertices were colored.
- **Analysis:** strongly connected components, connectivity, transitive closures, and adjacency, reachability and distance matrices.

## Install

```bash
dotnet add package Redakas.Graphs
```

It targets .NET 10.

The latest release (1.0.613) doesn't have A* yet. To use it, as in the example below, clone the repository and reference `src/Redakas.Graphs/Redakas.Graphs.csproj` from your project. Everything else in the list above is in the package.

## Example

Find the cheapest route from A to C, where going through B is cheaper than the direct road:

```csharp
using Redakas.Graphs.Algorithms.Entities;
using Redakas.Graphs.Builders;
using Redakas.Graphs.Entities;
using Redakas.Graphs.Enums;

var a = new Vertex("A");
var b = new Vertex("B");
var c = new Vertex("C");

var graph = GraphBuilder
    .Empty()
    .WithGraphDirection(GraphDirection.Undirected)
    .WithGraphFeatures(GraphFeatures.Weighted)
    .WithVertices([a, b, c])
    .WithEdges([new Edge(a, b, 1), new Edge(b, c, 1), new Edge(a, c, 5)])
    .Build();

// The heuristic estimates the remaining cost. Zero is always safe: A* then works like Dijkstra.
var aStar = new AStar((current, destination) => 0);

var path = aStar.Find(a, c, graph);
Console.WriteLine(string.Join(" -> ", path)); // A -> B -> C

foreach (var step in aStar.Steps)
{
    Console.WriteLine(step);
}
```

A* returns an empty list when there is no path. Breadth-first and depth-first search throw a `PathNotFoundException`.

## Run it locally

You need the .NET 10 SDK.

```bash
dotnet test tests/Redakas.Graphs.Tests          # the tests
dotnet run --project src/Graphs.Main            # the map of the capitals (Windows only)
dotnet run --project src/Graphs.AStart          # A* with random traffic (Windows only)
```

In `Graphs.Main`, choose two capitals and A* finds the route by road, using straight-line distances as its heuristic. You can then add traffic to that route and see whether A* takes another one, and why. The apps' interface is in Portuguese.

## Structure

| Folder | What it has |
|---|---|
| `src/Redakas.Graphs` | The library: `Entities`, `Algorithms`, `Builders` and `Helpers` |
| `src/Graphs.Main` | Desktop app (WPF): routes between capitals, with and without traffic |
| `src/Graphs.AStart` | Desktop app (WPF): A* step by step |
| `tests/Redakas.Graphs.Tests` | Tests for A*, graph coloring and the distance loader |

## Credits

- **André Melo:** the graph model and builder, A*, breadth-first and depth-first search, the first version of the coloring algorithm, the `Graphs.AStart` app and the NuGet package.
- **[JordanLippert](https://github.com/JordanLippert):** strongly connected components and the connectivity check, the coloring steps, the `Graphs.Main` app with its map and traffic comparison, the distance loader, and most of the tests.

## License

See [LICENSE.txt](LICENSE.txt).
