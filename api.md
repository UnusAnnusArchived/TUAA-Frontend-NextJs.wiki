# API Endpoints

## Roku Feed – `/roku/v1/feed`
This endpoint provides the Roku specified feed format for the Roku app.

### Responses
* 200: OK – Will return with ~12k lines of JSON with info about every video.

## Swift Get All Metadata – `/swift/v1/getallmetadata`
This is just a modified version of `/v1/getallmetadata` that was added while the Swift app was being developed.

The only thing different about it is that it outputs an object with two keys that contain arrays instead of an array containing 2 other arrays.

### Responses
* 200: OK
```jsonc
{
  // Response
}
```

## Get All Metadata – `/v1/getallmetadata`
This endpoint returns an array, with another nested array for each season, which contains all the video objects for that season, in order.

### Responses
* 200: OK

## Get Specials Metadata – `/v1/gets00metadata`
This endpoint returns an array of all the episodes in season 0 (specials), in order.

### Responses
* 200: OK
```jsonc
{
  // Response
}
```

## Get Season 1 Metadata – `/v1/gets01metadata`
This endpoint returns an array of all the episodes in season 1, in order

### Responses
* 200: OK
```jsonc
```