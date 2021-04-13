
## Example application

The complete example below shows metal weight and length calculating in a simple console application.

**1. Create a new Console Application project**

**2. Install the MetalWeightCalculator package**

At a shell prompt in the project directory, type:

```shell
$ dotnet add package MetalWeightCalculator
```

**3. Add the following code to `Program.cs`**

```csharp
using System;
using MetalWeightCalculator;

namespace MetalWeightCalculatorExample
{
    class Program
    {
        static void Main(string[] args)
        {
            double diameterInMillimetres = 100;
            double thicknessInMillimetres = 10;
            double lengthInMillimetres = 1000;
            double weightInKilogram = 1000;
            double namedDensity = Density.Steel;
            double density = 7.85;

            var weight = RoundPipe.CalculateWeight(
                diameterInMillimetres, thicknessInMillimetres, lengthInMillimetres, density);
            var length = RoundPipe.CalculateLength(
                diameterInMillimetres, thicknessInMillimetres, weightInKilogram, namedDensity);

            Console.WriteLine($"Weight of Round Pipe in kilogram: {weight}");
            Console.WriteLine($"Length of Round Pipe in millimetre: {length}");
        }
    }
}
```

**4. Run the program**

<img align="left" alt="Metal Weight Calculator - Example - Simple Console Output"  src="images/simple_console_output.jpg">


