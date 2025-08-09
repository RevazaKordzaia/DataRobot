# UiPath Automation Project

## 📌 Overview
This project automates data processing using UiPath.  
It reads input data, processes it according to business rules, and outputs results to a dynamically generated CSV file.  
All file paths are dynamic, meaning the automation works on any machine without modifying absolute paths.

---

## ⚙ Features
- **Dynamic file paths** — no hardcoded `C:\Users\...` locations.
- **Automatic CSV export** with `Write CSV` activity.
- **Modular workflows** for better maintainability.
- **Cross-platform compatibility** (works on any Windows PC with UiPath installed).

---

## 🗂 Project Structure
ProjectFolder/
│-- Main.xaml # Main workflow
│-- Data/ # Input/Output files
│ ├── Input.csv
│ └── Output.csv
│-- Config/ # Optional configuration files
│-- README.md # Project documentation


---

## 🚀 How to Run
1. **Open in UiPath Studio**  
   - Launch UiPath Studio and open the project folder.
2. **Check input files**  
   - Place your input data in the `Data` folder.
3. **Run the automation**  
   - Press **Run** in UiPath Studio or use UiPath Assistant.

---

## 📄 Dynamic File Paths Example
Instead of:
```vb
"C:\Users\username\Documents\UiPathProject\Data\Output.csv"
use 
outputPath = Path.Combine(Environment.CurrentDirectory, "Data", "Output.csv")


📥 Output
Processed CSV file will be created inside the Data folder.

🔧 Requirements
UiPath Studio (Community or Enterprise)

.NET Framework 4.6+

Access to any required applications or APIs used in the automation.

