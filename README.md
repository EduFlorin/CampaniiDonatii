# Tema 17 - CampaniiDonatii
Proiect POO - Tema 17 - Campanii de donatii

## Descrierea proiectului
Aplicație de consolă dezvoltată în C# și .NET pentru gestionarea campaniilor de donații, înregistrarea donațiilor și urmărirea sumelor colectate.

## Membrii echipei
- Edu Florin-Gheorghe
- Iorga Constantin-Emil-Adelin
- Stîngaciu Ovidiu

## Împărțirea muncii propusă
### Iorga Constantin-Emil-Adelin - Campanii si donații
Funcționalități: 
- F2 - Gestionarea campaniilor
- F3 - Crearea unei donații
- Implementarea regulilor R1 și R2

Clase:
- Campanie
- Donatie
- IntervalCampanie
- SumaLei

Responsabilități tehnice:
- Persistența datelor în format JSON
- Validarea datelor și a limitelor

### Stîngaciu Ovidiu - Canal de donație și încasări
Funcționalități:
- F4 - Alegerea canalului și confirmarea donației
- F5 - Încasarea simulată
- Implementarea regulilor R3 și R4

Clase:
- CanalDonatie
- NumerarSimulat
- CardSimulat
- TransferSimulat
- Incasare

Responsabilități tehnice:
- Moștenire și polimorfism
- Dependency Injection
- Generic Host și configurare

### Edu Florin-Gheorghe - Utilizatori și rapoarte
Funcționalități:
- F1 - Autentificare
- F6 - Anularea donațiilor
- F7 - Alocarea sumelor
- F8 - Istoricul donațiilor
- F9 - Generarea rapoartelor

Clase:
- Utilizator
- Rol
- Alocare
- ServiciuAutentificare
- ServiciuRapoarte

Responsabilități tehnice:
- Interfața cu utilizatorul în consolă
- Logging

## Componente comune
- RegistruDonatii
- StatusDonatie
- Integrarea și testarea aplicației

## Diagrama de clase UML
![Diagrama UML](docs\diagrama.png)

## Tehnologii propuse
- C#
- .NET 10
- JSON
- Git și GitHub

## Rularea aplicației
Din directorul principal al repository-ului se execută:
`dotnet run --project CampaniiDonatii`