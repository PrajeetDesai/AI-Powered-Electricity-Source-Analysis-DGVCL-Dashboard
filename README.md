# ⚡ AI-Powered Electricity Source Analysis – DGVCL Dashboard

A web dashboard for tracking and analysing electricity bills and power sources for **DGVCL** (Dakshin Gujarat Vij Company Ltd.) consumers. It reads DGVCL bill PDFs automatically, records Solar, Wind, Hybrid and Onsite Solar PPA data, splits costs across group companies (IC/JV), and produces savings reports that can be exported to Excel or emailed.

![Home Dashboard](Screenshot%202026-06-02%20151342.png)

---

## ✨ Features

| Module | What it does |
|---|---|
| **Fill Form (DGVCL Invoice)** | Upload a DGVCL bill PDF and the tool extracts the bill fields (units, demand, charges, rebates, net payable, per-unit cost). Verify the values, then save them to the database. |
| **Solar PPA** | Enter monthly Solar PPA data: capacity, DGVCL credit, developer invoice, set-off units. Savings are calculated for you. |
| **Wind PPA** | Same as Solar PPA, for wind power purchase agreements. |
| **Hybrid PPA** | Hybrid PPA entry, including transmission charges. |
| **Onsite Solar** | Plant-wise entry for rooftop/onsite solar: installed capacity, generation units, per-unit cost and savings. |
| **Edit Rates** | Set demand-charge slabs, penalty, validation %, energy rates per consumer, fuel charge, PF rebate, TOU and ED rates. |
| **Log History** | See every saved invoice and PPA entry with its time, consumer number and bill month. |
| **Analysis** | Search by bill month, consumer number and company to get the Grid, PPA Summary and Onsite Plant reports. |
| **IC/JV Grid** | Split grid units across group companies (HE, LMTG, LMB, ESP, SFU, HOWDEN, HCU, LTSSHF, CTCW, MHC, BH) for each consumer. |
| **IC/JV Onsite Solar** | The same company-wise split for onsite solar. |
| **Databases** | Browse any saved table, filtered by consumer and month range, and email the result. |
| **Export Center** | Choose reports and a financial year, then download an Excel file, send it by email now, or schedule the email. |

---

## 🛠️ Tech Stack

