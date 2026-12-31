# Designing & Populating an ESG Relational Schema in Lakebase Postgres

*Curated by [Tajamul Khan](https://github.com/tajamulkhann) (`@TajamulCodes`)*

### Scenario
Before building AI agents or RAG pipelines, set up a clean normalized SQL database in Lakebase Postgres to track:
1. Enterprise companies
2. Carbon emissions (Scope 1, 2, 3)
3. Energy consumption logs
4. Sustainability summaries

### 1. Create Schema & Tables
```sql
CREATE SCHEMA IF NOT EXISTS ESG;

CREATE TABLE ESG.Companies (
    CompanyID   INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    CompanyName VARCHAR(100) NOT NULL,
    Industry    VARCHAR(50)  NOT NULL,
    Country     CHAR(2)      NOT NULL,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE ESG.EmissionRecords (
    RecordID      INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    CompanyID     INT NOT NULL REFERENCES ESG.Companies(CompanyID),
    EmissionDate  DATE NOT NULL,
    Scope         SMALLINT NOT NULL,
    CO2_Emissions DECIMAL(10,2) NOT NULL,
    Source        VARCHAR(50)
);

CREATE TABLE ESG.EnergyConsumption (
    EnergyID    INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    CompanyID   INT NOT NULL REFERENCES ESG.Companies(CompanyID),
    EnergyType  VARCHAR(50) NOT NULL,
    Consumption DECIMAL(12,2) NOT NULL,
    Unit        VARCHAR(10) NOT NULL,
    RecordedAt  TIMESTAMP NOT NULL
);

CREATE TABLE ESG.SustainabilityReports (
    ReportID      INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    CompanyID     INT NOT NULL REFERENCES ESG.Companies(CompanyID),
    ReportText    TEXT,
    GeneratedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2. Insert Sample Records
```sql
INSERT INTO ESG.Companies (CompanyName, Industry, Country) VALUES
('GreenSteel Ltd',       'Manufacturing',  'IN'),
('EcoLogistics Pvt Ltd', 'Transportation', 'IN'),
('SolarGrid Energy',     'Energy',         'US'),
('UrbanRetail Corp',     'Retail',         'UK');

INSERT INTO ESG.EmissionRecords (CompanyID, EmissionDate, Scope, CO2_Emissions, Source) VALUES
(1, '2025-01-15', 1, 1200.50, 'Furnace Combustion'),
(1, '2025-01-20', 2,  800.75, 'Electricity Usage'),
(2, '2025-01-10', 1,  450.25, 'Fleet Fuel'),
(2, '2025-01-12', 3,  300.40, 'Third-party Transport'),
(3, '2025-01-05', 2,  150.10, 'Grid Electricity'),
(3, '2025-01-18', 3,   90.00, 'Supply Chain'),
(4, '2025-01-08', 2,  600.60, 'Store Electricity'),
(4, '2025-01-22', 3,  250.30, 'Logistics');

INSERT INTO ESG.EnergyConsumption (CompanyID, EnergyType, Consumption, Unit, RecordedAt) VALUES
(1, 'Coal',        5000.00, 'kWh',    '2025-01-15 08:00:00'),
(1, 'Electricity', 3200.50, 'kWh',    '2025-01-20 09:00:00'),
(2, 'Diesel',      1200.75, 'liters', '2025-01-10 07:30:00'),
(2, 'Petrol',       800.20, 'liters', '2025-01-12 08:15:00'),
(3, 'Solar',       7000.00, 'kWh',    '2025-01-05 10:00:00'),
(3, 'Grid',        1500.00, 'kWh',    '2025-01-18 11:00:00'),
(4, 'Electricity', 2500.00, 'kWh',    '2025-01-08 09:30:00'),
(4, 'Gas',          900.00, 'kWh',    '2025-01-22 10:45:00');

INSERT INTO ESG.SustainabilityReports (CompanyID, ReportText) VALUES
(1, 'GreenSteel reduced Scope 1 emissions through furnace optimization.'),
(2, 'EcoLogistics is transitioning to electric fleets to reduce emissions.'),
(3, 'SolarGrid is expanding renewable energy capacity.'),
(4, 'UrbanRetail is optimizing supply chain sustainability.');
```
