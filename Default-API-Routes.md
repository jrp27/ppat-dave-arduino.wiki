## Power ## 

Turns the TV on/off and Sets the initial volume to the desired initial volume.

**URL** : `/power`

**Method** : `POST`

**URL Params** : `params=[integer]`

**Sample URL Call** : `POST /power?params=12`

### Success Response ###

**Code**: `200 OK`

**Content Example**

```json
{
  "return_value": 1,
  "id": "",
  "name": "",
  "hardware": "esp8266",
  "connected": true
}
```

## Change Channel ## 

Changes channel to desired channel.

**URL** : `/channel`

**Method** : `POST`

**URL Params** : `params=[integer]`

**Sample URL Call** : `POST /channel?params=10`

### Success Response ###

**Code**: `200 OK`

**Content Example**

```json
{
  "return_value": 1,
  "id": "",
  "name": "",
  "hardware": "esp8266",
  "connected": true
}
```

## Channel Up ## 

Increases channel.

**URL** : `/channelup`

**Method** : `POST`

**URL Params** : `None`

**Sample URL Call** : `POST /channelup`

### Success Response ###

**Code**: `200 OK`

**Content Example**

```json
{
  "return_value": 1,
  "id": "",
  "name": "",
  "hardware": "esp8266",
  "connected": true
}
```

## Channel Down ## 

Decreases channel.

**URL** : `/channeldown`

**Method** : `POST`

**URL Params** : `None`

**Sample URL Call** : `POST /channeldown`

### Success Response ###

**Code**: `200 OK`

**Content Example**

```json
{
  "return_value": 1,
  "id": "",
  "name": "",
  "hardware": "esp8266",
  "connected": true
}
```

## Volume ## 

Changes the volume from the initial volume to the desired volume.

**URL** : `/volume`

**Method** : `POST`

**URL Params** : `params=[list of integers]`

**Sample URL Call** : `POST /volume?params=[10, 14]`

### Success Response ###

**Code**: `200 OK`

**Content Example**

```json
{
  "return_value": 1,
  "id": "",
  "name": "",
  "hardware": "esp8266",
  "connected": true
}
```

## Volume Up ## 

Increases volume.

**URL** : `/volumeup`

**Method** : `POST`

**URL Params** : `None`

**Sample URL Call** : `POST /volumeup`

### Success Response ###

**Code**: `200 OK`

**Content Example**

```json
{
  "return_value": 1,
  "id": "",
  "name": "",
  "hardware": "esp8266",
  "connected": true
}
```

## Volume Down ## 

Decreases volume.

**URL** : `/volumedown`

**Method** : `POST`

**URL Params** : `None`

**Sample URL Call** : `POST /volumedown`

### Success Response ###

**Code**: `200 OK`

**Content Example**

```json
{
  "return_value": 1,
  "id": "",
  "name": "",
  "hardware": "esp8266",
  "connected": true
}
```

## Change Email ## 

Changes default email address. Current max character count for email is set to 30.

**URL** : `/email`

**Method** : `POST`

**URL Params** : `params=[string]`

**Sample URL Call** : `POST /email?params=johnsmith4@gmail.com`

### Success Response ###

**Code**: `200 OK`

**Content Example**

```json
{
  "return_value": 1,
  "id": "",
  "name": "",
  "hardware": "esp8266",
  "connected": true
}
```