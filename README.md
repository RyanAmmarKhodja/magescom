# Magescom

Invoicing and stock management for small Algerian businesses, installed on the company's own machine. The interface is in French.

## Features

- **Invoices:** create them from the client and product lists and download them as PDFs
- **Orders and deliveries:** purchase orders, delivery notes and goods-received notes, with PDFs
- **Stock:** product catalogue, with every stock movement recorded
- **Contacts:** clients and suppliers, with Algerian legal identifiers (RC, AI, NIF, NIS)
- **Users:** admin and employee roles, first-run setup wizard
- **Audit log:** a record of important actions

## Stack

- **Backend:** ASP.NET Core 8, Entity Framework Core, PostgreSQL, QuestPDF, JWT authentication
- **Frontend:** React 19, organised by feature

## Run it

You need the .NET 8 SDK, Node.js and PostgreSQL.

**Backend**

1. Set the database password in `backend/factustock/factustock/appsettings.json`.
2. Set a signing key of at least 32 characters, then start the API. Migrations run on startup.

```bash
cd backend/factustock/factustock
export Jwt__Key="$(openssl rand -hex 32)"
dotnet run --launch-profile http
```

**Frontend**

```bash
cd frontend
npm install
REACT_APP_API_URL=http://localhost:5043/api npm start
```

## Database

The schema is described in the [database documentation](docs/database-documentation.md).

![Database diagram](docs/database-uml.png)

## Status

In development. Payment tracking and reminders for overdue invoices are modelled in the database but not finished.
