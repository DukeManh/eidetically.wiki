# Test To Be Completed (0% Remaining)

***
# Completed Test Included in Final Submission (20% Completed)

# Account Test
##	Test that “free” accounts don’t have access to “premium” account features
1.	Login with a “free” account
2.	Check the “free” features and test that they properly function
3.	Attempt to access “premium” features and confirm that they are inaccessible 

##	Test that “premium” accounts have access to all features
1.	Login with a “premium” account
2.	Check the “free” features and test that they properly function
3.	Attempt to access “premium” features and confirm that they are accessible

##	“Free” accounts within the database
1.	Create a “free” account
2.	Find the account within the user database
3.	Confirm that they are marked a “free” user within the database
4.	Login within the app 
5.	Confirm that they are a “premium” user within the app

##	“Premium” accounts within the database
1.	Create a “premium” account
2.	Find the account within the user database
3.	Confirm that they are marked a “premium” user within the database
4.	Login within the app 
5.	Confirm that they are a “premium” user within the app

# Image Layout Test
##	Check the “Waterfall” layout in all the libraries
1.	Access the app and go into one of the libraries
2.	If already not applied, apply the “Waterfall” layout
3.	Scroll down from the top to the bottom
4.	Use the zoom to zoom in all the way 
5.	Scroll down from the top to the bottom
6.	Use the zoom to out all the way 
7.	Scroll down from the top to the bottom
8.	Confirm that the layout is working

##	Check the “Justified” layout in all the libraries
1.	Access the app and go into one of the libraries
2.	If already not applied, apply the “Justified” layout
3.	Scroll down from the top to the bottom
4.	Use the zoom to zoom in all the way 
5.	Scroll down from the top to the bottom
6.	Use the zoom to out all the way 
7.	Scroll down from the top to the bottom
8.	Confirm that the layout is working

About Tab Test
##	Check that the “Contact” tab sends an email to the proper email address (One of the developers)
1.	Click on the “About” button on the toolbar
2.	Click on the “Contact” button
3.	Select the email app of your choosing
4.	Send an email
5.	Check the receiving email address to see if the email properly sent through or not

# Completed Test (80% Completed)

# Sign In test 
## Test sign in with Google
1.	Click “Sign In” button
2.	Click “Sign in with Google”
3.	Click on the Google Test Account to Authorize this App to use that Account
4.	Create a library and upload an image
5.	Sign Out and Sign-In and check if changes were saved
6.	Confirm that the account is still signed in to verify that it is connected properly    

## 	Test sign in with GitHub
1.	Click “Sign In” button
2.	Click “Sign in with GitHub”
3.	Click on the GitHub Test Account to Authorize this App to use that Account
4.	Create a library and upload an image
5.	Restart the page and check that changes were saved
6.	Confirm that the account is still signed in to verify that it is connected properly 

##	Test sign in with Facebook
1.	Click “Sign In” button
2.	Click “Sign in with Facebook”
3.	Click on the Facebook Test Account to Authorize this App to use that Account
4.	Create a library and upload an image
5.	Restart the page and check that changes were saved
6.	Confirm that the account is still signed in to verify that it is connected properly 

# Image Library Test
##	Test adding new image libraries
1.	Click the plus button next to “Libraries”
2.	Name the library “Temp”
3.	Check that the library count on the bottom right of the page increments properly
4.	Refresh the page and look for the “Temp” library to confirm that changes are made properly

##	Test adding new images to image libraries
1.	Add a new image in the library and name it “Temp-Image”
2.	Check that the image count on the bottom right increments properly
3.	Refresh the page and look for the “Temp-Image” image to confirm that changes are made properly

##	Test search function
1.	In the search bar search for “Temp-Image”
2.	Confirm that “Temp-Image” is the correct image and that no other image exists after the search
3.	In the “National flags collection” library search for “Japan” and confirm that the flag of Japan is the only result
4.	In the “Interior designer” library search for “Turned on pendant lamps” and confirm that a picture of pendant lamps is the only result
5.	In the “Healthy meals everyday” library search for “Caesar Salad” and confirm that a picture of Caesar salad is the only result

##	Test the “Rename” button
1.	Click on the “Temp” library
2.	Click on the “Rename” button
3.	Rename the library to “Foo”
4.	Refresh the page and confirm that the changes were made properly
5.	Rename the library back to “Temp”
6.	Refresh the page and confirm that the changes were made properly

