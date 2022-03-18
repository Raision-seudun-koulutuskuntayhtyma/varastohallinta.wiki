# Hakemistopalvelimen hyödyntäminen

Varastohallintasovellukseen tarvittavat opiskelijoiden ja opettajien tiedot saadaan hakemistopalvelimelta (ActiveDirectory). Käyttäjätietojen siirtoon käytetään Powershell-skriptejä. Seuraavissa esimerkeissä on kuvattu perustoiminnot, kuten käyttäjätietietojen lukeminen, käyttäjien luominen ja poistaminen.

## Käyttäjätietojen lukeminen
Seuraavassa skriptissä dokumentoidaan kaikki käyttäjät `csv`-tiedostoon, jota voidaan hyödyntää eri tietokannanhallintajärjestelmissä tai taulukkolaskentaohjelmissa, kuten Excelissä.

```PowerShell
# A SCRIPT FOR DOCUMENTING AD USER ACCOUNTS

# Read account information into variable
$UserAccounts = Get-ADUser -Filter *

# Pipeline User Accounts to CSV Exporter commandlet
$UserAccounts | Export-Csv -Delimiter ";"  -Encoding Unicode `
-Path C:\Users\mika.vainio.adm\Documents\DokumentoidutKäyttäjät.csv


```

## Käyttäjien luominen
Käyttäjiä voidaan luoda oikealla tavalla muodostetuista `csv`-tiedostoista. [Esimerkin CSV-tiedosto](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/blob/main/ADK%C3%A4ytt%C3%A4j%C3%A4tExcel.xlsx) on repositorion koodisivulla. `Excel`-työkirjan yksittäinen laskentataulukko tallennetaan `csv`-muotoon ja sen jälkeen sitä voidaan käyttää Powershell-skripitssä. Suomalaisia maa-asetuksia käytettäessä erottimena on `;`. Komentorivillä ja graafisessa käyttöliittymässä on käytössä eri merkkilajit. Tämä pitää muistaa import- ja export-komentoja käytettäessä.

```PowerShell
# A SCRIPT FOR CREATING USER ACCOUNTS FROM CSV FILE

# Ask for CSV filename
$CSVPath = Read-Host -Prompt "Anna CSV-tiedoston polku ja nimi"

# Variable for CSV data
$CSVData = Import-Csv -Path $CSVPath -Delimiter ";" `
-Encoding Default

# Ask for the first password
$PlainTextPw = Read-Host -Prompt "Mikä on käyttäjän ensimmäinen salasana?"

# Encrypt the first password
$Password = ConvertTo-SecureString -String $PlainTextPw -AsPlainText -Force

# Pipeline User Data to New-ADUser cmdlet and set password related parameters
$CSVData | New-ADUser -AccountPassword $Password -Enabled 1 -PasswordNeverExpires 1 -ChangePasswordAtLogon 0
```

## Käyttäjien poistaminen

Testien helpottamiseksi teimme myös skriptin, jolla luodut testikäyttäjät voidaan poistaa `csv`-tiedoston avulla:

```Powershell
# SCRIPT TO REMOVE USERS FROM AD BY CSV FILE
# The CSV file contains single column named Identity. Row values are SAM Account Names

# Ask CSV filename
$CsvPath = Read-Host -Prompt "Anna tiedostopolku CSV-tiedostoon"

# Import CSV File 
$CSVFile = Import-Csv -Path $CsvPath -Delimiter ";" -Encoding Default

# Loop each item in CSV File and remove user without confirmation
foreach($Item in $CSVFile)
{
   Remove-ADUser -Identity $Item.Identity -Confirm:0
}

```

