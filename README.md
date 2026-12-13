# Renewable Energy Management System
**Concept Name:** Integrated Solar-Hybrid System

## Members and Roles
| Member | Role |
| :--- | :--- |
| Hafsa Ahmed | Introduction & DDL/DML |
| Joudi Alshamali | ER Diagram & Schema Design |
| Shahad Abdelgadir | Queries & Results |

## 1. Introduction
An Integrated Solar-Hybrid System is an energy management system that combines solar energy generation with energy storage and other electricity sources to provide a reliable and efficient energy supply. It monitors and manages energy production, storage, distribution, and consumption across multiple applications while tracking environmental conditions and equipment maintenance to improve efficiency, reduce operational costs, and support sustainable energy management.

### Assumptions
* **Multi-Purpose Installations:** A single solar site can support multiple end-uses (e.g., building load, EV charging, water pumping/irrigation, and battery storage).
* **Environmental & Output Tracking:** Energy generation depends on recorded environmental factors (solar irradiance/sunlight hours, panel temperature, and weather conditions).
* **Energy Distribution & Storage:** The system tracks how much energy is produced, how much is stored in batteries, and how much is consumed by each specific end-use or exported to the grid.
* **Maintenance & Status:** Each solar array, inverter, and storage unit has an operational status and maintenance schedule.

## 2. Entity-Relationship Diagram (ERD)
![Entity-Relationship Diagram](erd-diagram.png)