##	Test the “Open in new tab” button
1.	Click on the “Temp” library
2.	Click on the “Open in new tab” button
3.	Confirm that the new tab that opened is the “Temp” library

##	Test “Share” button
1.	Click on the “Temp” library
2.	Click on the “Share” button
3.	Check the top of the screen for the notification saying “Link copied to clipboard”
4.	Go into an incognito tab or other browser equivalent
5.	Paste the link and search
6.	Confirm that the resulting webpage is of the app showing the “Temp” library

##	Test removing image libraries filled with images
1.	Go into the “Temp” library 
2.	Add 10 more temp images and call them “Temp-Image-2”, “Temp-Image-3”, etc.
3.	Check that the image count increments properly for all added images
4.	Refresh the page to confirm that they are all added properly
5.	Click on the “Temp” library and click the “Delete” button on the toolbar that shows up
6.	Delete the library
7.	Check that the image count is 10 less
8.	Check the library count and check that it decremented properly
9.	Refresh the page 
10.	Search for “Temp-Image” and confirm that it no longer exists
11.	Search for the other 9 images that were in that library and confirm that they don’t exists either

# Image Editing Test

##	Test image all image effects
1.	Go into a library and select an image
2.	Click on the “Edit” button
3.	Confirm that the edit view and the selected image appears within the edit screen
4.	Select the “Effects” option
5.	Select the first effect (“Edge Enhance”) and then click “Apply”
6.	Check the library and confirm that the effect was correctly applied to the image
7.	Refresh the page to confirm that the changes are saved
8.	Repeat steps 1-7 for all the other effects (“Emboss”, “Grungy”, “Hazy”, “Lomo”, “Radial Blur”, “Sin City” and “Tilt Shift”)

##	Test all image filters
1.	Go into a library and select an image
2.	Click on the “Edit” button
3.	Confirm that the edit view and the selected image appears within the edit screen
4.	Select the “Filters” option
5.	Select the first filter (“Cross Process”) and then click “Apply”
6.	Check the library and confirm that the effect was correctly applied to the image
7.	Refresh the page to confirm that the changes are saved
8.	Repeat steps 1-7 for all the other Filters (“Glow Sun”, “Jarques”, “Love”, “Old Boot”, “Orange Peel”, “Pin Hole”, “Sepia”, “Sun Rise” and “Vintage”)

##	Test image level adjust feature (Brightness, Contrast, Exposure, Saturation)
1.	Go into a library and select an image
2.	Click on the “Edit” button
3.	Confirm that the edit view and the selected image appears within the edit screen
4.	Select the “Adjust” option
5.	Adjust the brightness slider all the way to the left and click “Apply”
6.	Check the library and confirm that the brightness of the image was changed
7.	Refresh the page to confirm that the changes are saved
8.	Select the image again to be edited
9.	This time move the brightness slider all the way to the right and click “Apply”
10.	Check the library and confirm that the brightness of the image was changed
11.	Refresh the page to confirm that the changes are saved
12.	Now repeat steps 1-11 for the “Contrast”, “Exposure” and “Saturation” sliders

##	Test all possible orientations for images
1.	Go into a library and select an image
2.	Click on the “Edit” button
3.	Confirm that the edit view and the selected image appears within the edit screen
4.	Select the “Orientation” option
5.	Click on “Rotate Left” and then click “Apply”
6.	Check the library and confirm that the effect was correctly applied to the image
7.	Refresh the page to confirm that the changes are saved
8.	Repeat steps 1-7 for the other orientations (“Rotate Right”, “Flip Horizontally”, “Flip Vertically”)
9.	Once all those buttons are tested do steps 1-4 once again
10.	Use the angle slider and change the angle of the image from 0 to 90 and then click “Apply”
11.	Check the library and confirm that the orientation change was correctly applied to the image
12.	Refresh the page to confirm that the changes are saved

##	Test all possible crops for image
1.	Go into a library and select an image
2.	Click on the “Edit” button
3.	Confirm that the edit view and the selected image appears within the edit screen
4.	Select the “Crop” option
5.	Select the “Square” crop and then click “Apply”
6.	Check the library and confirm that the crop was correctly applied to the image
7.	Refresh the page to confirm that the changes are saved
8.	Repeat steps 1-7 for the other crops (“Banner”, “Round”, “5:4” and “4:3”)

