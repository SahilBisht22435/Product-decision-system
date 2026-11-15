# SpecDuel – Product Evidence & Decision System (PEDS)

SpecDuel is a product comparison and decision-support web application that helps users choose products based on their budget, preferences, and product specifications.

Users can search for laptops, smartphones, and cars, explore available products, and compare different options to make a better buying decision.

## Features

- **Product Search:** Search products by name, keyword, category, or brand.
- **Budget Filtering:** Find products within a preferred budget.
- **Product Comparison:** Compare product specifications side by side.
- **Decision Scoring:** Evaluate products using specifications, ratings, and value for money.
- **Comparison Results:** View scores and comparison results to understand which product offers a better overall choice.

## Technology Stack

### Frontend
- React.js
- TypeScript
- Vite
- HTML and CSS

### Backend
- Java 21
- Spring Boot
- Spring Data MongoDB
- Maven

### Database
- MongoDB Atlas

## Project Structure

```text
PEDS/
│
├── frontend/                  # React frontend
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
├── src/
│   └── main/
│       ├── java/              # Spring Boot backend
│       └── resources/
│           └── application.properties
│
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

## Requirements

Before running the project, install:

- Java JDK 21
- Node.js (LTS version)
- npm
- Git
- A MongoDB Atlas account

You can use VS Code or any other suitable code editor.

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/SahilBisht22435/Product-decision-system.git
cd Product-decision-system
```

### 2. Configure MongoDB

The backend uses MongoDB Atlas.

Set the following environment variables on your system:

```text
MONGODB_URI=your_mongodb_atlas_connection_string
MONGODB_DATABASE=peds
```

Do not commit your actual MongoDB connection string or database password to GitHub.

### 3. Run the Backend

Open a terminal in the project root directory.

For Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

For macOS/Linux:

```bash
./mvnw spring-boot:run
```

The backend runs at:

```text
http://localhost:8080
```

### 4. Run the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env.local` file inside the `frontend` folder:

```env
VITE_API_BASE_URL=http://localhost:8080/api/products
```

Start the frontend:

```bash
npm run dev
```

Open the local URL shown in the terminal, usually:

```text
http://localhost:5173
```

## Environment Variables

| Variable | Purpose |
|---|---|
| `MONGODB_URI` | MongoDB Atlas connection string |
| `MONGODB_DATABASE` | Database name |
| `VITE_API_BASE_URL` | Backend product API URL |

Keep private credentials in environment variables. Never upload `.env` files containing secrets.

## Team Project

This project was developed collaboratively by a team of four members as part of the MCA academic project.

Each member contributes to different parts of the application, including frontend development, backend development, product data handling, and product comparison functionality.

## Future Scope

- Add more product categories.
- Improve product recommendation and scoring.
- Add more comparison parameters.
- Improve the user experience and decision reports.

---

**SpecDuel – Compare Products. Understand the Differences. Make Better Decisions.**
