# ASP.NET Core Web API – JWT Authentication, File Upload & Excel Export

A backend REST API built with **ASP.NET Core 8** and **SQL Server** that shows common features real business APIs need: secure login with **JWT + refresh tokens**, **rate limiting**, **CORS**, structured **logging**, **file/image upload**, and **Excel export**.

> Built as a hands-on learning project to practise production-style Web API features.

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?logo=swagger&logoColor=black)

---

## ✨ Features

| Area | What it does |
|---|---|
| 🔐 **Authentication** | Login returns a **JWT access token** and a **refresh token**; expired tokens can be renewed with the refresh token |
| 🛡️ **Authorization** | Protected endpoints with `[Authorize]`; role claim included in the token |
| ⏱️ **Rate limiting** | Fixed-window limiter on the Customer API (returns `429 Too Many Requests`) |
| 🌐 **CORS** | Named CORS policy, applied per controller |
| 📝 **Logging** | **Serilog** writes structured logs to a file |
| 🔄 **Object mapping** | **AutoMapper** between entities and API models |
| 🗄️ **Data access** | **Entity Framework Core** with SQL Server |
| 🖼️ **File upload** | Single and multiple image upload, stored on disk **or** in the database |
| 📊 **Excel export** | Export customer data to `.xlsx` with **ClosedXML** (download or save on server) |
| ⚡ **Minimal APIs** | CRUD endpoints written with the Minimal API style |
| 📖 **API docs** | **Swagger / OpenAPI** UI |

---

## 🧱 Tech Stack

- **ASP.NET Core 8 Web API** (C#)
- **Entity Framework Core 8** + **SQL Server**
- **JWT Bearer** authentication
- **AutoMapper**, **Serilog**, **ClosedXML**
- **Swagger** (Swashbuckle)

---

## 📁 Project Structure

```
LearnApi/
├── Controllers/        # Authorize, Customer, Product endpoints
├── Container/          # Service implementations (business logic)
├── Services/           # Service interfaces
├── Repos/              # EF Core DbContext and entity models
├── Model/              # Request/response models and settings
├── Helper/             # API response wrapper, AutoMapper profile, Basic Auth handler
└── Program.cs          # DI, auth, CORS, rate limiting, logging, Minimal APIs
Database/
└── DbScript.sql        # Creates the database, tables and a demo user
```

---

## 🔌 API Endpoints

### Authentication
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/Authorize/GenerateToken` | Login with username/password → JWT + refresh token |
| POST | `/api/Authorize/GenerateRefreshToken` | Get a new JWT using the refresh token |

### Customers (JWT required, rate limited)
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/Customer/GetAllStudents` | List all records |
| GET | `/api/Customer/GetStudentById?id=1` | Get one record |
| POST | `/api/Customer/Create` | Create a record |
| PUT | `/api/Customer/Update?id=1` | Update a record |
| DELETE | `/api/Customer/Delete?id=1` | Delete a record |
| GET | `/api/Customer/ExportExcel` | Download data as Excel |
| GET | `/api/Customer/SaveExportExcelOnServer` | Save the Excel file on the server |

### Product Images
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/Product/UploadImage` | Upload one image |
| POST | `/api/Product/MultipleUploadImage` | Upload many images |
| GET | `/api/Product/GetImage` / `GetMultipleImage` | Get image URL(s) |
| GET | `/api/Product/DowloadImage` | Download an image |
| GET | `/api/Product/RemoveImage` | Delete an image |
| POST | `/api/Product/UploadMultipleImageInDB` | Save images in SQL Server |
| GET | `/api/Product/GetMultipleImagesFromDB` | Read images from SQL Server (Base64) |

---

## 🚀 Getting Started

**Requirements:** .NET 8 SDK, SQL Server (or SQL Server Express / LocalDB)

1. **Create the database** – run `Database/DbScript.sql` in SQL Server Management Studio.
2. **Set the connection string** in `LearnApi/appsettings.json` (`ConnectionStrings:apiConfig`).
3. **Set your own JWT secret** (at least 32 characters). The easiest safe way is User Secrets:
   ```bash
   cd LearnApi
   dotnet user-secrets init
   dotnet user-secrets set "JwtSettings:securityKey" "your-own-long-random-secret-key-here"
   ```
4. **Run the API**
   ```bash
   dotnet run --project LearnApi
   ```
5. Open **Swagger** at `https://localhost:7174/swagger`, call `GenerateToken` with the demo user (`demo` / `Demo@123`), then click **Authorize** and paste the token.

---

## 🔭 Possible Improvements

- Hash passwords (e.g. ASP.NET Core Identity or BCrypt) instead of storing plain text
- Move business logic out of controllers into services and add unit tests
- Use DTO validation (FluentValidation) and global exception handling
- Store uploaded files in cloud storage (Azure Blob / S3)

---

## 👤 Author

**Syed Mubeen Hussain** – ASP.NET Core Backend Developer
[LinkedIn](https://www.linkedin.com/in/aiwithmubeen/) · [GitHub](https://github.com/aiwithmubeen)
