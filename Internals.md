# Introduction
Interested in seeing how BGA actually works? Here's a peek.

# GUI
## Splash screen
The splash screen, provides a nice opener for the application while it is being launched. To build the splash screen, two classes were created: one to build the screen (SplashScreen), and one to initialize and destroy it after the app interface was completely loaded (SplashScreenMain). 

The progress bar was created using the JProgressBar component of the javax.swing package. To initialize the splash screen, the SplashScreenMain class is called from the main method of the AppInterface class.

## Images
### Importing images
Images are imported by placing the images directly in the BGA project folder. 
### Displaying images
Images are displayed by assigned them to an ImageIcon object which is part of the javax.swing package. The image object is then assigned to a label and then displayed on a panel. 
### Generating random images
Image prompts are randomly displayed by placing all possible images within an ImageIcon array. java.util.Random is then used to select a random image to display. 

## Layout managers

## Buttons and action listeners 


# Beneath the surface
## Recording sound

## Analyzing frequencies

## Displaying threads on the UI