- **Framework:** ASP.NET Core Razor Pages (C#)
- **IDE:** Visual Studio 2022 (v17.14)
- **Database:** <!-- TODO: e.g. SQL Server / SQLite / MySQL -->
- **PDF extraction:** <!-- TODO: library or AI service used to read bills -->
- **Frontend:** HTML, CSS, JavaScript, Font Awesome icons

---

## 📋 Prerequisites

Install these before running the project:

1. **[.NET SDK](https://dotnet.microsoft.com/download)** <!-- TODO: version, e.g. 8.0 -->
2. **[Visual Studio 2022](https://visualstudio.microsoft.com/)** with the *ASP.NET and web development* workload (or VS Code with the C# Dev Kit)
3. **Database server** <!-- TODO: e.g. SQL Server Express + SSMS -->
4. **Git**

---

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/PrajeetDesai/AI-Powered-Electricity-Source-Analysis-DGVCL-Dashboard.git
cd AI-Powered-Electricity-Source-Analysis-DGVCL-Dashboard
```

### 2. Set up the database

1. Create an empty database, e.g. `ElectricityDashboardDB`.
2. Create the tables. <!-- TODO: point to your SQL script or EF migration, e.g. `Database/schema.sql` or `dotnet ef database update` -->

### 3. Configure `appsettings.json`

Open `appsettings.json` and fill in your own values:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=ElectricityDashboardDB;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "EmailSettings": {
    "SmtpServer": "smtp.gmail.com",
    "Port": 587,
    "SenderEmail": "your-email@example.com",
    "Password": "your-app-password"
  }
}
```

> ⚠️ Never commit real passwords or API keys. Keep them in [User Secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) or environment variables.

### 4. Run it

**Option A: Visual Studio**
1. Open `ElectricityDashboard.sln`.
2. Wait for NuGet packages to restore.
3. Press **F5** (or click ▶ **https**).

**Option B: Command line**
```bash
dotnet restore
dotnet build
dotnet run
```

### 5. Open the dashboard

Go to **https://localhost:7176** in your browser. If the browser warns about the development certificate, run `dotnet dev-certs https --trust` once.

---

## 📖 How to Use

### Step 1: Set your rates (first time only)
Open **Edit Rates** and check the demand-charge slabs, energy rate for each consumer number, fuel charge, PF rebate, TOU and ED rates. Click **Save Settings**. All calculations use these values.

![Edit Rates](Screenshot%202026-06-02%20151535.png)

### Step 2: Add a DGVCL bill
1. Open **Fill Form**.
2. Click **Choose File** and select the DGVCL bill PDF. The fields fill in automatically. (Use **Manual Scanning** to type the values yourself.)
3. Check the values. Highlighted fields are calculated by the tool, so compare them with the bill.
4. Click **Save DB**.

![DGVCL Invoice](Screenshot%202026-06-02%20151428.png)

### Step 3: Add PPA and Onsite Solar data
Open **Solar PPA**, **Wind PPA**, **Hybrid PPA** or **Onsite Solar** and enter the bill month, consumer number and the values from the developer invoice. Use **+ Add Form** to enter several records at once, then click **Save All to DB**. Savings fields are calculated for you.

![Solar PPA](Screenshot%202026-06-02%20151503.png)

### Step 4: Split costs across companies (IC/JV)
Open **IC/JV Grid** or **IC/JV Onsite Solar**, pick a bill month, enter each company's percentage share for every consumer, and click **Save**.

![IC/JV Grid](Screenshot%202026-06-02%20152714.png)

### Step 5: Analyse
Open **Analysis**, enter the bill month, consumer number and company name, then click **Search** to see the:
- **DGVCL Grid Report**: units, demand charges, energy charges, savings
- **PPA Summary Report**: total cost, per-unit cost, savings per PPA unit
- **Onsite Plant Report**: generation, charges, savings

![Analysis](Screenshot%202026-06-02%20152642.png)

### Step 6: Review history and data
- **Log History**: every saved entry with a timestamp.
- **Databases**: choose a table, consumer and month range, click **Filter**, and optionally **Email This Data**.

![Databases](Screenshot%202026-06-02%20152759.png)

### Step 7: Export and email reports
Open **Export Center**, set the consumer and financial year (optional), tick the reports you want, then choose:
- **Download Excel**
- **Send Email Now**
- **Schedule Email**

![Export Center](Screenshot%202026-06-02%20152817.png)

---

## 🖼️ More Screenshots

| Wind PPA | Hybrid PPA |
|---|---|
| ![Wind PPA](Screenshot%202026-06-02%20151514.png) | ![Hybrid PPA](Screenshot%202026-06-02%20151518.png) |

| Onsite Solar | Bill History Log |
|---|---|
| ![Onsite Solar](Screenshot%202026-06-02%20151529.png) | ![Log History](Screenshot%202026-06-02%20152558.png) |

| IC/JV Onsite Solar | Invoice Save |
|---|---|
| ![IC/JV Onsite Solar](Screenshot%202026-06-02%20152727.png) | ![Invoice Save](Screenshot%202026-06-02%20151435.png) |

---

## 🧯 Troubleshooting

| Problem | Fix |
|---|---|
| `Cannot open database` / connection error | Check the database server is running and the connection string in `appsettings.json` is correct. |
| Port 7176 already in use | Change `applicationUrl` in `Properties/launchSettings.json`. |
| PDF fields come out empty | Make sure it's an original digital DGVCL bill, not a scanned photo, or use **Manual Scanning**. |
| Emails don't send | Check the SMTP settings. Gmail needs an [App Password](https://support.google.com/accounts/answer/185833). |
| HTTPS certificate warning | Run `dotnet dev-certs https --trust`. |

---

## 👤 Author

**Prajeet G Desai** · GitHub: [@PrajeetDesai](https://github.com/PrajeetDesai)

If you find this project useful, consider giving it a ⭐!
