# Registre 27 - Lawsuit Register

A Windows desktop application for keeping a register of lawsuits (court cases). It lets you record each case with its plaintiff, court, filing date, subject, claimed compensation and ruling, attach PDF documents to a case, and print a case sheet. The user interface is in Arabic with a right-to-left layout.

## Features

- Case list on the home screen, loaded from SQL Server, showing file number, plaintiff, filing date, court, subject, compensation amount, outcome, notes and ruling
- Add a new case and edit an existing one (file number, filing date, subject, compensation amount, notes, outcome, plaintiff, court, ruling)
- Add a new plaintiff directly from the case form
- Update the ruling of a case from a dedicated "Ruling" dialog
- Soft delete of cases (a deleted case is flagged and hidden from the list), with a confirmation prompt
- PDF attachments per case: files are copied into `Documents\Regincase\<case id>` and recorded in the database, and can be opened in a built-in PDF viewer or removed
- Printable case report with print preview and export (DevExpress XtraReports)
- Right-click context menu on the case grid for edit, attachments, ruling, print and delete

## Tech Stack

- C# / Windows Forms, .NET Framework 4.5.2
- DevExpress WinForms 20.1 (Ribbon, XtraGrid, XtraEditors, XtraReports, PDF Viewer)
- Dapper 1.50.2 for data access
- Microsoft SQL Server (database `lawsuits`)

## Project Structure

```
registre27.sln              Visual Studio solution
Registre_27/                Main application
  Program.cs                Entry point, Arabic culture setup and SQL connection
  Home.cs                   Main ribbon form with the case grid
  cas.cs                    Add / edit case form
  Person.cs                 Add plaintiff form
  Etat.cs                   Update the ruling of a case
  Attachement.cs            Manage PDF attachments of a case
  report.cs, ReportRegistre.cs   Print preview and case report
  class*.cs                 Data models (case, person, court, ruling, attachment)
  ~vs620B.sql               SQL script used to create the database schema
registre27/                 Early skeleton project (not part of the solution)
```

## Database

The schema script `Registre_27/~vs620B.sql` creates the `lawsuits` database with these tables:

- `Person` - plaintiffs
- `Mahkama` - courts
- `hokm` - rulings
- `cas` - cases (file number, date, description, amount, notes, outcome, references to plaintiff, court and ruling, and a `deleted` flag)
- `atachement` - attachment file names linked to a case

The script also switches the database collation to Arabic.

## Getting Started

### Prerequisites

- Windows with Visual Studio
- .NET Framework 4.5.2
- DevExpress WinForms 20.1 installed (the project references its assemblies)
- Microsoft SQL Server

### Setup

1. Create the `lawsuits` database and its tables by running the table definitions from `Registre_27/~vs620B.sql` in SQL Server Management Studio.
2. Add the courts (`Mahkama`) and rulings (`hokm`) you need, since the case form picks them from these tables.
3. In `Registre_27`, copy `Registre_27/connectionStrings.example.config` to `Registre_27/connectionStrings.config` and put your own SQL Server server, database and credentials in it. `connectionStrings.config` is ignored by git, so the password stays on your machine.
4. Open `registre27.sln` in Visual Studio, restore the NuGet packages (Dapper) and run the `Registre_27` project.

## Usage

- Use the ribbon button to add a new case; use the button next to the plaintiff field to add a new plaintiff.
- Right-click a case in the grid to edit it, manage its attachments, change its ruling, print it or delete it.
- In the attachments window, add a PDF file to copy it into the case folder, then open it in the viewer.
