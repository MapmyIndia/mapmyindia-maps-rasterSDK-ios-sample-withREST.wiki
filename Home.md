![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)

  

# MapmyIndia  Raster Maps  iOS SDK

  

## [Getting Started](#Getting-Started)

 MapmyIndia’s iOS Map SDK helps to embed MapmyIndia maps within your iOS application. Through customized raster tiles, you can add different map layers to your application and add bunch of controls and gestures to enhance map usability thus creating potent map based solutions for your customers.

  

## [API Usage](#API-Usage)

Your MapmyIndia Maps SDK usage needs a set of license keys ([get them here](http://www.mapmyindia.com/api/signup) ) and is governed by the API [terms and conditions](https://www.mapmyindia.com/api/terms-&-conditions).

As part of the terms and conditions, you cannot remove or hide the MapmyIndia logo and copyright information in your project.

Please see [branding guidelines](https://www.mapmyindia.com/api/advanced-maps/API-Branding-Guidelines.pdf) on MapmyIndia [website](https://www.mapmyindia.com/api) for more details.

The allowed SDK hits are described on the [plans](https://www.mapmyindia.com/api/) page. Note that your usage is

shared between platforms, so the API hits you make from a web application, Android app or an iOS app all add up to your allowed daily limit.

  

## [Setup your Project](#Setup-your-Project)

  

#### Create a new project in Xcode.

  

- Drag and drop the MapmyIndia Map SDK Framework (Mapbox.framework) to your project. It must be added in embedded binaries.

- Drag and drop the `MapmyIndiaAPIKit` Framework to your project. It must be added in embedded binaries. It is a dependent framework.

- In the Build Phases tab of the project editor, click the + button at the top and select .New Run Script Phase.. Enter the following code into the script text field: bash `${BUILT_PRODUCTS_DIR}/${FRAMEWORKS_FOLDER_PATH}/Mapbox.framework/strip-frameworks.sh`

- For iOS9 or later, make this change to your

info.plist (Project target > info.plist > Add row and set key `NSLocationWhenInUseUsageDescription`, `NSLocationAlwaysUsageDescription`)

  

Add your MapmyIndia Map API keys to your `AppDelegate.m` as follows-
    1. Add the following import statement.
                 
```

    #import <MMIFramework/MMIFramework.h>
    
```

   2.Add the following to your application:didFinishLaunchingWithOptions: method, replacing restAPIKey and mapSDKKey with your own API keys:
   
```

[LicenceManager sharedInstance].restAPIKey=your_rest_api_key;
[LicenceManager sharedInstance].mapSDKKey=your_java_script_key;

```


1. Add the following import statement.

#### Objective-C

```objectivec

#import <MapmyIndiaAPIKit/MapmyIndiaAPIKit.h>

```

#### Swift

```swift

import MapmyIndiaAPIKit

```



To initialize SDK you have to set required keys. You can achieve this using

two ways:

****First Way (Preferred)****

By adding following keys in `Info.plist` file of your project `MapmyIndiaSDKKey`, `MapmyIndiaRestKey`, `MapmyIndiaAtlasClientId`, `MapmyIndiaAtlasClientSecret`, `MapmyIndiaAtlasGrantType`.

****Second Way****

You can also set these required keys programmatically.

Add the following to your `application:didFinishLaunchingWithOptions`: method, replacing `restAPIKey` and `mapSDKKey` with your own API keys:

  

#### Objective-C

```objectivec

[MapmyIndiaAccountManager setMapSDKKey:@.MAP SDK KEY.];

[MapmyIndiaAccountManager setRestAPIKey:@"REST API KEY.];

[MapmyIndiaAccountManager setAtlasClientId:@.ATLAS CLIENT ID"];

[MapmyIndiaAccountManager setAtlasClientSecret:@.ATLAS CLIENT

SECRET.];[MapmyIndiaAccountManager setAtlasGrantType:@.GRANT TYPE.];

//always put client_credentials

[MapmyIndiaAccountManager setAtlasAPIVersion:@.1.3.11"]; // Optional; deprecated

```

#### Swift

```swift

MapmyIndiaAccountManager.setMapSDKKey("MAP SDK KEY")

MapmyIndiaAccountManager.setRestAPIKey(.REST API KEY")

MapmyIndiaAccountManager.setAtlasClientId("ATLAS CLIENT ID")

MapmyIndiaAccountManager.setAtlasClientSecret("ATLAS CLIENT SECRET")

MapmyIndiaAccountManager.setAtlasGrantType("GRANT TYPE.) //always put client_credentials

MapmyIndiaAccountManager.setAtlasAPIVersion(.1.3.11") // Optional; deprecated

```



## [Add a MapmyIndia Map](#Add-a-MapmyIndia-Map)

#### Objective-C

```objectivec

#import <MMIFramework/MMIFramework.h>
@interface MapViewController : UIViewController
{
MMIMapView* mapView;

}
@end

@implementation MapViewController

- (void)viewDidLoad {
   [super viewDidLoad];
   mapView = [MMIMapView alloc] 
   initWithFrame:self.view.frame];
   [self.view addSubview:mapView];
}
@end

```


## [Map Interactions](#Map-Interactions)

  

### Set Zoom Level

  Set zoom to 4 for country level display and 18 for house number display

  #### Objective-C

```objectivec

[mapView setZoom:14];

```


  
### Current Location

  

The following function will display user’s current location on the map.

#### Objective-C

```objectivec

mapView.showUserLocation=YES;

NSLog(@"User's location: %@", mapView.userLocation);

```

## [Map Events](#Map-Events)

The Map object should implement the methods of the MMIDelegate protocol corresponding to the events you wish it to receive. This delegate can also be used to detect map overlays selection. Delegate handles gesture events, tap on annotation (marker), long press on map and map center coordinates.

#### Objective-C
```

-(void)mapViewRegionDidChange:(MMIMapView *)mapView;
-(void)afterMapMove:(MMIMapView *)map byUser:(BOOL)wasUserAction;
-(void)afterMapZoom:(MMIMapView *)map byUser:(BOOL)wasUserAction;
-(void)tapOnAnnotation:(MMIAnnotation *)annotation onMap:(MMIMapView *)mapView

```

### Map Tap/Long Press

To capture single tap on map events, use singleTapOnMap method from MMIDelegate -

#### Objective-C

```

- (void)singleTapOnMap:(MMIMapView *)map at:(CGPoint)point;

```

For long press event, use longPressOnMap method of MMIDelegate -
#### Objective-C

```

- (void)longPressOnMap:(MMIMapView *)map at:(CGPoint)point;

```

  

## [Map Overlays](#Map-Overlays)


### Add marker

To add a marker, create a MMIAnnotation object that includes a location, title/subtitle and markerImage etc.

#### Objective-C

```objectivec

MGLPointAnnotation *point = [[MGLPointAnnotation alloc] init];

point.coordinate = CLLocationCoordinate2DMake(28.550834, 77.268918);

point.title = @"Annotation";

[self.mapView addAnnotation:point];

```

  

### Remove marker

#### Objective-C

```objectivec

[mapView removeAnnotation:annotation]; // to remove a single marker

[mapView removeAllAnnotations]; // to clear all markers on map

```


### Change Default Marker Icon

#### Objective-C

```

annotation.markerImage=[UIImage imageNamed:@"placemarker.png"]; //formats supported - png,jpg
annotation.makerSize=CGSizeMake(48, 48); //set any size that looks good with your image

```

### Marker Opacity

#### Objective-C

```

MMIAnnotation* annotation=[[MMIAnnotation alloc] init];
annotation.latitude=28.123
annotation.longitude=78.563
annotation.opacity=0.5;
[mapView addAnnotation:annotation];

```

  

##  [Info Window](#Info-Window)

  

Enable display of info windows on annotation tap event.

#### Objective-C
  

```

MMIAnnotation* annotation=[[MMIAnnotation alloc] init];
annotation.latitude=28.123
annotation.longitude=78.563
annotation.title=@"Welcome";
annotation.canShowCallout=YES;
annotation.opacity=1.0;

```

  

### Marker Clustring

  

To enable auto-clustering on all markers displayed on map, set the value to True. Default is False. See marker clustering in action in the samples bundled in the SDK.

#### Objective-C
  
```swift

mapView.clusteringEnabled=NO;

```

To create custom callout view create a class inherited from `.MGLCalloutView.` and `.UIView.`. Override draw function of `UIView` to design your own callout view.

  

  

## [Polylines](#Polylines)

  

### Add a Polyline

#### Objective-C

```objectivec

NSArray *locations = [NSArray arrayWithObjects:
[[CLLocation alloc] initWithLatitude:28.54937553 longitude:77.26795197],
[[CLLocation alloc] initWithLatitude:28.54939461 longitude:77.26816559],
[[CLLocation alloc] initWithLatitude:28.54946899 longitude:77.26811981],
[[CLLocation alloc] initWithLatitude:28.54972458 longitude:77.26800537],nil];
[mapView drawPolyLine:locations];

```
  

### Remove a Polyline

#### Objective-C

```

[mapView removePolyLine];

```

### Customize a Polyline

Change width of polyline -

#### Objective-C

```

mapView.polylineWidth=4.0;

```

### Change Color of Polyline-

#### Objective-C

```

mapView.polylineColor=[UIColor greenColor];

```
  



## [Polygons](#Polygons)

  

### Add a Polygon

#### Objective-C

```objectivec

NSMutableArray* polygonVertices = [[NSMutableArray alloc] initWithCapacity:50]; 

CLLocation* location1=[[CLLocation alloc] initWithLatitude:26.613434longitude:75.758556]; 
CLLocation* location2=[[CLLocation alloc] initWithLatitude:26.311922longitude:76.492635]; 
CLLocation* location3=[[CLLocation alloc] initWithLatitude:26.230916longitude:76.130366]; 
CLLocation* location4=[[CLLocation alloc] initWithLatitude:26.364601longitude:75.832132]; 
CLLocation* location5=[[CLLocation alloc] initWithLatitude:26.613434longitude:75.758556];
  
[polygonVertices addObject:location1]; 
[polygonVertices addObject:location2]; 
[polygonVertices addObject:location3]; 
[polygonVertices addObject:location4]; 
[polygonVertices addObject:location5];     
[mapViewdrawPolyLine:polygonVertices];

```

  

## [Circles](#Circles)

  

#### Add a Circle

You must specify the following parameters to add a circle on the map –

-   position (latitude, longitude)
-   radiusInMeters (in meters)
-   lineWidthInPixels (width of circle stroke)

#### Objective-C

```objectivec

MMIAnnotation* annotation=[[MMIAnnotationalloc] init];
annotation.latitude=28.526;
annotation.longitude=78.568;
annotation.radiusInMeters=500; 
annotation.lineWidthInPixels=5;

```

#### Customize the Circle

#### Objective-C

```

annotation.lineColor=[UIColor redColor]; //change the stroke color of the circle
annotation.fillColor=[UIColor colorWithRed:.5 green:.466 blue:.733 alpha:.25]; //change the fill color of the circle

```

<br/>

## [Rest API Kit](https://github.com/MapmyIndia/mapmyindia-maps-vectorSDK-iOS-sample-withREST-beta/wiki/REST-API-Kit)

 Rest API Kit is a iOS wrapper library on MapmyIndia's offered Rest APIs. For more detail go to [MapmyIndia's Rest APIs](https://www.mapmyindia.com/api/advanced-maps/doc/interactive-map-api).



For any queries and support, please contact:

  

![Email](https://www.google.com/a/cpanel/mapmyindia.co.in/images/logo.gif?service=google_gsuite)

Email us at [apisupport@mapmyindia.com](mailto:apisupport@mapmyindia.com)

  

![](https://www.mapmyindia.com/api/img/icons/stack-overflow.png)

[Stack Overflow](https://stackoverflow.com/questions/tagged/mapmyindia-api)

Ask a question under the mapmyindia-api

  

![](https://www.mapmyindia.com/api/img/icons/support.png)

[Support](https://www.mapmyindia.com/api/index.php#f_cont)

Need support? contact us!

  

![](https://www.mapmyindia.com/api/img/icons/blog.png)

[Blog](http://www.mapmyindia.com/blog/)

Read about the latest updates & customer stories

  

  

> _© Copyright 2019. CE Info Systems Pvt. Ltd. All Rights Reserved. |_ [_Terms & Conditions_](http://www.mapmyindia.com/api/terms-&-conditions)

> _mapbox-gl-native copyright (c) 2014-2019 Mapbox._
