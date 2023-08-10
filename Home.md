```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Program
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Indtast dit navn: ");
            string userInput = Console.ReadLine();

            Name name = new Name(userInput);

            int letterCount = name.LetterCount(); // Opretter en variabel kaldet 'lettercount' som ville indeholde antallet af bogstaver i navnet.
            Console.WriteLine($"Antal bogstaver i navnet: {letterCount}");

            int firstLetterCount = Name.countFirstLetter();
            Console.WriteLine($"Antal første bogstaver i navnet: {firstLetterCount}");

        }
    }
}
//  Namespace gør det nemmere at oprette klarhed og struktur i en kodebase. Du organisere din kode og minimere risikoen for navnekonflikter

// Class er ligesom en skabelon til de oprettende bestemte typer objekter i computeren. Class definere både attributterne (data) og metoderne (funktionerne) som relatere til objektet.
public class Name // {Access Modifier} class {Navn}
{
    private string _input; // {Access Modifier} {Datatype} {Navn}
    public Name(string input) // {Access Modifier} {Navn} {Parameters}
    {
        _input = input;
    }

    // Metode er et stykke kode hvor man fortæller hvad koden skal gøre, fx hvis du skal 
    public int LetterCount() // {Access Modifier} {Datatype} {Metodenavn} ({Argumenter})
    {
        return _input.Length; // returværdi
    }

    // Metode er et stykke kode hvor man fortæller hvad koden skal gøre
    public static int countFirstLetter() // {Access Modifier} {Datatype} {Metodenavn}
    {
        return 0; // returværdi
    }

}
```
