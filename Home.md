# Service Resource Management (SRM) System

## Overview

The Service Resource Management (SRM) System is a software solution designed to efficiently control and measure costs and profits in a service-oriented context. It encompasses various models to manage employers, clients, records, works, salaries, photos, and costs, providing a comprehensive framework for overseeing service-related operations.

## Models

### 1. Employer
The `Employer` model represents individuals associated with the service operations. It includes properties such as `Id`, `Name`, `SurName`, `Phone`, and collections for `Works` and `Salaries`.

### 2. Client
The `Client` model represents clients engaging with the service. It includes properties like `Id`, `Name`, `SurName`, `Phone`, and a collection of `Records`.

### 3. Record
The `Record` model captures details of service records. It includes properties like `Id`, `ClientId`, `Client`, `Brand`, `NumberOfCar`, `GasCount`, `Works`, `Photos`, `DateStart`, `DateEnd`, `ColorOfStatus`, `StatusString`, `Status`, `BodyType`, `BodySize`, `SendMessage`, `Discount`, and `Sum`.

### 4. Work
The `Work` model represents types of work associated with service records.

### 5. Salary
The `Salary` model records information about salaries, including properties such as `Id`, `Date`, `Description`, `Value`, `EmployerId`, and `Employer`.

### 6. Photo
The `Photo` model stores information about photos related to service records. It includes properties like `Id`, `FileExtension`, `Bytes`, `Size`, `RecordId`, `Record`, and `Type`.

### 7. Cost
The `Cost` model represents costs associated with the service. It includes properties such as `Id`, `Name`, `Description`, `Date`, and `Price`.

### 8. Status Enum
The `Status` enumeration provides values representing different states of service records, including `Wait`, `Work`, `End`, and `Abolition`.

## Usage

The SRM System facilitates the management of service-related information, allowing users to efficiently track and control costs and profits. It supports functionalities such as recording service details, managing clients and employers, calculating salaries, and associating photos and costs with service records.

To integrate this system into a database, consider using an Object-Relational Mapping (ORM) framework, such as Entity Framework, for seamless mapping of the models to database tables.

## Note
This is a high-level overview, and the actual implementation may involve additional features, security considerations, and customization based on specific business requirements.
