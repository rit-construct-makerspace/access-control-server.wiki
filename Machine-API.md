The intent of the Makerspace application is to restrict access to machinery by requiring users to tap their ID cards on attached card readers that will use the Makerspace application to determine authorization. For this purpose, the application contains a REST API for the card readers to communicate with. 

Certain REST endpoints involve checking an API Key. The required key is set in the server's environment variables. See [Environment Variables > API_KEY](https://github.com/rit-construct-makerspace/makerspace/wiki/Environment-Variables#api_key). The card readers will store this same key and send it for comparison during certain mutative API calls.

# API Endpoints

## Welcome
### `PUT /api/welcome`
Users are required to "check-in" to a zone before using any equipment in that zone.
This endpoint:
* Ensures the provided user exists in the `Users` table
* Adds an entry to the `RoomSwipes` table to confirm check-in.

### Request
JSON body:
```json
{
    "Type": "Welcome",
    "Zone": "4,7,8", //The room IDs included in the zone. User will be signed into each of these.
    "ID": "anid",
    "Key": "super_secret"
}
```

## Authorization


## Status


## Help


## Message


## Check


## State
