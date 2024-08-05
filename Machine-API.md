The intent of the Makerspace application is to restrict access to machinery by requiring users to tap their ID cards on attached card readers that will use the Makerspace application to determine authorization. For this purpose, the application contains a REST API for the card readers to communicate with. 

# Key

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
    "Zone": "4,7,8",
    "ID": "an_id",
    "Key": "super_secret"
}
```
`Zone`: The room IDs of the zone a user is signing into.

`ID`: The University ID (or encrypted card tag) of the scanned ID card

### Response
* HTTP 403 on key mismatch
* HTTP 406 if user is not in system
* HTTP 202 if user is in system

## Authorization
### `GET /api/auth`
Users must complete all trainings listed for an equipment and have a staff0given access check to be able to activate a machine.

This endpoint:
* Ensures a user exists in the system
* Ensures an equipment exists in the system
* Ensures a user has done a welcome check-in to the zone (if needed)
* Ensures a user has completed all trainings needed for the equipment
* Ensures a user has an approved access check for the equipment

### Request
Header params:
```
https://app.address/api/auth?id=an_id&needswelcome=1&zone=7,6,5&type=6
```
`id`: The University ID (or encrypted card tag) of the scanned ID card

`needswelcome`: if `1`, the check will fail if the user has not checked into a noted zone

`zone`: the room ids (comma-separated) of the zone the machine belongs to. This will be considered if `needswelcome` = `1`.

`type`: the equipment ID

### Response
* HTTP 400 if missing parameters
* HTTP 406 if user or equipment is not in system
* HTTP 401 if 
  * user requires welcome check-in but has not done so
  * user has not completed all trainings associated with equipment
  * user is missing an approved Access Check
* HTTP 202 if all criteria is met (or user is staff)

and

JSON body:
```json
{
      "Type": "Authorization",
      "Machine": 6,
      "UID": "an_id",
      "Allowed": 1
}
```
`Machine`: the equipment ID of the machine

`UID`: The University ID (or card tag) of the scanned ID card

`Allowed`: 1 if all criteria met, 0 otherwise

## Status


## Help


## Message


## Check


## State