##	Test resizing for images
1.	Go into a library and select an image
2.	Click on the “Edit” button
3.	Confirm that the edit view and the selected image appears within the edit screen
4.	Select the “Resize” option
5.	Change the height to be “100” and then click “Apply”
6.	Check the library and confirm that the resize was correctly applied to the image
7.	Refresh the page to confirm that the changes are saved
8.	Repeat steps 1-7 for the other heights in increments of 100 as well as Widths in increments of 100 as well

##	Test adding shapes to images 
1.	Go into a library and select an image
2.	Click on the “Edit” button
3.	Confirm that the edit view and the selected image appears within the edit screen
4.	Select the “Shapes” option
5.	Add a square
6.	Change the color, opacity, stroke to random values and then click “Apply”
7.	Check the library and confirm that the shape was correctly added to the image
8.	Refresh the page to confirm that the changes are saved
9.	Repeat steps 1-7 for the other shapes with varying opacity, stroke color, stroke width and fill color

##	Test adding text to images
1.	Go into a library and select an image
2.	Click on the “Edit” button
3.	Confirm that the edit view and the selected image appears within the edit screen
4.	Select the “Text” option
5.	Change the default text
6.	Change the font
7.	Change the font size 
8.	Change to fill color to something other than black
9.	Change the opacity
10.	Change the stroke color
11.	Change the text width
12.	Click the “Apply” button
13.	Check the library and confirm that the shape was correctly added to the image
14.	Refresh the page to confirm that the changes are saved
15.	Repeat steps 1-14 with other settings

# Image Sidebar Test
##	Adding tags to an Image
1.	Upload a test image and name it “Temp-Image”
2.	Add the tag “Temp” to the image
3.	Refresh the page to confirm that the tags are added properly

##	Adding notes to an image
1.	Select the “Temp-Image” 
2.	In the notes section add “Hello World”
3.	Refresh the page to confirm that the tags are added properly

##	Test if link is correct
1.	Select any image in the library
2.	Copy the link under the notes section
3.	Paste the link into a browser
4.	Confirm that the resulting image is the same one selected in the app
5.	Do steps 1-4 for other images

##	Check if image information is accurate
1.	Select an image 
2.	Look for the image within the database
3.	Check if the size is the same
4.	Check if the file type is the same
5.	Check if the “Last Updated” date is the same
6.	Check if the upload date is the same
7.	Check if the link leads to the correct images
8.	Do steps 1-7 for other images

# Image Toolbar Test
##	Test “Select” button
1.	Go into a library
2.	Click on the select button on the sidebar
3.	Click an image in the library
4.	The selected image should now be the image that was clicked on

##	Test “Copy” button
1.	Go into a library
2.	Click on the select button on the sidebar
3.	Click an image in the library
4.	The selected image should now be the image that was clicked on
5.	Click on the “Copy” button
6.	Paste the image on a document
7.	Confirm that the pasted image is correct

##	Test “Cut” button
1.	Go into a library
2.	Click on the select button on the sidebar
3.	Click an image in the library
4.	The selected image should now be the image that was clicked on
5.	Click on the “Cut” button
6.	Paste the image on a document
7.	Confirm that the pasted image is correct
8.	Check the library and see if it’s still there
9.	Refresh the page and check if the image still exists in the library

##	Test “Paste” button
1.	Go into a library
2.	Click on the select button on the sidebar
3.	Click an image in the library
4.	The selected image should now be the image that was clicked on
5.	Click on the “Cut” button
6.	Paste the image on a document
7.	Confirm that the pasted image is correct
8.	Check the library and see if it’s still there
9.	Refresh the page and check if the image still exists in the library

##	Test “Delete” button
1.	Add an image and call it “Temp-Image-2”
2.	Check that the image count increments properly
3.	Refresh the page to confirm that it is saved properly
4.	Select the image and click on the “Delete” button
5.	Check that the image count decrements properly
6.	Refresh the page to ensure that the image is deleted properly

##	Test “Slide” button
1.	Go into a library and select the first image
2.	Click on the “Slide” button
3.	Click the “Zoom In”, “Zoom Out” and “Fullscreen” buttons on the top of the view and confirm that they work as intended
4.	Go through the images in the slideshow view until the last image in the library
5.	Exit out of the view using the “Exit” button and confirm it functions properly as well

##	Test edit button
1.	Go into a library and select an image
2.	Click on the “Edit” button
3.	Confirm that the edit view and the selected image appears within the edit screen

##	Test save button
1.	Go into a library and select an image
2.	Click on the “Save” button
3.	The image should now be downloading locally on your computer
4.	Open the image file and confirm that the image was the one selected
