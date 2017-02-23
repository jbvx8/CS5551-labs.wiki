Jackie Batson <br>
Class ID: 3 <br>
Lab 5 <br><br>

[Source Code](https://github.com/jbvx8/CS5551-labs/tree/master/Source/Lab5) <br><br>

This app was run on a Samsung Galaxy Tab S2, Android 6.0.1 <br>
It launches with the sign up page: <br>
![](https://github.com/jbvx8/CS5551-labs/blob/master/Documentation/Lab5-launch.png) <br><br>
The address is already filled in with my location using the Google Maps api (it's my neighbor's address, but close!).  The user can still edit this address.  The user image just defaults to the android icon if no photo is taken.  If the user tries to press okay without filling in any field, they won't be able to progress and a warning is displayed telling them to fill out the missing fields: <br>
![](https://github.com/jbvx8/CS5551-labs/blob/master/Documentation/Lab5-launch-empty.png) <br><br>
When all the fields are filled, they can press OK.  <br>
![](https://github.com/jbvx8/CS5551-labs/blob/master/Documentation/Lab5-launch-complete.png) <br><br>
If no picture was taken, the default android icon is used for a marker on the map, which will show the user's location: <br>
![](https://github.com/jbvx8/CS5551-labs/blob/master/Documentation/Lab5-map-default.png)<br><br>
If the user wants to use a custom photo, they can press the TAKE PHOTO button on the Sign Up page. This brings them to the Photo Activity: <br>
![](https://github.com/jbvx8/CS5551-labs/blob/master/Documentation/Lab5-photoScreen.png)<br><br>
If the TAKE PHOTO button is pressed on this page, the tablet or phone's camera is launched.  After the photo is taken, it displays on this page:<br>
![](https://github.com/jbvx8/CS5551-labs/blob/master/Documentation/Lab5-photo-taken.png)<br><br>
After pressing OK, they are returned to the Sign Up page, where the android icon photo is replaced with the photo they just took:<br>
![](https://github.com/jbvx8/CS5551-labs/blob/master/Documentation/Lab5-photo-onLaunch.png)<br><br>
Now if the user presses OK, the map screen will show their location with the photo they just took as the marker:<br>
![](https://github.com/jbvx8/CS5551-labs/blob/master/Documentation/Lab5-map-photo.png)<br><br>