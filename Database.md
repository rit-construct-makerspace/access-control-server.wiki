The database layer of this application is assumed as a PostgreSQL server. For the purposes of local development, an image for a compatible PostgreSQL Docker container is provided at the root of the project. 

# Schema

The database schema contains 15 tables in addition to 2 additional tables for use in [knex migrations](#migrations). The schema is as follows

* AccessChecks
    * id: int, not null, **Primary Key**
    * userID: int, not null
    * equipmentID: int, not null
    * readyDate: date
    * approved: bool
* Announcements
    * id: int, not null, **Primary Key**
    * title: varchar, not null
    * description: varchar
    * postDate: date
    * expDate: date
* AuditLogs
    * id: int, not null, **Primary Key**
    * message: text
    * dateTime: zoned timestamp
* DataPoints
    * id: int, not null, **Primary Key**
    * label: text
    * value: int
* Equipment
    * id: int, not null, **Primary Key**
    * name: varchar
    * addedAt: zoned timestamp
    * inUse: boolean
    * roomID: int
    * archived: boolean
    * imageUrl: text
    * sopUrl: text
* EquipmentSessions
    * id: int, not null, **Primary Key**
    * start: zoned timestamp
    * userID: int
    * sessionLength: int
    * readerSlug: text
    * equipmentID: int
* Holds
    * id: int, not null, **Primary Key**
    * creatorID: int
    * removerID: int
    * userID: int
    * description: text
    * createDate: zoned timestamp
    * removeDate: zoned timestamp
* InventoryItem
    * id: int, not null, **Primary Key**
    * image: text
    * name: text
    * unit: text
    * pluralUnit: text
    * count: int
    * pricePerUnit: real
    * threshold: int
    * archived: boolean
* InventoryItemLabel
    * id: int, not null, **Primary Key**
    * item: int
    * label: int
* Label
    * id: int, not null, **Primary Key**
    * label: text
    * archived: boolean
* ModuleSubmissions
    * id: int, not null, **Primary Key**
    * moduleID: int
    * makerID: int
    * submissionDate: zoned timestamp
    * passed: boolean
    * expirationDate: zoned timestamp
    * summary: json
* ModulesForEquipment
    * id: int, not null, **Primary Key**
    * equipmentID: int
    * moduleID: int
* OpenHours
    * id: int, not null, **Primary Key**
    * type: text, not null
    * dayOfTheWeek: int, not null
    * time: time, not null
    * zoneID: int
* Readers
    * id: int, not null,**Primary Key**
    * machineID: int
    * machineType: text
    * name: text
    * zone: text
    * temp: float
    * state: text
    * currentUID: text
    * recentSessionLength: int
    * lastStatusReason: text
    * scheduledStatusFreq: int
    * lastStatusTime: zoned timestamp
    * helpRequested: bool
* ReservationEvents
    * id: int, not null, **Primary Key**
    * eventType: text
    * reservationID: int
    * userID: int
    * dateTime: zoned timestamp
    * payload: varchar
* Reservations
    * id: int, not null, **Primary Key**
    * makerID: int
    * createDate: zoned timestamp
    * startTime: unzoned time
    * endTime: unzoned time
    * equipmentID: int
    * status: text
    * lastUpdated: zoned timestamp
    * archived: boolean
* RoomSwipes
    * id: int, not null, **Primary Key**
    * dateTime: zoned timestamp
    * roomID: int
    * userID: int
* Rooms
    * id: int, not null, **Primary Key**
    * name: varchar
    * archived: boolean
    * zoneID: int
* TrainingModule
    * id: int, not null, **Primary Key**
    * name: varchar
    * quiz: json
    * archived: boolean
    * reservationPrompt: json
* Users
    * id: int, not null, **Primary Key**
    * firstName: varchar
    * lastName: varchar
    * email: text
    * isStudent: boolean
    * privilege: text
    * registrationDate: date
    * expectedGraduation: text
    * college: text
    * universityID: varchar
    * setupComplete: boolean
    * ritUsername: varchar
    * pronouns: varchar
    * archived: boolean
    * balance: real
    * cardTagID: text
* Zones
    * id: int, not null, **Primary Key**
    * name: text

* __knex_migrations__
* __knex_migrations_lock__



# Database Handling

The Database Handler layer is done with [Knex.js](https://knexjs.org/). This package is responsible for migrations and querying. The Knex initialization and migration sources are located in [server/src/db](https://github.com/rit-construct-makerspace/makerspace/tree/master/server/src/db). 

Object models for each data table are located at [server/src/models](https://github.com/rit-construct-makerspace/makerspace/tree/master/server/src/models). These models contain TypeScript compatible translations for each column in the corresponding tables.

The repositories for each table are located at [server/src/repositories](https://github.com/rit-construct-makerspace/makerspace/tree/master/server/src/repositories). Each repository contains CRUD operations for the data in the corresponding table. Take note that some CRUD operations are intentionally missing for data integrity and security.

Resolvers are located at [server/src/resolvers](https://github.com/rit-construct-makerspace/makerspace/tree/master/server/src/resolvers). Resolvers have been made for certain tables that are often queried in the front-end. These Resolvers are a feature of GraphQL. For more information on this feature, see [GraphQL's documentation on Resolvers](https://www.apollographql.com/docs/apollo-server/data/resolvers/).



## Migrations

The Knex package allows for simple and quick data migrations. This is particularly useful for local testing. A few commands of particular use are listed below:

### Migrate the schema to the defined database
```
npm run knex:migrate:latest
```

### Revert a migration
```
npm run knex:migrate:rollback
```

### Push test data to database
> The working directory must be server/src/db for this command to work.
```
knex seed:run --specific=seed_test_data.ts --knexfile knexFile.ts
```

# Querying

## Schemas

## Repsoitories

## Resolvers