## 3. Data Definition Language (DDL)
```sql
CREATE TABLE SolarSite (
    Site_ID SERIAL PRIMARY KEY,
    Site_Name VARCHAR(100) NOT NULL,
    Location VARCHAR(150) NOT NULL,
    Installation_Date DATE DEFAULT CURRENT_DATE
);

CREATE TABLE SolarArray (
    Array_ID SERIAL PRIMARY KEY,
    Site_ID INT REFERENCES SolarSite(Site_ID),
    Capacity_kW DECIMAL(10, 2) NOT NULL,
    Status VARCHAR(30) DEFAULT 'Active',
    Installation_Date DATE DEFAULT CURRENT_DATE
);

CREATE TABLE Inverter (
    Inverter_ID SERIAL PRIMARY KEY,
    Site_ID INT REFERENCES SolarSite(Site_ID),
    Capacity_kW DECIMAL(10, 2) NOT NULL,
    Status VARCHAR(30) DEFAULT 'Active',
    Installation_Date DATE DEFAULT CURRENT_DATE
);

CREATE TABLE Battery (
    Battery_ID SERIAL PRIMARY KEY,
    Site_ID INT REFERENCES SolarSite(Site_ID),
    Capacity_kWh DECIMAL(10, 2) NOT NULL,
    Current_Charge_kWh DECIMAL(10, 2) DEFAULT 0,
    Status VARCHAR(30) DEFAULT 'Active',
    Installation_Date DATE DEFAULT CURRENT_DATE
);

CREATE TABLE EnvironmentalData (
    Environment_ID SERIAL PRIMARY KEY,
    Site_ID INT REFERENCES SolarSite(Site_ID),
    Recorded_At TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    Solar_Irradiance DECIMAL(10, 2),
    Panel_Temperature DECIMAL(5, 2),
    Weather_Condition VARCHAR(50),
    Sunlight_Hours DECIMAL(5, 2)
);

CREATE TABLE EnergyProduction (
    Production_ID SERIAL PRIMARY KEY,
    Array_ID INT REFERENCES SolarArray(Array_ID),
    Production_Date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    Energy_Produced_kWh DECIMAL(10, 2) NOT NULL
);

CREATE TABLE EnergyConsumption (
    Consumption_ID SERIAL PRIMARY KEY,
    Site_ID INT REFERENCES SolarSite(Site_ID),
    End_Use_Type VARCHAR(50) NOT NULL,
    Consumption_Date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    Energy_Consumed_kWh DECIMAL(10, 2) NOT NULL
);

CREATE TABLE EnergyStorageRecord (
    Storage_Record_ID SERIAL PRIMARY KEY,
    Battery_ID INT REFERENCES Battery(Battery_ID),
    Recorded_At TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    Energy_Charged_kWh DECIMAL(10, 2) DEFAULT 0,
    Energy_Discharged_kWh DECIMAL(10, 2) DEFAULT 0
);

CREATE TABLE GridTransaction (
    Transaction_ID SERIAL PRIMARY KEY,
    Site_ID INT REFERENCES SolarSite(Site_ID),
    Transaction_Type VARCHAR(20) NOT NULL,
    Transaction_Date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    Energy_kWh DECIMAL(10, 2) NOT NULL
);

CREATE TABLE Maintenance (
    Maintenance_ID SERIAL PRIMARY KEY,
    Array_ID INT REFERENCES SolarArray(Array_ID),
    Inverter_ID INT REFERENCES Inverter(Inverter_ID),
    Battery_ID INT REFERENCES Battery(Battery_ID),
    Maintenance_Date DATE DEFAULT CURRENT_DATE,
    Description TEXT,
    Status VARCHAR(30) DEFAULT 'Scheduled'
);

#DML
INSERT INTO SolarSite (Site_Name, Location, Installation_Date) VALUES
('Nicosia North Hub', 'Nicosia', '2024-03-15'),
('Limassol Coastal Site', 'Limassol', '2024-07-10'),
('Larnaca Solar Station', 'Larnaca', '2025-01-20');

INSERT INTO SolarArray (Site_ID, Capacity_kW, Status, Installation_Date) VALUES
(1, 150.00, 'Active', '2024-03-15'),
(1, 120.00, 'Active', '2024-05-01'),
(2, 200.00, 'Active', '2024-07-10'),
(2, 180.00, 'Maintenance', '2024-07-12'),
(3, 250.00, 'Active', '2025-01-20');

INSERT INTO Inverter (Site_ID, Capacity_kW, Status, Installation_Date) VALUES
(1, 140.00, 'Active', '2024-03-15'),
(2, 190.00, 'Active', '2024-07-10'),
(3, 240.00, 'Active', '2025-01-20');

INSERT INTO Battery (Site_ID, Capacity_kWh, Current_Charge_kWh, Status, Installation_Date) VALUES
(1, 300.00, 240.00, 'Active', '2024-03-15'),
(2, 400.00, 310.00, 'Active', '2024-07-10'),
(3, 500.00, 150.00, 'Maintenance', '2025-01-20');

INSERT INTO EnvironmentalData (Site_ID, Solar_Irradiance, Panel_Temperature, Weather_Condition, Sunlight_Hours) VALUES
(1, 890.50, 34.20, 'Sunny', 9.5),
(2, 620.00, 28.50, 'Cloudy', 7.0),
(3, 915.00, 35.40, 'Sunny', 9.8);

INSERT INTO EnergyProduction (Array_ID, Energy_Produced_kWh) VALUES
(1, 780.00),
(2, 610.00),
(3, 1050.00),
(4, 420.00),
(5, 1320.00);

INSERT INTO EnergyConsumption (Site_ID, End_Use_Type, Energy_Consumed_kWh) VALUES
(1, 'Building Load', 650.00),
(1, 'EV Charging', 320.00),
(2, 'Building Load', 890.00),
(3, 'Water Pumping', 580.00);

INSERT INTO EnergyStorageRecord (Battery_ID, Energy_Charged_kWh, Energy_Discharged_kWh) VALUES
(1, 180.00, 95.00),
(2, 250.00, 140.00),
(3, 90.00, 45.00);

INSERT INTO GridTransaction (Site_ID, Transaction_Type, Energy_kWh) VALUES
(1, 'Export', 240.00),
(1, 'Import', 115.00),
(2, 'Export', 310.00),
(3, 'Import', 85.00);

INSERT INTO Maintenance (Array_ID, Inverter_ID, Battery_ID, Maintenance_Date, Description, Status) VALUES
(4, NULL, NULL, '2026-12-05', 'Panel cleaning', 'In Progress'),
(NULL, 2, NULL, '2026-12-06', 'Firmware update', 'Scheduled'),
(NULL, NULL, 3, '2026-12-04', 'Battery checkup', 'Completed');

UPDATE SolarArray SET Status = 'Active' WHERE Array_ID = 4;
UPDATE Battery SET Current_Charge_kWh = 200.00 WHERE Battery_ID = 1;
DELETE FROM GridTransaction WHERE Energy_kWh = 85.00;


#15 SQL Queries
-- Shows all solar sites ordered by installation date
SELECT * FROM SolarSite ORDER BY Installation_Date;

-- Counted how many solar arrays each site has
SELECT Site_ID, COUNT(*) AS Total_Arrays FROM SolarArray GROUP BY Site_ID;

-- The Total and average energy produced across all arrays
SELECT SUM(Energy_Produced_kWh) AS Total_Energy, ROUND(AVG(Energy_Produced_kWh), 2) AS Avg_Energy FROM EnergyProduction;

-- Find the highest and lowest battery capacities
SELECT MAX(Capacity_kWh) AS Max_Battery, MIN(Capacity_kWh) AS Min_Battery FROM Battery;

-- The Total energy consumed per end-use type (Building, EV, Water Pumping)
SELECT End_Use_Type, SUM(Energy_Consumed_kWh) AS Total_Consumed FROM EnergyConsumption GROUP BY End_Use_Type;

-- Shows site names in uppercase and extract the year installed (String & Date functions)
SELECT UPPER(Site_Name) AS Site, EXTRACT(YEAR FROM Installation_Date) AS Year_Installed FROM SolarSite;

-- Join SolarSite and SolarArray to see which arrays belong to which site
SELECT s.Site_Name, a.Array_ID, a.Capacity_kW, a.Status
FROM SolarSite s
JOIN SolarArray a ON s.Site_ID = a.Site_ID;

-- Join SolarSite and Battery to calculate remaining battery space
SELECT s.Site_Name, b.Capacity_kWh, b.Current_Charge_kWh, (b.Capacity_kWh - b.Current_Charge_kWh) AS Free_Space_kWh
FROM SolarSite s
JOIN Battery b ON s.Site_ID = b.Site_ID;

-- Total grid energy by transaction type (Import vs Export)
SELECT Transaction_Type, SUM(Energy_kWh) AS Total_kWh FROM GridTransaction GROUP BY Transaction_Type;

-- Shows weather conditions where solar irradiance was above 700
SELECT Site_ID, Weather_Condition, Solar_Irradiance, Sunlight_Hours FROM EnvironmentalData WHERE Solar_Irradiance > 700;

-- Listed all maintenance records ordered by date
SELECT Maintenance_ID, Maintenance_Date, Description, Status FROM Maintenance ORDER BY Maintenance_Date;

-- The Total energy charged vs discharged per battery
SELECT Battery_ID, SUM(Energy_Charged_kWh) AS Total_Charged, SUM(Energy_Discharged_kWh) AS Total_Discharged
FROM EnergyStorageRecord GROUP BY Battery_ID;


--  The Total energy produced by each site name
SELECT s.Site_Name, SUM(p.Energy_Produced_kWh) AS Site_Total_Production
FROM SolarSite s
JOIN SolarArray a ON s.Site_ID = a.Site_ID
JOIN EnergyProduction p ON a.Array_ID = p.Array_ID
GROUP BY s.Site_Name
ORDER BY Site_Total_Production DESC;

-- (Subquery) Find arrays that produced more energy than the overall average
SELECT Array_ID, Energy_Produced_kWh
FROM EnergyProduction
WHERE Energy_Produced_kWh > (SELECT AVG(Energy_Produced_kWh) FROM EnergyProduction);

-- The Sites whose total solar array capacity is greater than 250 kW
SELECT s.Site_Name, SUM(a.Capacity_kW) AS Total_Capacity_kW
FROM SolarSite s
JOIN SolarArray a ON s.Site_ID = a.Site_ID
GROUP BY s.Site_Name
HAVING SUM(a.Capacity_kW) > 250;
