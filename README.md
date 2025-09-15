# Nike Factory APP 🏭

An **INCREDIBLE** Excel VBA application for managing a Nike production factory with advanced user interface, automatic document generation, and **real-time updates** across all Excel sheets!

> ⚠️ **WINDOWS ONLY** - This application requires Microsoft Excel on Windows to function properly.

## 📋 Description

This Excel VBA application is a **REVOLUTIONARY** integrated management system for a Nike factory.

## 🚀 **INCREDIBLE FEATURES**

### ⚡ **REAL-TIME AUTOMATIC UPDATES**
- **All Excel sheets update automatically** as soon as data is modified
- **Instant synchronization** between inventory, invoices, movements, and reports
- **Automatic calculations**: prices, quantities, totals, VAT - everything recalculated in real-time
- **No need to refresh**: the application handles everything automatically!

### 🎯 **INTELLIGENT SYSTEM**
- **Complete inventory management** with real-time tracking and automatic alerts
- **Automated invoicing system** with professional PDF generation
- **Inventory and production movement management** with complete traceability
- **Modern user interface** with custom forms and intuitive navigation
- **Integrated database** for items and customers with instant search

### 🔄 **MAGICAL SYNCHRONIZATION**
When you:
- ✨ **Add an item** → Inventory updates automatically
- ✨ **Create an invoice** → Movements and inventory are updated instantly
- ✨ **Modify a price** → All invoices and calculations recalculate automatically
- ✨ **Add a customer** → They appear immediately in all forms
- ✨ **Generate a report** → Data is always up-to-date in real-time

## 📁 Project Structure

```
Nike_Factory_VBA/
├── Nike_Factory_APP.xlsm           # Main Excel application with VBA macros
├── Images/                         # Item images and Nike logos
│   ├── logo.png / nike.png        # Company logos
│   ├── article1.jpg to article15.jpg # Product images
│   └── A00001.png, A00002.jpg     # Item references
├── PDF/                           # Automatically generated documents
│   ├── Facture_F0182.pdf         # Customer invoices
│   ├── Facture_F0187.pdf
│   ├── Mouvements_2025-07-31_090410.pdf # Movement reports
│   └── Stock_2025-09-15_090136.pdf      # Inventory status
├── README.md                      # Project documentation
└── LICENSE                        # MIT open source license
```

## 🎯 VBA Architecture

### 📋 Worksheets
- **Home** - Main homepage and navigation
- **Param** - System parameters and configuration
- **Clients** - Customer database management
- **Articles** - Product catalog with SKU
- **Invoices** - Invoicing system and line items
- **Mouv** - Inventory movements and traceability
- **Reports** - Templates and automatic generation

### 🔧 User Forms
- **UF_ArticleSKU** - Article and SKU management
- **UF_Client** - Customer form
- **UF_FacturePDF** - PDF invoice generation
- **UF_StockMini** - Minimum stock alerts
- **UserForm1** - Main form

### ⚙️ Code Modules
- **Module1 to Module7** - Business logic and utility functions
- **GenerateInvoicePDF** - Automatic PDF invoice generation
- **Inventory Management** - Automatic calculations and updates

## 🚀 Installation and Usage

### 1. **Prerequisites**
- 🚫 **WINDOWS ONLY** - This application DOES NOT WORK on Mac
- Microsoft Excel 2016 or higher (Windows)
- VBA macros enabled (see detailed procedure below)
- File access authorization (for PDF generation)

### 2. **🔧 Excel Macro Configuration (REQUIRED)**

#### **Method 1: Global macro configuration**

1. **Open Excel** (without opening the application file)

2. **Go to Excel Options:**
   - **Excel 2016/2019/365**: `File` → `Options`
   - **Excel 2013**: `File` → `Options`
   - **Excel 2010**: `File` → `Options`

3. **Trust Center:**
   - In the Options window, click `Trust Center` (in the left menu)
   - Click the `Trust Center Settings...` button

4. **Macro Settings:**
   - In the left menu, click `Macro Settings`
   - **Choose recommended option**: `Disable all macros with notification`
   - ✅ **Check**: `Trust access to the VBA project object model`
   - Click `OK` then `OK`

#### **Method 2: Add trusted location (RECOMMENDED)**

1. **In the Trust Center:**
   - Click `Trusted Locations` (in the left menu)

2. **Add new location:**
   - Click `Add new location...`
   - **Path**: Select the folder where your application is located
     ```
     C:\Users\YourName\Documents\Nike_Factory_VBA\
     ```
   - ✅ **Check**: `Subfolders of this location are also trusted`
   - **Description**: `Nike Factory VBA Application`
   - Click `OK`

