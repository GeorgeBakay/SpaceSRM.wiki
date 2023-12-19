![БД Архітектура](https://github.com/GeorgeBakay/SpaceSRM/assets/109876621/2cd2594f-a7a4-4966-915e-fa7e2f754c75)
# Employer Data Type

The `Employer` data type is defined in the `SpaceSRM.Models` namespace. It represents an entity for storing information about employers. This data type is intended for use in a database context.

## Properties

- **Id:** An integer property serving as a unique identifier for the employer.
- **Name:** A string property representing the first name of the employer.
- **SurName:** A string property holding the last name of the employer.
- **Phone:** A string property containing the phone number of the employer.
- **Works:** An `ICollection` of `Work` objects, indicating the works associated with the employer.
- **Salaries:** An `ICollection` of `Salary` objects, representing the salaries associated with the employer.

## Enums

- **TypeOfSalary:** An enumeration indicating the type of salary, with options: `Regular`, `Procent`, and `Mix`.

# Work Class

## Description

The Work class represents a unit of work in the SpaceSRM system. It is annotated with the [Serializable] attribute, indicating its serializable nature. This class is designed to store information related to a specific task or job, including details about the associated employees, the type of service, record information, pricing, and additional cost details.

## Properties

- Id: An integer property representing the unique identifier for the work.
  
- Employers: A collection of Employer objects, representing the employees involved in the work. It is initialized as an empty list.

- ServiceId: An integer property representing the identifier of the type of service associated with the work.

- Service: A reference to the Service object representing the type of service associated with the work.

- RecordId: An integer property representing the identifier of the record associated with the work.

- Record: A reference to the Record object representing the record associated with the work. It is initialized as a new Record object.

- Price: An integer property representing the price associated with the work.

- TruePrice: An integer property representing the true price associated with the work.

- DescriptionCost: A string property representing the description of additional costs associated with the work. It is initialized with an empty string.

- PriceCost: An integer property representing the cost associated with the work. It is initialized with a default value of 0.

## Additional Fields

The class provides space for additional fields marked as "нові поля" (new fields), allowing for future extensions or modifications.

# User Class

## Description

The User class represents a user in the SpaceSRM system. This class is annotated with the [Serializable] attribute, indicating its serializable nature. It contains properties to store the user's username and password.

## Properties

- userName: A string property representing the username of the user. It is initialized with an empty string.

- password: A string property representing the password of the user. It is initialized with an empty string.
- **RegularPeriod:** Another enumeration representing the regular period for salary calculation, with options: `Hour`, `Day`, and `Month`.

## Methods

- **Equals:** Overrides the `Equals` method for custom equality comparison based on the `Id` property.
- **GetHashCode:** Overrides the `GetHashCode` method to generate a hash code based on the `Id` property.

## Serialization Attribute

The `[Serializable]` attribute is applied to indicate that instances of this class can be serialized.

## Usage

This data type is designed to be utilized as a model for storing employer information in a database. The `Id` property serves as the primary key, ensuring uniqueness. The `Works` and `Salaries` collections suggest relationships with other entities, possibly representing work history and salary details associated with an employer.

To integrate this data type with a database, consider using an Object-Relational Mapping (ORM) framework, such as Entity Framework, for mapping these entities to database tables.

# Client Data Type

The `Client` data type is defined in the `SpaceSRM.Models` namespace. It represents an entity for storing information about clients. This data type is designed for use in a database context.

## Properties

- **Id:** An integer property serving as a unique identifier for the client.
- **Name:** A string property representing the first name of the client.
- **SurName:** A string property holding the last name of the client.
- **Phone:** A string property containing the phone number of the client.
- **Records:** An `ICollection` of `Record` objects, indicating the records associated with the client.

## Serialization Attribute

The `[Serializable]` attribute is applied to indicate that instances of this class can be serialized.

## Usage

This data type is intended to be used as a model for storing client information in a database. The `Id` property acts as the primary key, ensuring each client has a unique identifier. The `Records` collection suggests a relationship with another entity, possibly representing records associated with the client.

To integrate this data type with a database, you may consider using an Object-Relational Mapping (ORM) framework, such as Entity Framework, to map these entities to database tables.

# Cost Data Type

The `Cost` data type is defined in the `SpaceSRM.Models` namespace. It represents an entity for storing information about costs. This data type is intended for use in a database context.

## Properties

- **Id:** An integer property serving as a unique identifier for the cost. It is initialized to -1.
- **Name:** A string property representing the name associated with the cost.
- **Description:** A string property providing a description of the cost.
- **Date:** A `DateTime` property representing the date associated with the cost. It is initialized to the current date and time.
- **Price:** An integer property indicating the price or amount associated with the cost. It is initialized to 0.

## Serialization Attribute

The `[Serializable]` attribute is applied to indicate that instances of this class can be serialized.

## Usage

This data type is designed to be used as a model for storing cost-related information in a database. The `Id` property serves as the primary key, ensuring each cost has a unique identifier. The `Date` property captures the date of the cost entry, and the `Price` property represents the associated monetary value.

To integrate this data type with a database, consider using an Object-Relational Mapping (ORM) framework, such as Entity Framework, to map these entities to database tables.

# Photo Data Type

The `Photo` data type is defined in the `SpaceSRM.Models` namespace. It represents an entity for storing information about photos, particularly associated with records. This data type is intended for use in a database context.

## Properties

- **Id:** An integer property serving as a unique identifier for the photo. It is marked with the `[Key]` attribute.
- **FileExtension:** A string property representing the file extension of the photo.
- **Bytes:** A byte array property containing the actual binary data of the photo.
- **Size:** A long integer property indicating the size of the photo in bytes. It is initialized to 0.
- **RecordId:** An integer property linking the photo to a specific record by its identifier.
- **Record:** A navigation property representing the associated `Record` object.
- **Type:** An enumeration property `PhotoType` indicating whether the photo is categorized as "Before" or "After."

## Serialization Attributes

- The `[Serializable]` attribute is applied to indicate that instances of this class can be serialized.
- The `[JsonConverter(typeof(JsonStringEnumConverter))]` attribute is applied to the `PhotoType` enum, ensuring proper JSON serialization for the enum values.

## Usage

This data type is designed to be used as a model for storing photo-related information in a database. The `Id` property serves as the primary key, ensuring each photo has a unique identifier. The `RecordId` property establishes a relationship with a specific record. The `Type` property categorizes the photo as either "Before" or "After."

To integrate this data type with a database, consider using an Object-Relational Mapping (ORM) framework, such as Entity Framework, to map these entities to database tables.

# Record Data Type

The `Record` data type is defined in the `SpaceSRM.Models` namespace. It represents an entity for storing information about service records. This data type is intended for use in a database context.

## Properties

- **Id:** An integer property serving as a unique identifier for the record.
- **ClientId:** An integer property representing the identifier of the associated client.
- **Client:** A navigation property representing the associated `Client` object.
- **Brand:** A string property representing the brand of the vehicle.
- **NumberOfCar:** A string property indicating the vehicle's registration number.
- **GasCount:** A string property specifying the gas count related to the vehicle.
- **Works:** An `ICollection` of `Work` objects, indicating the works associated with the record.
- **Photos:** An `ICollection` of `Photo` objects, representing photos related to the record.
- **DateStart:** A `DateTime` property indicating the start date of the record.
- **DateEnd:** A `DateTime` property indicating the end date of the record.
- **ColorOfStatus:** A `Color` property representing the color associated with the status.
- **StatusString:** A string property indicating the status of the record.
- **Status:** An enumeration property `Status` indicating the current status of the record (`Wait`, `Work`, `End`, `Abolition`).
- **BodyType:** A string property indicating the body type of the vehicle.
- **BodySize:** A string property indicating the body size of the vehicle.
- **SendMessage:** A boolean property indicating whether a message needs to be sent.
- **Discount:** An integer property representing the discount applied to the record.
- **Sum:** A float property indicating the total sum associated with the record.

## Enums

### Status

- The `Status` enum is marked with the `[JsonConverter(typeof(JsonStringEnumConverter))]` attribute for proper JSON serialization.
- It includes the following values: `Wait`, `Work`, `End`, and `Abolition`.

## Usage

This data type is designed to be used as a model for storing service record information in a database. The `Id` property serves as the primary key, ensuring each record has a unique identifier. Relationships are established with the associated client, works, and photos. The `Status` property reflects the current status of the record.

To integrate this data type with a database, consider using an Object-Relational Mapping (ORM) framework, such as Entity Framework, to map these entities to database tables.

# SetService Class

## Description

The SetService class represents a set of services in the SpaceSRM system. It is annotated with the [Serializable] attribute, indicating its serializable nature. This class encompasses properties related to a set of services, including an identifier, a name, collections of associated services and records, and a discount value.

## Properties

- Id: An integer property representing the unique identifier for the set of services.

- Name: A string property representing the name of the set of services.

- Services: A virtual collection of Service objects, representing the individual services included in the set. It is initialized as an empty list.

- Records: A virtual collection of Record objects, representing the records associated with the set of services. It is initialized as an empty list.

- Discount: An integer property representing the discount value applicable to the set of services.

# Service Class

## Description

The Service class represents a specific service in the SpaceSRM system. It is annotated with the [Serializable] attribute, indicating its serializable nature. This class contains properties related to a service, such as an identifier, name, type, percentage for employees, price, and a collection of associated works.

## Properties

- Id: An integer property representing the unique identifier for the service.

- Name: A string property representing the name of the service.

- Type: A string property representing the type of service.

- Procent: A floating-point property representing the percentage assigned to employees for this service.

- Price: A floating-point property representing the price of the service.

- Works: A virtual collection of Work objects, representing the works associated with this service. It is initialized as an empty list.

## Methods

- Equals(object obj): Overrides the Equals method to compare two Service objects based on their unique identifier (`Id`).

- GetHashCode(): Overrides the GetHashCode method to provide a hash code based on the unique identifier (`Id`).

# Salary Class

## Description

The Salary class represents salary information in the SpaceSRM system. It is annotated with the [Serializable] attribute, indicating its serializable nature. This class contains properties related to salary, such as an identifier, date, description, value, and a reference to the associated employer.

## Properties

- Id: An integer property representing the unique identifier for the salary. It is initialized with a default value of -1.

- Date: A DateTime property representing the date associated with the salary.

- Description: A string property providing additional information or description about the salary.

- Value: An integer property representing the value or amount of the salary.

- EmployerId: An integer property representing the identifier of the employer associated with the salary.

- Employer: A reference to the Employer object representing the employer associated with the salary.