# CIS5004 WRIT1 -- Task 4 (MongoDB)

## Overview

This project implements **Task 4** of CIS5004 WRIT1.\
It converts the PRAC1 relational schema into a **MongoDB database**
(`ESsolutionsDB`) with 3 collections: - `colonists` -- colonist data
(dependents embedded).\
- `ejets` -- jet details.\
- `trips` -- trip records referencing jets and passengers.

## How to Run

### Option 1 -- Docker

``` bash
docker compose up -d
mongoimport --db ESsolutionsDB --collection colonists --file seed/colonists.json --jsonArray
mongoimport --db ESsolutionsDB --collection ejets --file seed/ejets.json --jsonArray
mongoimport --db ESsolutionsDB --collection trips --file seed/trips.json --jsonArray
```

Access Mongo Express at: <http://localhost:8081>

### Option 2 -- Atlas

Import the seed JSON files into a free [MongoDB
Atlas](https://www.mongodb.com/atlas) cluster using `mongoimport` or
MongoDB Compass.

## Features Demonstrated

-   **CRUD operations** -- insert, update, delete examples.\
-   **Aggregations** -- `$lookup` joins + `$group` counts.\
-   **Indexes & validation** -- unique IDs + JSON Schema validator.\
-   **Transaction demo** -- booking update across collections.

## Deliverables

-   `/seed` -- JSON data + seed script.\
-   `appendix_queries.txt` -- all queries used.\
-   `/screenshots` -- outputs (proof of functionality).\
-   `docker-compose.yml` -- quick setup.

