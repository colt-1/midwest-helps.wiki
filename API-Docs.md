# API DOCS

Unique Identifiers are GUIDs and will be generated server side on POST. Cosmos PartitionKey is set server side.

## Get Single Record

Get record by ID:
https://localhost:5000/api/listing/:id

```
{
    "id": string,
    "partitionKey": string,
    "name": string,
    "category": BusinessCategory,
    "hours": number,
    "phoneNumber": string,
    "website": string,
    "message": string,
    "facebookUrl": string,
    "instagramUrl": string,
    "livestreamUrl": string,
    "orderUrl": string,
    "giftCardUrl": string,
    "interactions": BusinessInteraction[],
    "deliveryApps": BusinessDeliveryApp[]
}
```
--------------------

## Get Page of Records
Get Page of Records:
https://localhost:5000/api/listing/page/:pageNumber

```javascript
[
    {
        "id": string,
        "partitionKey": string,
        "name": string,
        "category": BusinessCategory,
        "hours": number,
        "phoneNumber": string,
        "website": string,
        "message": string,
        "facebookUrl": string,
        "instagramUrl": string,
        "livestreamUrl": string,
        "orderUrl": string,
        "giftCardUrl": string,
        "interactions": BusinessInteraction[],
        "deliveryApps": BusinessDeliveryApp[]
    },
    ...
]
```
--------------------

## Post New Listing
Post New Business Listing
https://localhost:5000/api/listing/

Content-Type:application/json
```json
{
    "BusinessName": "TacoBell",
    "BusinessType": 1,
    "PhoneNumber": "7014910059",
    "LiveStreamUrl": "Twitch.tv/colathro",
    "OrderUrl": "Grubhub.com",
    "MessageToCustomer": "WE ARE OPEN PLEASE COME EAT.",
    "CurbSide": true,
    "TakeOut": true,
    "DriveThru": true,
    "Deliverry": true,
    "LiveStream": true,
    "AppointmentOnly": true,
    "UberEats": true,
    "Grubhub": true,
    "DoorDash": true,
    "Postmates": true,
    "FoodDudes": true,
    "BiteSquad": true
}
```