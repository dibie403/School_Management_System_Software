<div align="center">

<img src="assets/banner.png" alt="School Management System" width="100%"/>

<br/>

### A robust desktop application for managing student registration, records, results and school analytics, all in one place.

<br/>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![CustomTkinter](https://img.shields.io/badge/CustomTkinter-GUI-1e6fe0?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-2ea44f?style=for-the-badge)

[Features](#-key-features) •
[Demo Login](#-demo-login) •
[Getting Started](#-getting-started) •
[Tech Stack](#-technology-stack) •
[How It Works](#-how-it-works) •
[Contributing](#-contributing)

</div>

---

## 📖 About

The **School Management System** is a desktop application built with **Python**, using **Tkinter / CustomTkinter** for the interface and **SQLite** for data storage. It simplifies school administration by handling the core day-to-day operations: **student registration, record keeping, results tracking and reporting**.

It is ideal for educational institutions that want to streamline administrative tasks and improve record management. It is scalable and easy to adapt to the specific needs of your school.

<div align="center">
  <img src="assets/dashboard-preview.jpg" alt="Dashboard preview" width="90%"/>
  <br/>
  <sub><i>Dashboard preview (illustrative). Replace with your own screenshots in <code>/assets</code>.</i></sub>
</div>

---

## ✨ Key Features

| | Feature | Description |
|---|---|---|
| 🔐 | **User Authentication** | Secure login system with role-based access control. |
| 📝 | **Student Registration** | Quick and easy registration that stores essentials like matriculation number, department and contact information. |
| 📚 | **Records & Results** | Comprehensive student data storage. Authorized users can view, search and edit records as needed. |
| 📊 | **Data Visualization** | Charts and graphs give an overview of student demographics and academic performance. |
| 🔍 | **Smart Search** | Retrieve student information fast by matriculation number, department or level. |
| 🗄️ | **Database Administration** | Admins can add, update or delete records, with options to export data for external use. |
| 📤 | **Excel Export** | Export reports and records straight to an Excel file. |

---

## 🔑 Demo Login

Want to try it out? Use the demo credentials below:

| Field | Value |
|:---:|:---:|
| **Username** | `Project` |
| **Password** | `1234` |

> ⚠️ **Note:** These credentials are for demonstration purposes only. Change them before using the system in a real school environment.

---

## 🚀 Getting Started

### Option 1: Run the executable (recommended)

**No installation needed.**

1. Go to the [**Releases**](../../releases) page.
2. Download the latest `.exe` file.
3. Double-click to run it.
4. Log in with the [demo credentials](#-demo-login).

### Option 2: Run from source

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. (Optional) Create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux

# 3. Install dependencies
pip install customtkinter matplotlib pandas openpyxl pillow

# 4. Launch the app
python main.py
```

> Replace `main.py` with the name of your project's entry file.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Backend** | Python, SQLite (data storage) |
| **Frontend** | Tkinter, CustomTkinter (enhanced UI) |
| **Reports** | Excel export |

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A[🔐 Login] --> B[📊 Dashboard]
    B --> C[🗄️ Database]
    C --> D[📤 Reports]
    B --> E[🔍 Search]
    C --> F[📝 Registration]
```

1. **Login:** Users sign in to access system functionality based on their role.
2. **Dashboard:** Displays data visualizations for an at-a-glance view of school statistics.
3. **Database:** Authorized users can add, view, update or delete student records with ease.
4. **Reports:** Export data into an Excel file for sharing, printing or further analysis.

---

## 📂 Suggested Project Structure

```text
school-management-system/
├── assets/
│   ├── banner.svg
│   └── dashboard-preview.svg
├── main.py
├── database/
│   └── school.db
├── README.md
└── requirements.txt
```

> Adjust this to match your actual folder layout.

---

## 🗺️ Roadmap

- [x] Role-based login
- [x] Student registration and records
- [x] Search by matric number, department and level
- [x] Dashboard charts
- [x] Excel export
- [ ] Attendance tracking
- [ ] Fee and payment management
- [ ] Result slip / transcript PDF generation
- [ ] Cloud database support

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m "Add AmazingFeature"`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">

### ⭐ If you found this project useful, please give it a star!

Made with ❤️ using Python

</div>
