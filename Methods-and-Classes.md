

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
        static void Main(string[] args) // Når programmet køres bliver der udført instruktioner inde i denne metode. 'Main'-metoden er der hvor handlingerne bliver udført
        {
            Console.Write("Indtast dit navn og efternavn: "); // Viser en besked i konsolvinduet og beder brugeren om at indtaste deres navn.
            string userInput = Console.ReadLine(); // Læser linjen ovenover, som brugeren indtaster i konsolvinduet, og gemmer denne tekst i variablen 'userInput'

            Name name = new Name(userInput); // Opretter en ny instans af klassen 'Name', bruger 'userInput'-strengen som input og tildeler denne instans til variablen 'name'

            int letterCount = name.LetterCount(); // Opretter en variabel kaldet 'lettercount' som ville indeholde antallet af bogstaver i navnet.
            Console.WriteLine($"Antal bogstaver i navnet: {letterCount}"); // Console.WriteLine udskriver en bedsked til konsollen. Beskeden viser antallet af bogstaver som blev beregnet med koden ovenover.

            int firstLetterCount = Name.countFirstLetter(userInput); // Tæller antallet af det første bogstav i det indtastede navn som er gemt i variablen 'userInput' Koden kalder metoden 'countFirstLetter fra klassen 'Name' resultatet gemmes i variablen 'firstlettercount'
            Console.WriteLine($"Antal første bogstaver i navnet: {firstLetterCount}"); // Viser en besked i konsolvinduet med antallet af det første bogstav i det indtastede navn.

        }
    }
}
//  Namespace gør det nemmere at oprette klarhed og struktur i en kodebase. Du organisere din kode og minimere risikoen for navnekonflikter

// Class er ligesom en skabelon til de oprettende bestemte typer objekter i computeren. Class definere både attributterne (data) og metoderne (funktionerne) som relatere til objektet.
public class Name // {Access Modifier} class {Navn}
{
    private string _input; // {Access Modifier} {Returtype} {Navn}
    public Name(string input) // {Access Modifier} {Navn} {Parameters}
    {
        _input = input;
    }

    // Metode er et stykke kode hvor man organisere og genbruger kode. Du giver input til metoden, som udfører nogle handlinger baseret på inputtet.
    public int LetterCount() // {Access Modifier} {Returtype} {Metodenavn} ({Parametre})
    {
        return _input.Length; // returværdi
    }

    // Metode er et stykke kode hvor man organisere og genbruger kode. Du giver input til metoden, som udfører nogle handlinger baseret på inputtet.
    public static int countFirstLetter(string name) // {Access Modifier} static {Returtype} {Metodenavn} ({input parametre})
    {
        if (string.IsNullOrEmpty(name)) // Tjekker om den angivne streng 'name' er enten tom eller ikke angivet overhovedet.
        {
            return 0; // Hvis navnet er tomt eller ikke blevet angivet, returnerer vi 0.
        }

        char firstLetter = char.ToUpper(name[0]); // Konverterer det første bogstav til store bogstaver
        int count = 0; // Tildeler variablen 'count' en værdi på 0

        for (int i = 1; i < name.Length; i++) // Tæller antallet af gange det første bogstav forekommer i resten af teksten efter det første bogstav.
        {
            if (char.ToUpper(name[i]) == firstLetter) // Tjekker om det er det samme første bogstav som der forekommer efter det første bogstav, uanset om det er stort eller lille
            {
                count++; // Hver gange denne kode udføres, bliver tallet i variablen 'count' øget med 1.
            }
        }

        return count + 1; // Tæller det første bogstav med også
    }
}
