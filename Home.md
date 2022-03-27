## Rnd: Random value generators

Although primarily of use in unit tests, the random string generators in particular have a much wider use, for example generating secure passphrases or encryption key.

Usage of Rnd is mainly through the base class `Rnd`, e.g.:

```csharp
using RndF;
Console.WriteLine("bool: " + Rnd.Flip); // 'flip a coin' - random true/false
Console.WriteLine("Guid: " + Rnd.Guid); // cryptographically-secure random Guid (better than Guid.NewGuid())
Console.WriteLine("string: " + Rnd.Pass); // 8-word passphrase, using EFF's short word list, with capital letters and a number
Console.WriteLine("string: " + Rnd.Str); // 6-letter string of lower- and upper-case letters
Console.WriteLine("DateOnly: " + Rnd.Date); // between the years 1 and 9999
Console.WriteLine("DateTime: " + Rnd.DateTime); // between 00:00 and 23:59, and the years 1 and 9999
Console.WriteLine("TimeOnly: " + Rnd.Time); // between 00:00 and 23:59

// numbers are between 0 and 10,000 inclusive
Console.WriteLine("double: " + Rnd.Dbl);
Console.WriteLine("float: " + Rnd.Flt);
Console.WriteLine("int: " + Rnd.Int);
Console.WriteLine("long: " + Rnd.Lng);
Console.WriteLine("uint: " + Rnd.UInt);
Console.WriteLine("ulong: " + Rnd.ULng);

/**
bool: False
Guid: aca15809-ef7f-0b75-a2c9-e9fd0a252362
string: Mammal3-Jaywalker-Couch-Fox-Automobile-Outhouse-Wipeout-Oiliness
string: dlAsdG
DateOnly: 14/06/9837
DateTime: 05/05/0558 21:52:19
TimeOnly: 02:54
double: 425.6777661938279
float: 1349.789
int: 1483
long: 2699
uint: 6767
ulong: 1500
*/
```

## Random Bytes

The heart of the generator functions is `Rnd.ByteF.Get(int length)`. This uses `RandomNumberGenerator` to fill a byte array with random bytes (see [here](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.randomnumbergenerator.fill?view=net-6.0)).