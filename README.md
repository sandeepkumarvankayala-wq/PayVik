# PayVik

PayVik is a monorepo containing an Angular 20 frontend and an ASP.NET Core 10 Web API.

## Prerequisites

- Node.js 20.19 or later and npm
- .NET 10 SDK

## Frontend

```powershell
cd Frontend
npm install
npm start
```

The Angular development server is available at `http://localhost:4200`.

## Backend

```powershell
cd Backend
dotnet restore
dotnet run
```

The API includes a sample `WeatherForecast` endpoint. OpenAPI is available in the Development environment.