#### **Method 3: Activation on opening**

If you haven't configured trusted locations:

1. **Open the file** `Nike_Factory_APP.xlsm`
2. **Yellow security bar** appears at the top
3. **Click** `Enable Content` or `Enable Macros`
4. **Important**: This action must be repeated each time you open if the location is not trusted

### 3. **📁 File Installation**

```bash
# Required structure:
Nike_Factory_VBA/
├── Nike_Factory_APP.xlsm     # ← Main file
├── Images/                   # ← Images folder REQUIRED
├── PDF/                      # ← PDF folder REQUIRED
└── Screenshots/              # ← Documentation screenshots
```

**Installation:**
1. Download the complete `Nike_Factory_VBA/` folder
2. Keep the folder structure (Images/ and PDF/ required)
3. Open `Nike_Factory_APP.xlsm` and allow macros

### 4. **🎯 First Use**

1. **Open** `Nike_Factory_APP.xlsm`
2. **Verify** that macros are enabled (no yellow security bar)
3. **Start** with the "Home" sheet
4. **Configure** settings in the "Param" tab
5. **Add** the first customers and items
6. **Test** PDF invoice generation
7. **The system is ready** to work!

### 5. **⚠️ Common Issues Troubleshooting**

#### **Macros don't execute:**
- Verify that the location is trusted OR
- Click "Enable Content" each time you open

#### **Error during PDF generation:**
- Verify that the `PDF/` folder exists and is writable
- Check folder permissions

#### **Item images don't display:**
- Verify that the `Images/` folder is present
- Verify that image file names match the references

## 📊 Features

### 🛍️ Complete Management
- **Items**: Catalog with images, automatic SKU, prices and stock alerts
- **Customers**: Database with history and billing information
- **Inventory**: Automated entries/exits, real-time inventory, traceability

### 📄 Invoicing and Reports
- **Automatic PDFs**: Invoices with numbering and tax calculations
- **Analytics**: Inventory status, movements, sales with PDF export
- **Integrated Email**: Direct invoice sending

### ⚡ Exceptional Performance
- **Real-time synchronization**: All sheets update automatically
- **Instant calculations**: Prices, quantities, totals recalculated in real-time
- **Intelligent interface**: Auto-completion, validation, contextual suggestions

## 🛠️ Technologies Used

- **Microsoft Excel** - User interface and database
- **VBA (Visual Basic for Applications)** - Business logic and automation
- **UserForms** - Custom user interfaces
- **PDF Generation** - Automatic document creation
- **File System Object** - File and folder management

## 🖥️ Screenshots

### 🏠 Main Interface
![Nike Factory APP - Home Page](Images/Capture%20d'écran%202025-09-15%20091352.png)

*Nike Factory APP main dashboard with navigation menu and control center*

### 📸 Additional Screenshots
Screenshots showing:
- Input forms and data entry interfaces
- Generated reports and analytics
- VBA code of main modules
- Different worksheets and functionalities

## 📝 Important Notes

### ⚠️ System Compatibility

**🚫 WINDOWS ONLY** - This application does not work on Mac/Linux

**Reasons:**
- Windows-exclusive APIs, ActiveX controls, Windows-specific PDF generation
- **Mac Solution**: Use a Windows virtual machine (Parallels, VMware)

**Windows Requirements:**
- Excel 2016+ with VBA macros enabled
- `Images/` and `PDF/` folders required
- File access for PDF generation

### 📋 Maintenance
- **Security**: Regular backup, signed macros
- **Maintenance**: Minimum stock verification, periodic PDF archiving

## 🚀 Deployment

**Quick Installation:**
1. Download complete `Nike_Factory_VBA/`
2. Configure trusted locations (see installation section)
3. Open `Nike_Factory_APP.xlsm`

**Update:** Replace the `.xlsm`, keep `Images/` and `PDF/`





## 🤝 Contributing

To contribute to this project:
1. **Fork** the repository
2. **Clone** your fork locally
3. **Create** a branch for your feature
4. **Test** your changes in Excel
5. **Commit** your changes
6. **Push** to your branch
7. **Open** a Pull Request

## 📞 Support

For any questions or issues:
- First check the screenshots in `Screenshots/`
- Verify that all macros are enabled
- Ensure folders are properly structured

## 📄 License

This project is **open source** under MIT license.

✅ **Free to use** - Use in your personal or professional projects
✅ **Free to modify** - Adapt the code to your needs
✅ **Free to distribute** - Share and redistribute freely

See the `LICENSE` file for complete details.

---

*🏭 Developed to optimize Nike factory operations management*
*📊 Modern VBA interface with automatic document generation*
