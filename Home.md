# Geolocation.Blazor

<table>
<tbody>
<tr>
<td><a href="#geolocationcoordinates">GeolocationCoordinates</a></td>
<td><a href="#geolocationposition">GeolocationPosition</a></td>
</tr>
<tr>
<td><a href="#geolocationpositionerror">GeolocationPositionError</a></td>
<td><a href="#geolocationpositionexception">GeolocationPositionException</a></td>
</tr>
<tr>
<td><a href="#geolocationservice">GeolocationService</a></td>
<td><a href="#igeolocationservice">IGeolocationService</a></td>
</tr>
<tr>
<td><a href="#positionchangedeventargs">PositionChangedEventArgs</a></td>
<td><a href="#positionerroreventargs">PositionErrorEventArgs</a></td>
</tr>
<tr>
<td><a href="#positionoptions">PositionOptions</a></td>
</tr>
</tbody>
</table>


## GeolocationCoordinates

Represents the data from a location query

### Accuracy

The accuracy of the retrieved latitude and longitude, expressed in meters

### Altitude

The device's altitude

### AltitudeAccuracy

The accuracy of the retrieved altitude, expressed in meters

#### Remarks

May be null

### Heading

The direction towards which the device is facing, in clockwise degrees from true north

#### Remarks

May be null

### Latitude

The device's latitude

### Longitude

The device's longitude

### Speed

The device's velocity in meters per second

#### Remarks

May be null

### ToString

Returns a the latitude and longitude in a string

#### Returns

A string with a latitude and longitude


## GeolocationPosition

A class that contains a timestamp and a <a href="#geolocationcoordinates">GeolocationCoordinates</a> object

### Coords

A <a href="#geolocationcoordinates">GeolocationCoordinates</a> object that contains the location query result

### Timestamp

The time of retrieval, unix time expressed in milliseconds

### ToString

Returns a string representation of the <a href="#geolocationposition.coords">GeolocationPosition.Coords</a> property

#### Returns

A string that represents a <a href="#geolocationcoordinates">GeolocationCoordinates</a> object


## GeolocationPositionError

A class that contains info about an encountered error while querying a device's location

### Code

An error code representing the encountered error

#### Remarks

Three error codes are possible: 
| 
| 1 | The acquisition of the geolocation information failed because the page didn't have the permission to do it. | 
| 2 | The acquisition of the geolocation failed because at least one internal source of position returned an internal error. | 
| 3 | The time allowed to acquire the geolocation, defined by <a href="#positionoptions.timeout">PositionOptions.Timeout</a> information was reached before the information was obtained. | 


### Message

A human-readable string representation of the error

### ToString

Returns the <a href="#geolocationpositionerror.message">GeolocationPositionError.Message</a> property

#### Returns

A human-readable string


## GeolocationPositionException

Similar to the <a href="#geolocationpositionerror">GeolocationPositionError</a> class, but used as an exception

### Constructor

Initializes a new instance of the <a href="#geolocationpositionexception">GeolocationPositionException</a> class

### Constructor(info, context)

Initializes a new instance of the <a href="#geolocationpositionexception">GeolocationPositionException</a> class

| Name | Description |
| ---- | ----------- |
| info | *System.Runtime.Serialization.SerializationInfo*<br>The <a href="#system.runtime.serialization.serializationinfo">System.Runtime.Serialization.SerializationInfo</a> object that holds the serialized object data about the exception being thrown |
| context | *System.Runtime.Serialization.StreamingContext*<br>The <a href="#system.runtime.serialization.streamingcontext">System.Runtime.Serialization.StreamingContext</a> that holds contextual information about the source or destination |

### Constructor(message, innerException)

Initializes a new instance of the <a href="#geolocationpositionexception">GeolocationPositionException</a> class

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>The exception message |
| innerException | *System.Exception*<br>The inner exception |

### Constructor(message)

Initializes a new instance of the <a href="#geolocationpositionexception">GeolocationPositionException</a> class

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>The exception message |

### Code


## GeolocationService

The main entry point of the API

### Constructor(jSRuntime)

Initializes a new instance of the <a href="#geolocationservice">GeolocationService</a> class, and requests objects through dependency injection

| Name | Description |
| ---- | ----------- |
| jSRuntime | *Microsoft.JSInterop.IJSRuntime*<br>An <a href="#microsoft.jsinterop.ijsruntime">Microsoft.JSInterop.IJSRuntime</a> object |

### AttachEvents

### ClearWatchAsync(System.Int64)

### Finalize

Destructs the object and disposes of remaining <a href="#system.idisposable">System.IDisposable</a>s

### GetCurrentPositionAsync(Geolocation.Blazor.PositionOptions)

### GetCurrentPositionAsync(System.Action{Geolocation.Blazor.GeolocationPosition},System.Action{Geolocation.Blazor.GeolocationPositionError},Geolocation.Blazor.PositionOptions)

### InjectJSHelper

Creates a JavaScript object with helper methods

### OnPositionChanged(eventArgs)

A method that is when <a href="#geolocationservice.positionchanged">GeolocationService.PositionChanged</a> should fire

