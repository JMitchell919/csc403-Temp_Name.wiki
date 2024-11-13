Rename the title to whatever, just wanting to get the embed for the video

[GPS demo](https://raw.githubusercontent.com/JMitchell919/csc403-Temp_Name/Geofence_Showcase.mkv)

Nvm, embed doesnt work :(

# Preface

Lochul uses GPS Tracking to determine the current location of its users to determine both the content feed, as well as save the location of posts that are created. A user in one location should see a completely different content feed from one that is in another location. This is accomplished via a method called geofencing. By allowing lochul to access location data users give the website the ability to compare their current GPS coordinates to predefined coordinate grids. If the user’s location falls within a certain grid, then all the posts associated with that grid are to be displayed to the user, If they are not within the grid, the user does not receive said posts. 

# Technical

## -GPS
	GPS locating is accomplished via JavaScript’s built in Navigator object. The Navigator object is a subset of the window Object (global object in JavaScript that represents the browser). This means that navigator has access to information that is normally unavailable to frontend users. Currently, lochul only uses Navigator.geolocation to access user GPS coordinates. navigator.geolocation has 3 associated methods:
	- navigator.geolocation.getCurrentPosition
		- one time call
		- takes 3 arguments: success, error, options
		- success runs if location is successfully retrieved
		- error runs if location is not successfully retrieved
		- options allow the developer to change the settings of a successful call:
			- enableHighAccuracy, if set to True, request more accurate position
			- timeout, set the max time to wait for a position
			- maximumAge, max age of a position that will be passed through 
	- navigator.geolocation.watchPosition
		- continuously watches for changes in the users location and updates
		- takes 3 arguments: success, error, options
		- success runs if location is successfully retrieved
		- error runs if location is not successfully retrieved
		- options allow the developer to change the settings of a successful call:
			-enableHighAccuracy, if set to True, request more accurate position
			-timeout, set the max time to wait for a position
			-maximumAge, max age of a position that will be passed through
 
Once the navigator.geolocation function has been successfully called latitude and longitude can be extracted from the successful return:

const latitude = position.coords.latitude;
           	const longitude = position.coords.longitude;

## OLD
Previously we used simple logic to divide LATech campus into 4 zones, example:
	localStorage.setItem('latitude', latitude);
            	localStorage.setItem('longitude', longitude);

	let zone;
           	 if (latitude > 32.5263) {
                		zone = "Zone 1"
            	}
There have been some issues with the accuracy of navigator.geolocation which made it difficult to implement geofencing in a small environment. As a therefore we have found that geofences work best when given a minimum length and with of 30 yards each.

## NEW
**Geofencing**

The current version of the application utilizes the preexisting API structure for database interaction to make geofences Scalable. Instead of defining geofences via logic, the locations are placed into a database table, and can be queried via the /zone api:

![image](https://github.com/user-attachments/assets/925c2f3b-a1b0-4b68-9b9f-61d61a41e598)


**Integration**

Implementation of the GPS into the website is simple, by taking advantage of Javascript’s document object to run a function/section of code when a specified event occurs:
document.addEventListener('DOMContentLoaded', () => {
DOMContentLoaded will execute the code locked by the even listener when the HTML document has been completely loaded and parsed. Therefore, when the website is loaded up, the event listener will trigger and run the geolocator. To display the location to the user, the header simply accesses the current zone via the api.




