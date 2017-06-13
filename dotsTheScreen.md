# dotsTheScreen

dotsTheScreen is used for setting up your monitors mgl display profile and calling the drawing screen to open during an experiment. dotsTheScreen is a sub-class of dotsAllSingletonObjects. A default profile is created using dotsTheMachineConfiguration. 

If you create a new script and enter in the code 
```
sc = dotsTheScreen.theObject
sc.open;
pause(2);
sc.close;
```

What you should see is a small black rectangle appear on screen for 2 seconds. This is because the default property value of displayIndex is set to 0, a useful setting for debugging purposes. More on properties below.

## Properties
### width (cm)
* Width is your display width measured in centimeters

### height (cm)
* Height is your display height measured in centimeters
        
### distance (cm)
* Display distance is the distance that the user is assumed to be sitting away from the computer screen. 
        
### displayIndex
* The displayIndex can either be 0, 1, or 2. 
* * 0 will open a small rectangle on your screen. 
* * 1 will open the current drawing window to the full size of your primary display monitor.
* * 2 is used to display a drawing window on a second display screen.
        
### displayPixels
* displayPixels is a rectangle that represents the display in pixels. The arguments are [0 0 width height]. So if you had a monitor that was 1440p with a width of 59.6 and height of 33.6, you'd expect a pixel density of [0 0 2560 1440] 
        
### bitdepth
* The color depth of each pixel as measured in the number of [bits](https://en.wikipedia.org/wiki/Color_depth).        
        
### multisample       
* whether or not to use mgl full-scene antialiasing
        
### windowRect
* pixel dimensions of the current drawing window [x y x2 y2]. Generally this will be set by displayIndex to either the size of a small drawing window rectangle (display index = 0, windowRect would then be 800 x 600) or full screen window (display index = 1)

        
### windowFrameRate;
The refresh rate for the current screen as measured in Hz. The screen refreshes this many times in a second. This number will almost always be either 59,60, or 144.

### pixelsPerDegree        % approximate conversion factor for the current display
* Approximate conversation factor for the current display. This number is relevant to the display distance in setting up where exactly the visual images will appear on screen in relation to a subjects eye. There is more to it, but that is beyond the scope of this wiki page.

### foregroundColor        
* foregroundColor is the color of the drawing screen foreground. Arguments are [0-255 0-255 0-255] or [0-1 0-1 0-1] depending on how your gamma table is set up.
        
### backgroundColor
* backgroundColor is the color of the drawing screen background. Arguments are [0-255 0-255 0-255] or [0-1 0-1 0-1] depending on how your gamma table is set up. The example below should display a red drawing window.
```
sc = dotsTheScreen.theObject
sc.backgroundColor = [255 0 0];
sc.open
pause(2);
sc.close;
```        
### clockFunction       
* Simple returns the current time as measured by mglGetSecs. 
        

### gammaTableFile
* a gammeTableFile is a file that contains a gamma table. Default values are used if a gamma calibration has not been done using an optical device. A custom gamma table can be used by simply including the filename as the argument. On the computer being used to type this wiki the GammTable is simply 'dots_hntvlan554_GammaTable.mat'. 

