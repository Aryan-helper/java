# 🚗 Car Rental System — Java Desktop Application

A fully functional Car Rental Management System built with Java Swing for the OOP course at SZABIST University.

## Features
- Staff login & authentication
- Dashboard with live statistics
- Vehicle management (Car, SUV, Van)
- Customer registration with validation
- Rental booking with auto invoice
- File-based data persistence

## Tech Stack
Java JDK 17 | Java Swing | Object Serialization | IntelliJ IDEA

## How to Run
### Windows PowerShell

Install JDK 17 or newer, then run these commands from the project root:

```powershell
$files = Get-ChildItem src\carrental -Recurse -Filter *.java | ForEach-Object FullName
New-Item -ItemType Directory -Force out | Out-Null
javac -encoding UTF-8 -d out $files
Push-Location src\carrental
java -cp ..\..\out carrental.gui.MainApp
Pop-Location
```

The initial login is `admin` / `admin123`.

The application stores its serialized data under `src/carrental/data`. These local
data files are ignored by Git and are created automatically when needed.
