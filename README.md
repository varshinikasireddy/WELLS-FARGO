# Wells Fargo Financial Counselor System

A Spring Boot application implementing a comprehensive data model for a financial portfolio management platform using JPA (Java Persistence API).

## 📋 Project Overview

This project is part of the Wells Fargo Software Engineering Virtual Experience Program on Forage. It demonstrates the implementation of a relational data model for managing financial advisors, clients, portfolios, and securities using Spring Boot and JPA.

## 🏗️ Data Model Architecture

The system implements a hierarchical relationship structure:

```
Advisor (1) ──→ (many) Clients ──→ (many) Portfolios ──→ (many) Securities
```

### Entity Relationships

#### 1️⃣ **Advisor**
- Manages multiple clients
- **Fields**: advisorId, firstName, lastName, address, phone, email

#### 2️⃣ **Client**
- Assigned to one advisor
- Can have multiple portfolios
- **Fields**: clientId, firstName, lastName, address, phone, email
- **Relationship**: `@ManyToOne` with Advisor

#### 3️⃣ **Portfolio**
- Belongs to one client
- Contains multiple securities
- **Fields**: portfolioId, portfolioName, creationDate
- **Relationship**: `@ManyToOne` with Client

#### 4️⃣ **Security**
- Held within one portfolio
- **Fields**: securityId, securityName, category, purchaseDate, purchasePrice, quantity
- **Relationship**: `@ManyToOne` with Portfolio

## 🛠️ Technologies Used

- **Java 19**
- **Spring Boot 3.0.4**
- **Spring Data JPA** - Object-Relational Mapping
- **H2 Database** - In-memory database for development
- **Maven** - Build and dependency management

## 📁 Project Structure

```
src/main/java/com/wellsfargo/counselor/
├── Entrypoint.java                    # Spring Boot application entry point
└── entity/
    ├── Advisor.java                   # Advisor entity
    ├── Client.java                    # Client entity
    ├── Portfolio.java                 # Portfolio entity
    └── Security.java                  # Security entity
```

## ✅ JPA Implementation Features

All entities follow JPA best practices:

- ✅ Annotated with `@Entity`
- ✅ Auto-generated primary keys using `@Id` and `@GeneratedValue()`
- ✅ Column constraints with `@Column(nullable = false)`
- ✅ Relationship mappings (`@ManyToOne`, `@JoinColumn`)
- ✅ Protected no-argument constructor for JPA
- ✅ Public constructor initializing all fields
- ✅ Complete getter and setter methods

## 🚀 Getting Started

### Prerequisites
- Java 19 or higher
- Maven 3.6+

### Running the Application

1. **Clone the repository**
   ```bash
   git clone https://github.com/varshinikasireddy/WELLS-FARGO.git
   cd WELLS-FARGO
   ```

2. **Build the project**
   ```bash
   ./mvnw clean install
   ```

3. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```

## 📝 Key Implementation Details

### Database Configuration
- Uses H2 in-memory database for development
- Auto-configuration disabled in main application class
- Entities automatically mapped to database tables via JPA

### Entity Design Patterns
- **Temporal Data**: Created using `@Temporal(TemporalType.DATE)` for date fields
- **Decimal Precision**: Financial values use `BigDecimal` with specified precision
- **Foreign Keys**: Managed through `@JoinColumn` annotations

## 🎯 Learning Outcomes

This project demonstrates:
- Understanding of relational database design
- JPA entity mapping and relationships
- Spring Boot application structure
- Object-Relational Mapping (ORM) concepts
- Financial domain modeling

## 👤 Author

**Varshini Kasireddy**
- Part of Wells Fargo Software Engineering Virtual Experience Program

## 📄 License

This project was created as part of the Forage Wells Fargo virtual experience program.

---

*Designed a relational data model and ERD for a financial portfolio management platform as part of the Wells Fargo Software Engineering Virtual Experience Program.*