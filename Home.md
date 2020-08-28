This repository is used to link an **animation** for the web,
all animation are based and created with *Inkscape*
You can proposed some link to grow our project.

Here is some notes to obtain an **animation** designed on *Inkscape*
## Create the svg file :
First Create a new file,
then File, scroll down to **Document Properties (Shift+Ctrl+D)**
Set the units into **px** 
*width* **250**, *height* **250**
![Screenshoot workspace](link Pictures)
Close the pop up window
inside create a path lets say a *star*
Click on the Icon *stars and polygon* you can set the corners in the bar window and draw
## Tips :
To drags the workspace in the center hold the middle button mouse 
To Zoom In/Out Hold the Ctrl+scroll the middle mouse
![Screenshoot workspace](link Pictures)
you can personalise the star with: stroke, background color by selecting the select and transform object
![Screenshoot workspace](link Pictures)
then select the star Set the **Fill**, **Stroke**, and the **Stroke Style** *see pictures*
![Screenshoot workspace](link Pictures)
To see the center of the star we create guides by click and hold Left Mouse in the rulers Upper and left side after selecting our object
![Screenshoot workspace](link Pictures)
Save as, scroll the extension into Optimised SVG (*.svg), save and click OK in the pop up window

## Now Lets make the animation in our browser
Open the file with your *text editor* or an IDE like *Sublime text*
Here is my code :
'''
<?xml version="1.0" encoding="UTF-8"?>
<!-- Created with Inkscape (http://www.inkscape.org/) -->
<svg width="250" height="250" version="1.1" viewBox="0 0 66.146 66.146" xmlns="http://www.w3.org/2000/svg" xmlns:cc="http://creativecommons.org/ns#" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
 <metadata>
  <rdf:RDF>
   <cc:Work rdf:about="">
    <dc:format>image/svg+xml</dc:format>
    <dc:type rdf:resource="http://purl.org/dc/dcmitype/StillImage"/>
    <dc:title/>
   </cc:Work>
  </rdf:RDF>
 </metadata>
 <g transform="translate(0 -230.85)">
  <path d="m46.772 286.18-14.842-7.816-14.853 7.7956 2.847-16.531-12.004-11.717 16.602-2.4007 7.4341-15.037 7.4134 15.047 16.598 2.4236-12.02 11.7z" fill="none" stroke="#000"/>
 </g>
</svg>
'''
the code we need to change is the path near the end.
This is the code inserted to have the animation rotation
'''
<path d="m46.772 286.18-14.842-7.816-14.853 7.7956 2.847-16.531-12.004-11.717 16.602-2.4007 7.4341-15.037 7.4134 15.047 16.598 2.4236-12.02 11.7z" fill="none" stroke="#000">
	<animateTransform attributeName="transform"
                          attributeType="XML"
                          type="rotate"
                          from="0 32 32.4"
                          to="360 32 32.4"
                          dur="10s"
                          repeatCount="indefinite"/>
  </path>
'''

Noticed I end the path at the end of the animation and include element description the *animateTransform*
You can read some **Tips** in the link below
[animateTransform](https://developer.mozilla.org/fr/docs/Web/SVG/Element/animateTransform) 

Save and open the with your web browser.
*Note* Internet Explorer is not compatible for the animation.

