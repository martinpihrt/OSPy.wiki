teodoryantcheff: Here are my thoughts about the API. Still a WIP, but the general idea should be clear.


## Intro

OK, so this is the way I see a new web API for OSPy designed. I want it to be a proper, modern web-API built on the CRUD principle using JSON as a container format. In HTML terms that means using the POST/GET/PUT/DELETE methods that mostly resemble Create, Read, Update and Delete. For more - [RFC-2616](HTTP Method definitions http://tools.ietf.org/html/rfc2616.html#section-9). These are the verbs (actions) that can be executed on nouns -- the objects of interest for us. 

### HTTP Method Mapping
|Method|Mapping|
|:--|:--|
GET|Get/List object/s
PUT|Update / modify object/s
POST|Create new object/s 
DELETE|Delete object/s
### Authentication, misc 
Before getting into detailing the meaty part some notes : 
 * Authentication -- I think we should stick to http basic (base64 encoded) over TLS (once known as SSL). Assuming that this is going to be an _API_, used from other software it's easy to add the auth headers always. We can also do cookie auth, though I'm note rally sure of it's usability in our case.
 * Versioning -- It may be an overkill, but it's good design anyway. So API URLs should be in the format :
 
  `http(s)://[ip|name]:[port]/api/v1/...... `
  
This way we keep the API constant and stable for a certain version of the API and clients "speaking" that level should be able to work ok, even after there is a second, third and so on releases of the API. As I said, in this particular case this seems to me a bit of an overkill.
### Objects and collections
We have the following (coarsely defined) "objects" currently :
  * Programs
  * Stations
  * Options
  * Logs
  * System

I've heard people also call these 'collections' in the API world. So the general URL format becomes :

  `http(s)://[ip|name]:[port]/api/v1/[collection]/[object_id]/`

Regarding `object_id`s - we have these even now, though they are more of an implicit type as a result from (I think) array indexing in both OSPy and OS side. They should be explicit.
### Actions 
Since CRUD specifies how one acts *on* objects' definitions we need a way to implement _actions *with*_ these objects. Meaning that stuff like "start this program now", "manual station control" and such, need a way to be cleanly implemented in the API. I propose the `/?do=[action]` notation. See below for more info

## Programs
TBD
### /programs/program_id
### JSON Format
#### GET
#### POST
#### PUT
#### DELETE
#### Actions
### /programs/
#### GET
#### POST
#### PUT
#### DELETE
#### Actions

## Stations
### JSON Format
Single station is represented like : 
```json
{
    "id": integer, Read-Only
    "name": string,
    "ignore_rain": bool,
    "enabled": bool,
    "is_master": bool,
    "state": string, Read-Only
    "reason": string Read-Only
}
```
### /stations/station_id/
#### GET
Returns a single station_info entry. Example :
`GET` `/station/1`
Returns
```json
{
    "id": 1,
    "name": "Station One",
    "ignore_rain": "false",
    "enabled": "true",
    "is_master": "true",
    "state": "Running",
    "reason": "Manual start"
}
```
#### POST
This is a bit tricky since stations are "created" only multiples of 8 currently, due to the default shift register output "sub-system" and needs more thought, but in general a `POST` takes a `station_info` object as a parameter and adds it to the `stations` collection
#### PUT
This is the "edit station" method. Takes a "station_info" object and updates station with `id` `station_id`. Example :
`PUT` `/station/1`
```json
{
    "id": 1,
    "name": "Station One With a Nice New Name",
    "ignore_rain": "false",
    "enabled": "true",
    "is_master": "true"
}
```
Renames station 1 to "Station One With a Nice New Name".
#### DELETE
See note for `POST`.
Example:
`DELETE` `/station/1`
Returns nothing.
### /stations/
#### GET
Returns a list of station_info entries, e.g. :
```json
{
    "stations":[
        {
            "id": 1,
            "name": "Station One",
            "ignore_rain": "false",
            "enabled": "true",
            "is_master": "true"
        },
        {
            "id": 2,
            "name": "Station Two",
            "ignore_rain": "false",
            "enabled": "true",
            "is_master": "false"
        },
        ...
    ]
}
```
#### POST
See note for /stations/id.
#### PUT
Not implemented
#### DELETE
Not implemented, or maybe "reset to default" for all stations ? 
#### Actions
Manually start station with id 1. Duration is specified :
`POST` `/stations/1/?do=start`
```json
{
    "duration" : string, HH:MM:SS format 
}
```
Example:
Manually stop station with id 1
`POST` `/stations/1/?do=start`
```json
{
    "duration" : "00:15:00" 
}
```

`POST` `/stations/1/?do=stop`

## Options
OSPy options
### JSON Format
```json
{
    "system_name": string,
    "location": string,
    "timezone": string,
    "extension_boards": integer,
    "http_port": integer,
    "logs_enabled": bool,
    ...    
}
```
### /options
#### GET
Returns the current system options :
`GET` `/options`
```json
{
    "system_name": "OSPy System",
    "location": "Paris/France",
    "timezone": "Europe/Paris",
    "extension_boards": 1,
    "http_port": 80,
    ...    
}
```
#### POST
Not implemented
#### PUT
`PUT` `/options`
```json
{
    "system_name": "OSPy System",
    "location": "Sahara Desert/Egypt",
    "timezone": "Egypt/Cairo",
    "extension_boards": 4,
    "http_port": 8080,
    ...    
}
```
Modify options
#### DELETE
Not implemented
#### Actions
None

## Logs
OSPy logs
### JSON Format
Log entry
```json
{
    "date": ISO8601 formatted timestamp, Read-Only 
    "message": string, Read-Only
    ...    
}
```
### /logs
#### GET
Returns the current system options. Example :
```json
{
    "logs": [
        {
            "date": "2014-09-20T01:35",
            "message": "Station 3 started"
        },
        {
            "date": "2014-09-20T02:10",
            "message": "Station 3 stopped"
        },
        {
            "date": "2014-09-20T01:40",
            "message": "Very intense log message"
        },
        ...
    ]
}
```
#### POST
Not implemented
#### PUT
Not implemented
#### DELETE
`DELETE` `/logs'
Clears logs
#### Actions
None

## System
OSPy System Data
### JSON Format
System data
```json
{
    "version": string, Read-Only
    "CPU_temp": string, Read-Only
    ...    
}
```
### /system
These are system level data and options, that do not belong to `/options`. Also system level actions are implemented on this resource.
#### GET
Returns the current system options. Example
```json
{
    "version": "2.1.999 (2014-09-10)",
    "cpu_temp": "1000 deg C",
    ...    
}
```
#### POST
Not implemented
#### PUT
Not implemented
#### DELETE
Not implemented
#### Actions
Restart System :
`POST` `/system/?do=restart`

Pull latest from git and restart :
`POST` `/system/?do=git_upgrade`
