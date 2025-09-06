# 🎵 Music Store Management System

[![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![Visual Studio](https://img.shields.io/badge/Visual%20Studio-5C2D91.svg?style=for-the-badge&logo=visual-studio&logoColor=white)](https://visualstudio.microsoft.com/)
[![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)

> A comprehensive console-based music store management system built with C++ and Object-Oriented Programming principles, featuring complete CRUD operations, user authentication, and order processing.

## ✨ Features

### 🔐 Admin Dashboard
- **Secure Authentication** - Multi-layer admin login system
- **Complete Music Management**
  - 📝 **Create** - Add new music entries with detailed metadata
  - 🔍 **Read** - Advanced search by ID, category, type, name, artist, or year
  - ✏️ **Update** - Modify existing music information
  - 🗑️ **Delete** - Remove music entries with confirmation
- **Real-time Inventory** - Live music catalog management

### 👥 Customer Portal
- **Account Management** - Registration and secure login system
- **Music Discovery** - Browse complete catalog with detailed information
- **Smart Ordering** - Intuitive purchase system with balance tracking
- **Payment Processing** - Automatic balance deduction and transaction history
- **Profile Management** - View and manage account details

### 🛠️ Technical Excellence
- **File-Based Persistence** - Reliable data storage using structured text files
- **Object-Oriented Architecture** - Clean inheritance hierarchy and encapsulation
- **Robust Error Handling** - Comprehensive input validation and error recovery
- **Enhanced Console UI** - Color-coded interface for improved user experience

## 🏗️ System Architecture

### Class Hierarchy
```mermaid
graph TD
    A[user - Base Class] --> B[Admin]
    A --> C[customer]
    C --> D[order]
    A --> E[music_store]
```

### Core Components

| Class | Responsibility | Key Features |
|-------|---------------|--------------|
| `user` | Base authentication | ID management, password handling, registration dates |
| `Admin` | Administrative functions | Music CRUD operations, system management |
| `customer` | Customer management | Account creation, authentication, profile management |
| `order` | Transaction processing | Purchase handling, balance management, order history |
| `music_store` | Catalog management | Music database operations, search functionality |

## 📂 Project Structure

```
MUSIC-STORE-MANAGEMENT-SYSTEM/
├── 📄 Music_Store_System.cpp    # Application entry point & main menu
├── 👤 user.h & user.cpp         # Base user class implementation
├── 🔐 Admin.h & Admin.cpp       # Admin functionality & authentication
├── 🎵 music_store.h & music_store.cpp  # Music catalog management
├── 👥 customer.h & customer.cpp # Customer account management
├── 🛒 order.h & order.cpp       # Order processing & payments
├── 📊 admin.txt                 # Admin credentials database
├── 👤 customer.txt              # Customer information database
├── 🎼 music.txt                 # Music catalog database
├── 🔧 OOP.vcxproj              # Visual Studio project configuration
└── 📖 README.md                # Project documentation
```

## 🚀 Quick Start

### Prerequisites
- **C++ Compiler** (GCC 7.0+, Clang 5.0+, or Visual Studio 2017+)
- **Windows OS** (for system-specific commands)
- **Terminal/Command Prompt** access

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd music-store-management-system
   ```

2. **Compile the project**
   ```bash
   # Using GCC/MinGW
   g++ -std=c++11 -o music_store Music_Store_System.cpp user.cpp Admin.cpp music_store.cpp customer.cpp order.cpp
   
   # Using Visual Studio
   # Open OOP.vcxproj and press Ctrl+Shift+B to build
   ```

3. **Run the application**
   ```bash
   ./music_store.exe
   ```

## 📋 User Manual

### 🔑 Default Credentials

#### Admin Access
```
ID: adm_100
Password: securepass
```

#### Sample Customer Accounts
| Customer ID | Password | Balance |
|-------------|----------|---------|
| `cu_101` | `p@ss_101` | $500.00 |
| `cu_102` | `p@ss_102` | $750.00 |
| `cu_103` | `p@ss_103` | $300.00 |
| `cu_104` | `p@ss_104` | $1000.00 |
| `cu_105` | `p@ss_105` | $450.00 |

### 🎯 Usage Guide

#### Admin Workflow
1. **Login** → Enter admin credentials
2. **Music Management** → Select operation:
   - 🔍 Search music by various criteria
   - ➕ Add new music entries
   - ✏️ Update existing records
   - 🗑️ Delete music entries
3. **System Management** → Monitor and maintain database

#### Customer Workflow
1. **Account Setup** → Register new account or login
2. **Browse Catalog** → Explore available music
3. **Place Orders** → Select music and complete purchase
4. **Account Management** → View balance and order history

## 💾 Data Management

### Database Schema

#### Admin Records (`admin.txt`)
```
Format: ID | Password | Registration_Date | Name | Email
Example: adm_100 | securepass | 2024-01-01 | John Admin | admin@musicstore.com
```

#### Customer Records (`customer.txt`)
```
Format: ID | Password | Registration_Date | Name | Address | Email | Credit_Score | Balance
Example: cu_101 | p@ss_101 | 2024-01-15 | Alice Johnson | 123 Main St | alice@email.com | 750 | 500.00
```

#### Music Catalog (`music.txt`)
```
Format: ID | Category | Type | Name | Artist | Year
Example: m_001 | Rock | Album | Bohemian Rhapsody | Queen | 1975
```

## 🔧 Technical Implementation

### Key Design Patterns
- **Inheritance** - Hierarchical class structure for code reusability
- **Encapsulation** - Protected data members with controlled access
- **Polymorphism** - Virtual functions for dynamic behavior
- **File I/O Management** - Structured data persistence layer

### Performance Features
- **Efficient Search** - Optimized algorithms for music discovery
- **Memory Management** - Dynamic allocation for scalable data handling
- **Input Validation** - Comprehensive error checking and sanitization
- **Modular Design** - Loosely coupled components for maintainability

## 🎓 Educational Value

### Learning Outcomes
- ✅ **Object-Oriented Programming** - Classes, inheritance, polymorphism
- ✅ **File Handling** - Reading, writing, and managing persistent data
- ✅ **Data Structures** - Arrays, strings, and custom data types
- ✅ **Algorithm Design** - Search, sort, and data manipulation algorithms
- ✅ **Software Engineering** - Modular design and code organization
- ✅ **User Interface Design** - Console-based application development

### Best Practices Demonstrated
- **Clean Code** - Readable, maintainable, and well-documented code
- **Error Handling** - Robust exception management and user feedback
- **Security** - Basic authentication and data validation
- **Testing** - Built-in validation and error recovery mechanisms

## 🤝 Contributing

We welcome contributions to improve this educational project!

### How to Contribute
1. 🍴 Fork the repository
2. 🌟 Create a feature branch (`git checkout -b feature/amazing-feature`)
3. 💻 Make your changes
4. ✅ Test thoroughly
5. 📝 Commit your changes (`git commit -m 'Add amazing feature'`)
6. 🚀 Push to the branch (`git push origin feature/amazing-feature`)
7. 🔄 Open a Pull Request

### Areas for Enhancement
- 🌐 Web-based interface
- 🗄️ Database integration (MySQL/PostgreSQL)
- 🔐 Advanced security features
- 📊 Analytics and reporting
- 🎨 GUI implementation

## 📄 License

This project is developed for **educational purposes** and **portfolio demonstration**.

### Usage Rights
- ✅ Educational use and learning
- ✅ Portfolio showcase
- ✅ Code reference and study
- ✅ Non-commercial modifications

## 🙏 Acknowledgments

- **C++ Community** for excellent documentation and resources
- **Object-Oriented Programming** principles and best practices
- **Educational institutions** promoting hands-on learning

---

<div align="center">

**🎵 Crafted with passion for music and code 🎵**

*Demonstrating the power of Object-Oriented Programming in C++*

[![Made with C++](https://img.shields.io/badge/Made%20with-C%2B%2B-blue?style=flat-square&logo=c%2B%2B)](https://isocpp.org/)
[![Educational Project](https://img.shields.io/badge/Type-Educational-green?style=flat-square)](https://github.com)

</div>
