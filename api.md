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
{
  // Response
}
```

## Get Video Data – `/v1/getvideodata/{video}`
This endpoint accepts a video ID as a path parameter and returns the specified video object.

An example request path would be `/v1/getmetadata/s01.e001`.

### Parameters
* Path
  * `video`
    * String
    * Unus Annus Video ID. Example: `s01.e001`
    * Required parameter

### Responses
* 200: OK
```jsonc
{
  // Response
}
```
* 404: Not Found
```jsonc
{
  "error": {
    "number": 404,
    "code": "ERRNOTFOUND",
    "message": "404 Not Found! The resource you are trying to access does not exist."
  }
}
```

## Get Video Previews – `/v1/getvidpreviews/{video}`
This endpoint accepts a video ID as a path parameter and returns the specified previews in the WEBVTT format.

An example request path would be `/v1/getvidpreviews/s01.e001`

### Parameters
* Path
  * `video`
    * String
    * Unus Annus Video ID. Example `s01.e001`
    * Required parameter

### Responses
* 200: OK
```jsonc
}
```
* 404: Not Found
```jsonc
{
    "error": {
        "number": 404,
        "code": "ERRNOTFOUND",
        "message": "404 Not Found! The resource you are trying to access does not exist."
    }
}
```

## Get Video Progress – `/v2/account/videoprogress/get`
Get the user's video progress for the specified episode.

**THIS ENDPOINT IS NOT FULLY IMPLEMENTED YET**

### Parameters
* Body
  * `uid`
    * String
    * 32 character user ID
    * Required parameter
  * `loginKey`
    * String
    * 16 character login key/token
    * Required parameter
  * `uaid`
    * String
    * Unus Annus video ID. Example `s01.e001`
    * Required parameter
### Responses
* 200: OK
  Sent on success
```jsonc
// Example for 60 seconds (1 minute) into season 1 episode 1
{
  "uaid": "s01.e001",
  "progress": 60
}
```
* 400: Bad Request
  * Sent if any of the body parameters are not set
```jsonc
{
  "error": {
    "code": 400,
    "message": "Missing fields!"
  }
}
```
* 401: Unauthorized
  * Sent if login credentials are incorrect
```jsonc
{
    "error": {
        "number": 401,
        "code": "ERRDENIED",
        "message": "401 Unauthorized! You do not have access to the requested resource."
    }
}
```

## Set Video Progress – `/v2/account/videoprogress/set`
Set the user's video progress for the specified episode

**THIS ENDPOINT IS NOT FULLY IMPLEMENTED YET**

### Parameters
* Body
  * `uid`
    * String
    * 32 character user ID
    * Required parameter
  * `loginKey`
    * String
    * 16 character login key/token
    * Required parameter
  * `uaid`
    * String
    * Unus Annus video ID. Example: `s01.e001`
    * Required parameter
  * `progress`
    * Integer
    * Amount of seconds watched in video.
    * Required parameter

### Responses
* 200: OK
  * Sent on success
```jsonc
// Example for 60 seconds (1 minute) into season 1 episode 1
{
    "uaid": "s01.e001",
    "progress": 60
}
```
* 400: Bad Request
  * Sent if any of the body parameters are not set
```jsonc
{
    "error": {
        "code": 400,
        "message": "Missing fields!"
    }
}
```
* 401: Unauthorized
  * Sent if login credentials are incorrect
```jsonc
{
    "error": {
        "number": 401,
        "code": "ERRDENIED",
        "message": "401 Unauthorized! You do not have access to the requested resource."
    }
}
```

## Change Profile Picture – `/v2/account/changepfp`
Changes the user's profile picture

### Parameters
* Body
  * `loginKey`
    * String
    * 16 character login key/token
    * Required parameter
  * `pfp`
    * File
    * Image file attached to body
    * Required parameter

### Responses
* 200: OK
  * Sent on success
```jsonc
{
    "status": "success"
}
```
* 200: OK
  * Sent if login credentials are incorrect
```jsonc
{
    "error": "Not logged in!"
}
```

## Check Login Key – `/v2/account/checloginkey`
Check the user's login key to see if they're logged in

### Parameters
* Body
  * `loginKey`
    * String
    * 16 character login key/token
    * Required parameter

### Responses
* 200: OK
  * Sent if the login key is valid
```jsonc
// Example for the "The Unus Annus Archive" account
{
    "isValid": true,
    "user": {
        "id": "2188ae130943750a4b70a5c9168ea759",
        "email": "contact@unusannusarchive.tk",
        "username": "The Unus Annus Archive",
        "pfp": {
            "originalFilename": "PNG.png",
            "filename": "/userdata/profilepics/2188ae130943750a4b70a5c9168ea759/fd6199c1.jpg",
            "width": 256,
            "height": 256,
            "format": "image/jpeg"
        }
    }
}
```
* 200: OK
  * Sent if the login key is not valid
```jsonc
{
    "isValid": false
}
```