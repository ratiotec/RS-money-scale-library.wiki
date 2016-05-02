Here you can find two samples how to use the library operations. The first shows how to receive accounting details with async operations. The second sample shows the using of sync operations by getting the raw measured weight every second.

####Get accounting data asynchronously

```csharp
using rt.Devices.RsScale;
using System;
using System.Threading.Tasks;

namespace TestRsMoneyScaleLibrary
{
    class Program
    {
        static void Main(string[] args)
        {
            var task = Task.Run(ProcessData);
            task.Wait();
        }

        static async Task ProcessData()
        {
            using (var device = new RsScale())
            {
                await device.OpenAsync();

                if (device.IsOpen)
                {
                    Console.WriteLine($"At least you used {await device.GetCurrencyNameAsync(0)} currency.");
                    Console.WriteLine($"Accounting data:");

                    var accounting = await device.GetAccountingValuesAsync(0, RsScale.Timeout);
                    foreach (var item in accounting)
                    {
                        Console.WriteLine($"Denomination: {item.Denomination / 100}, quantity: {item.Quantity}, single piece weight: {item.Weight}, type: {item.CashType}");
                    }
                }
            }
        }
    }
}
```

####Get raw measured weight synchronously
```csharp
using rt.Devices.RsScale;
using System;
using System.Threading.Tasks;

namespace TestRsMoneyScaleLibrary
{
    class Program
    {
        static volatile ConsoleKey pressedKey = ConsoleKey.NoName;

        static void Main(string[] args)
        {
            var task = Task.Run(() =>
            {
                using (var device = new RsScale())
                {
                    device.Open();
                    if (device.IsOpen)
                    {
                        while (pressedKey != ConsoleKey.Escape)
                        {
                            Task.Delay(1000).Wait();
                            Console.WriteLine(device.GetWeight());
                        }
                    }
                }
            });

            pressedKey = Console.ReadKey().Key;
            task.Wait();
        }
    }
}
```