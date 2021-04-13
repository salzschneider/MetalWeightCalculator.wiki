
## Example application - Validation and error handling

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
            try
            {
                double diameterInMillimetres = 0;
                double thicknessInMillimetres = -1;
                double lengthInMillimetres = 0;
                double weightInKilogram = -1;
                double density = 0;

                var weight = RoundPipe.CalculateWeight(
                    diameterInMillimetres, thicknessInMillimetres, lengthInMillimetres, density);
                var length = RoundPipe.CalculateLength(
                    diameterInMillimetres, thicknessInMillimetres, weightInKilogram, density);

                Console.WriteLine($"Weight of Round Pipe in kilogram: {weight}");
                Console.WriteLine($"Length of Round Pipe in millimetre: {length}");
            }
            catch (InvalidArgumentsException exception)
            {
                var validationErrors = exception.ValidationErrors;

                foreach (var validationError in validationErrors)
                {
                    Console.WriteLine($"Argument name: {validationError.ArgumentName}");
                    Console.WriteLine($"Error message: {validationError.ErrorMessage}");
                    Console.WriteLine($"Error code: {validationError.ErrorCode}");
                }
            }
        }
    }
}
```

**4. Run the program**

<img align="left" alt="Metal Weight Calculator - Example - Simple Console Output"  src="images/error_console_output.jpg">