| Name | Description |
| ---- | ----------- |
| eventArgs | *Geolocation.Blazor.PositionChangedEventArgs*<br>A <a href="#positionchangedeventargs">PositionChangedEventArgs</a> object representing the event arguments |

### OnPositionError(eventArgs)

A method that is when <a href="#geolocationservice.positionerror">GeolocationService.PositionError</a> should fire

| Name | Description |
| ---- | ----------- |
| eventArgs | *Geolocation.Blazor.PositionErrorEventArgs*<br>A <a href="#positionerroreventargs">PositionErrorEventArgs</a> object representing the event arguments |

### PositionChanged

### PositionError

### WatchPositionAsync(System.Action{Geolocation.Blazor.GeolocationPosition},System.Action{Geolocation.Blazor.GeolocationPositionError},Geolocation.Blazor.PositionOptions)


## IGeolocationService

An interface that defines a Geolocation Service

### AttachEvents

A method that can be called to attach the <a href="#igeolocationservice.positionchanged">IGeolocationService.PositionChanged</a> and <a href="#igeolocationservice.positionerror">IGeolocationService.PositionError</a> events

### ClearWatchAsync(id)

A function that unregisters a handler registered with <a href="#igeolocationservice.watchpositionasync(system.action{geolocation.blazor.geolocationposition},system.action{geolocation.blazor.geolocationpositionerror},geolocation.blazor.positionoptions)">IGeolocationService.WatchPositionAsync(System.Action{Geolocation.Blazor.GeolocationPosition},System.Action{Geolocation.Blazor.GeolocationPositionError},Geolocation.Blazor.PositionOptions)</a>

| Name | Description |
| ---- | ----------- |
| id | *System.Int64*<br>A unique id, acquired from <a href="#igeolocationservice.watchpositionasync(system.action{geolocation.blazor.geolocationposition},system.action{geolocation.blazor.geolocationpositionerror},geolocation.blazor.positionoptions)">IGeolocationService.WatchPositionAsync(System.Action{Geolocation.Blazor.GeolocationPosition},System.Action{Geolocation.Blazor.GeolocationPositionError},Geolocation.Blazor.PositionOptions)</a> |

### GetCurrentPositionAsync(options)

Gets the device's position

| Name | Description |
| ---- | ----------- |
| options | *Geolocation.Blazor.PositionOptions*<br>Optional <a href="#positionoptions">PositionOptions</a> object |

#### Returns

A <a href="#geolocationposition">GeolocationPosition</a> object with the device's current location and the retrieval timestamp

### GetCurrentPositionAsync(success, error, options)

Takes two delegates that will be called once, either when the location is acquired, or when there is an error

#### Remarks

When there is an error, the success delegate will not be called

| Name | Description |
| ---- | ----------- |
| success | *System.Action{Geolocation.Blazor.GeolocationPosition}*<br>A delegate that takes a <a href="#geolocationposition">GeolocationPosition</a> object, and returns nothing |
| error | *System.Action{Geolocation.Blazor.GeolocationPositionError}*<br>A delegate that takes a <a href="#geolocationpositionerror">GeolocationPositionError</a> object, and returns nothing |
| options | *Geolocation.Blazor.PositionOptions*<br>An optional <a href="#positionoptions">PositionOptions</a> object |

### PositionChanged

An event that is triggered when the device's position changes

#### Remarks

For this event to fire at all, <a href="#igeolocationservice.attachevents">IGeolocationService.AttachEvents</a> will first need to be called

### PositionError

An event that is triggered when an error is encountered querying the device's position

#### Remarks


- 
- 


### WatchPositionAsync(success, error, options)

Registers two delegates that are called every time the browser detects a change in the device's location

#### Remarks

May be called more than once with the same location

| Name | Description |
| ---- | ----------- |
| success | *System.Action{Geolocation.Blazor.GeolocationPosition}*<br>A delegate that takes a <a href="#geolocationposition">GeolocationPosition</a> object, and returns nothing |
| error | *System.Action{Geolocation.Blazor.GeolocationPositionError}*<br>A delegate that takes a <a href="#geolocationpositionerror">GeolocationPositionError</a> object, and returns nothing |
| options | *Geolocation.Blazor.PositionOptions*<br>An optional <a href="#positionoptions">PositionOptions</a> object |

#### Returns

A unique identifier that may be used in <a href="#igeolocationservice.clearwatchasync(system.int64)">IGeolocationService.ClearWatchAsync(System.Int64)</a>


## PositionChangedEventArgs

A class that wraps a <a href="#geolocationposition">GeolocationPosition</a> for use in events

### Position

The <a href="#geolocationposition">GeolocationPosition</a> that is wrapped


## PositionErrorEventArgs

Wraps a <a href="#geolocationpositionerror">GeolocationPositionError</a> object for use in events

### Error

The <a href="#geolocationpositionerror">GeolocationPositionError</a> object that is wrapped


## PositionOptions

A class that contains options for retrieving locations

### EnableHighAccuracy

Indicates whether to sacrifice performance for accuracy

#### Remarks

May result in longer response times

### MaximumAge

The oldest a cached position may be

### Timeout

The longest time the device may take to retrieve the location, in milliseconds

### ToString

Returns a string representation of the options

#### Returns

A human-readable string
