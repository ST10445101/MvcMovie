# 🎬 MvcMovie - ICE Task 1

![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-MVC-purple?style=for-the-badge&logo=dotnet)
![C#](https://img.shields.io/badge/C%23-Programming-blue?style=for-the-badge&logo=csharp)
![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-red?style=for-the-badge&logo=microsoftsqlserver)
![Entity Framework](https://img.shields.io/badge/Entity%20Framework-Core-green?style=for-the-badge)

---

## 📌 Project Overview

**MvcMovie** is an ASP.NET Core MVC web application created for **ICE Task 1**.

The purpose of this task was to complete the **9-part Microsoft Learn ASP.NET Core MVC tutorial** using **.NET 10** and Visual Studio.  
The project demonstrates the basic structure and functionality of an MVC application, including controllers, views, models, database integration, CRUD operations, search functionality, and validation.

---

## 🎯 Task Requirements

This project was completed according to the ICE Task 1 instructions:

- ✅ Complete the Microsoft Learn 9-part MVC tutorial
- ✅ Use **.NET 10**
- ✅ Create a **C# MVC application**
- ✅ Use **Visual Studio**
- ✅ Push the completed app to GitHub
- ✅ Make the repository public for submission

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| ⚙️ ASP.NET Core MVC | Web application framework |
| 💻 C# | Main programming language |
| 🟣 .NET 10 | Application framework version |
| 🗄️ SQL Server LocalDB | Local database |
| 🔗 Entity Framework Core | Database access and migrations |
| 🎨 Bootstrap | Basic styling and layout |
| 🌐 GitHub | Version control and submission |

---

## 📂 Project Structure

```text
MvcMovie
│
├── Controllers
│   ├── HomeController.cs
│   ├── HelloWorldController.cs
│   └── MoviesController.cs
│
├── Data
│   └── MvcMovieContext.cs
│
├── Migrations
│   └── Database migration files
│
├── Models
│   ├── ErrorViewModel.cs
│   └── Movie.cs
│
├── Views
│   ├── Home
│   ├── HelloWorld
│   ├── Movies
│   └── Shared
│
├── wwwroot
│   ├── css
│   ├── js
│   └── lib
│
├── Program.cs
├── appsettings.json
└── MvcMovie.csproj
✨ Features Implemented
🎥 Movie Management

The application allows users to:

➕ Add new movies
📋 View a list of movies
🔍 Search movies by title
📝 Edit movie details
🔎 View movie details
🗑️ Delete movies
🧾 Movie Fields

Each movie record includes:

Field	Description
🎬 Title	Name of the movie
📅 Release Date	Date the movie was released
🏷️ Genre	Movie category
💰 Price	Movie price
⭐ Rating	Movie age/classification rating
🔍 Search Functionality

The Movies page includes a search filter that allows users to search for movies by title.

Example:

Avatar

The app will filter the movie list and only show matching results.

✅ Validation

Validation was added to the Movie model using data annotations.

The app checks for:

Required fields
String length limits
Valid genre format
Price range between 1 and 100
Valid rating format

Example validation errors are shown when invalid data is entered.

🧪 Example Test Data

You can test the application using the following movie records:

Title	Release Date	Genre	Price	Rating
Avatar	2009/12/18	SciFi	89.99	PG
Inception	2010/07/16	Action	79.99	PG
SpiderMan	2002/05/03	Superhero	69.99	PG
TheMatrix	1999/03/31	SciFi	99.99	R
🚀 How to Run the Project
1. Clone the Repository
git clone https://github.com/ST10445101/MvcMovie.git
2. Open the Project

Open the solution in Visual Studio:

MvcMovie.slnx
3. Restore Packages

Visual Studio should automatically restore the required NuGet packages.

4. Update the Database

Open Package Manager Console and run:

Update-Database
5. Run the App

Press:

Ctrl + F5

Then open:

https://localhost:xxxx/Movies

Replace xxxx with the port number shown by Visual Studio.

🧱 MVC Concepts Demonstrated

This project demonstrates the main parts of the MVC pattern:

MVC Part	How it is used
🧠 Model	Movie.cs stores movie data and validation rules
🎮 Controller	MoviesController.cs handles requests and logic
🖼️ View	Razor views display pages to the user
🗄️ Database

The project uses Entity Framework Core with SQL Server LocalDB.

The database context is located in:

Data/MvcMovieContext.cs

Database changes were handled using EF Core migrations.

📸 Pages Included

The application includes the following main pages:

🏠 Home Page
🎬 Movies List
➕ Create Movie
📝 Edit Movie
🔎 Movie Details
🗑️ Delete Movie
👋 Hello World Tutorial Page
🔐 Privacy Page
📚 Reference

Microsoft Learn. 2026. Get started with ASP.NET Core MVC. Available at:
https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-10.0&tabs=visual-studio

👨‍🎓 Student Information
Detail	Information
Student Number	ST10445101
Task	ICE Task 1
Project	MvcMovie
Framework	ASP.NET Core MVC
Version	.NET 10