## Esimerkki komentosovelmaksi tallennetusta skriptistä
```Powershell
# COMMANDLET FOR DOCUMENTING STUDENT DATA FROM AD

# Outter function for commandlet parameters -> Definition function
function Get-StudentInfo
{

    [CmdletBinding()] # Extended Parameter Directive
    param
    (
        [Parameter(Mandatory=1, ValueFromPipeline=1, ValueFromPipelineByPropertyName=1)]
        [String]$Path
    )

    BEGIN
    {
        function ReadFromAD # Inner function -> Worker function
        {
            param([string]$Path)
            $StudentData = Get-ADUser -Filter * # Read User Accounts from AD
            $StudentData | Export-Csv -Path $Path -Encoding Unicode -Delimiter ";" 

        }
    }

    PROCESS
    {
        ReadFromAD -Path $Path  #Execute the Worker
    }

    END
    {
        Write-Warning "Student Information has been saved to $Path"
    }
}
```

Seuraavassa versiossa on määritelty luokka, jonka avulla opiskelijasta tallennetaan vain mimimitiedot:
* Opiskelijanumero
* Etunimi
* Sukunimi
* Vastuuopettajan nimi

```Powershell
# COMMANDLET FOR DOCUMENTING STUDENT DATA FROM AD

# A class for minimimun student data
class Student
{
    [string]$StudentID
    [string]$FirstName
    [string]$LastName
    [string]$Teacher
}

# Outter function for commandlet parameters -> Definition function
function Get-StudentInfo
{

    [CmdletBinding()] # Extended Parameter Directive
    param
    (
        [Parameter(Mandatory=1, ValueFromPipeline=1, ValueFromPipelineByPropertyName=1)]
        [String]$Path
    )

    BEGIN
    {
        function ReadFromAD # Inner function -> Worker function
        {
            param([string]$Path)

            # An empty array for the results
            $Results = @()

            # Read User Accounts from Organizational Unit Opiskelijat at Domain Controller varasto.test
            $StudentData = Get-ADUser -Filter * -SearchBase "OU=Opiskelijat, DC=varasto, DC=test"`
            -SearchScope Subtree -Properties Manager

            # Create a new object for every Student
            foreach($Item in $StudentData)
            {
                $Result = [Student]::new()
                $Result.StudentID = $Item.SamAccountName
                $Result.FirstName = $Item.GivenName
                $Result.LastName = $Item.Surname
                $Result.Teacher = $Item.Manager

                # Add result to an array
                $Results = $Results + $Result 

            }
            
            # Export results to the CSV File
            $Results | Export-Csv -Path $Path -Encoding Unicode -Delimiter ";" 

        }
    }

    PROCESS
    {
        ReadFromAD -Path $Path  #Execute the Worker
    }

    END
    {
        Write-Warning "Student Information has been saved to $Path"
    }
}
```

Tulosjoukko näyttää seuraavalta:

```
#TYPE Student
"StudentID";"FirstName";"LastName";"Teacher"
"olli.opiskelija";"Olli";"Opiskelija";"CN=Mika Vainio,CN=Users,DC=varasto,DC=test"
```
## Modulipolun lisääminen 

Jos tiedostojen alle tehtyjä modulihakemistoja ei näy, kannattaa luoda C-asemalle kansio moduleita varten ja lisätä tämä kansio ympäristömuuttujaan `PSModulePath`:

![image](https://user-images.githubusercontent.com/24242044/159002293-f0c3b574-7286-45b7-ba38-8a642463e77e.png)

![image](https://user-images.githubusercontent.com/24242044/159001612-daca20f0-e00c-4040-a58e-3446bc2d7537.png)

![image](https://user-images.githubusercontent.com/24242044/159001800-aa3a8352-39c0-43db-8491-5eb960a32987.png)

Kuvien esimerkissä on luotu kansio `OmatModulit`, joka lisätään `PSModulePath`-ympäristömuuttujaan. Kullekin modulille luodaan kansio ja sen sisään tallennetaan oma moduli `psm1`-muodossa: 

![image](https://user-images.githubusercontent.com/24242044/159002809-2c866d53-a297-4208-a3dc-d6c0e7609647.png)


