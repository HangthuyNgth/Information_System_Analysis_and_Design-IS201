# TRAIN TICKET MANAGEMENT SYSTEM

## Overview
The **Metro Ticket Management System** is a comprehensive solution designed to streamline the urban railway ticketing and operation process. The system integrates multiple platforms—including a **Mobile App** for passengers, a **Metro Kiosk** for Gate-in/Gate-out, and a **Web Admin Dashboard** for system administrators—to deliver a seamless, automated, and efficient experience.
- [Report Link](https://drive.google.com/file/d/1R3XdZ40EFumNQLr6Yf-0mzrJgWzvrc66/view?usp=sharing)

## Key Features & Functional Modules

### 1. Customer Portal (Mobile App) [Figma Design Link](https://www.figma.com/proto/YYT5BJMBEmuxzDAWRNmYew/METRO_MANAGEMENT?node-id=25-2&t=1AjfS3K9j9tNzheI-1&scaling=scale-down&content-scaling=fixed&page-id=23%3A2&starting-point-node-id=53%3A432&show-proto-sidebar=1)
![Customer & Guest Operations](./assets/UML/out/assets/UML/Use%20Case%20Diagram/UC_Customer-Guest.png)
- **Ticket Management**:
  - Buy tickets and complete payments via the external Payment Gateway.
  - View purchased tickets and display QR codes for gate scanning.
  - Enter promo/ticket codes and view transaction history.
- **Other Services**:
  - View metro line and schedule information.
  - Send feedback to the system.
- **Metro Gate Access**: Scan/tap digital ticket QR codes at the gate.

### 2. System Administration (Web Admin Dashboard) [Figma Design Link](https://www.figma.com/proto/YYT5BJMBEmuxzDAWRNmYew/METRO_MANAGEMENT?node-id=54-2424&t=plIHjhjkumr0vDmJ-1&scaling=scale-down&content-scaling=fixed&page-id=17%3A3&starting-point-node-id=33%3A37)
![System Admin Operations](./assets/UML/out/assets/UML/Use%20Case%20Diagram/UC_System%20Admin.png)
- **Administrator Management**: Manage menus, roles/authorities, and system users (search, view details, add, update, delete, export).
- **Code & Configuration**: Manage system configurations and system codes.
- **Metro Operations**:
  - Manage metros, metro lines, stations, and assign stations to lines.
  - Manage train schedules (add, update, delete, search, export).
- **Ticket & Fare Management**:
  - Manage tickets (search, view details, cancel/refund, export).
  - Manage fare policies (add, update, delete, search, export).
- **Monitoring & Reporting**:
  - View dashboard with ticket and revenue statistics, filter data, and export reports.
  - View, search, and export system logs.
    
### 3. Guest Services (Metro Kiosk) [Figma Design Link](https://www.figma.com/proto/YYT5BJMBEmuxzDAWRNmYew/METRO_MANAGEMENT?node-id=100-153&t=TT2sebmI7qs3bK1E-1&scaling=contain&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=100%3A153)
- **Buy Ticket**: Purchase tickets directly at the kiosk via the Payment Gateway:
  - Print single-use paper QR tickets.
  - Issue day pass cards.
- **Return Day Pass Card**: Return cards and receive automatic deposit refunds via the Payment Gateway.
- **Metro Gate Access**: Scan/tap physical tickets or day pass cards at the gate.

### Account Management
![Account Management](./assets/UML/out/assets/UML/Use%20Case%20Diagram/UC_Account.png)
- **Customer (Mobile App)**: Register, login, logout, and manage personal profile.
- **System Admin (Web Admin)**: Login, logout, and manage administrator profile.

### External Integrations
- **Payment Gateway**: Handles ticket payments and day-pass deposit refunds.
- **Metro Gate System**: Validates tickets and cards when passengers enter or exit stations.

 
## Technologies Used
- **Design UI/UX**: Figma
- **Development Tools**: NetBeans, SQL Server, Java
- **Diagram Design**: Draw.io
- **Project Management**: Trello, Microsoft Teams, Google Drive
- **Version Control**: Git/GitHub

## Future Enhancements
- Expand real-time notifications for train delays and schedule changes.
- Support additional e-wallets and contactless payment methods at kiosks and mobile apps.
- Implement advanced analytics and AI-driven demand forecasting for optimal train scheduling.

## 🗺️ System Use Case Diagrams

### 1. Account Management
![Account Management](./assets/UML/out/assets/UML/Use%20Case%20Diagram/UC_Account.png)

### 2. Customer & Guest Operations
![Customer & Guest Operations](./assets/UML/out/assets/UML/Use%20Case%20Diagram/UC_Customer-Guest.png)

### 3. System Admin Operations
![System Admin Operations](./assets/UML/out/assets/UML/Use%20Case%20Diagram/UC_System%20Admin.png)
