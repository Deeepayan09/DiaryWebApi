# 📔 Diary API (ASP.NET Core Web API)

A secure and scalable **Diary REST API** built using **ASP.NET Core Web API**.
This project provides endpoints to create, read, update, and delete diary entries, with **Swagger UI** for easy API testing.

---

## 🚀 Features

* 📌 RESTful API architecture
* ✍️ Create new diary entries
* 📖 Retrieve all or specific entries
* 📝 Update existing entries
* ❌ Delete entries
* 📑 Swagger UI for API testing
* 🧩 Clean layered structure

---

## 🛠️ Tech Stack

* **Backend:** ASP.NET Core Web API (.NET 8)
* **Database:** SQL Server / SQLite *(based on your config)*
* **ORM:** Entity Framework Core
* **API Testing:** Swagger UI

---

## 📡 API Endpoints

| Method | Endpoint          | Description           |
| ------ | ----------------- | --------------------- |
| GET    | `/api/diary`      | Get all diary entries |
| GET    | `/api/diary/{id}` | Get entry by ID       |
| POST   | `/api/diary`      | Create new entry      |
| PUT    | `/api/diary/{id}` | Update entry          |
| DELETE | `/api/diary/{id}` | Delete entry          |

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/DiaryAPI.git
```

### 2️⃣ Navigate to the project folder

```bash
cd DiaryAPI
```

### 3️⃣ Restore dependencies

```bash
dotnet restore
```

### 4️⃣ Configure Database

Update your connection string in:

```
appsettings.json
```

Run migrations:

```bash
dotnet ef database update
```

### 5️⃣ Run the project

```bash
dotnet run
```

---

## 🌐 Access API

Once the server starts, open:

👉 Swagger UI:

```
http://localhost:<port>/swagger
```

👉 Example API base URL:

```
http://localhost:<port>/api/diary
```

---

## 📂 Project Structure

```
DiaryAPI/
│
├── Controllers/      # API Controllers
├── Models/           # Data models
├── Data/             # DbContext & database config
├── Migrations/       # EF Core migrations
├── Program.cs        # App configuration
└── appsettings.json  # Configuration
```

---

## 🎯 Learning Outcome

Through this project, I gained hands-on experience in:

* Building RESTful APIs
* Working with Entity Framework Core
* Implementing CRUD operations
* API testing using Swagger
* Structuring scalable backend applications

---

## 📌 Future Improvements

* 🔐 JWT Authentication & Authorization
* 🔍 Search & filtering APIs
* ☁️ Cloud deployment (Azure/AWS)
* 📊 Logging & monitoring

---

## 🙌 Acknowledgements

* Microsoft Documentation
* ASP.NET Core Community

---

## 📧 Contact

**Name:** Deepayan Bhattacharyya
**GitHub:** https://github.com/your-username

---

⭐ If you find this project useful, consider giving it a star!
