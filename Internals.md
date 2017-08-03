# Introduction
Interested in seeing how BGA actually works? Here's a peek.

# GUI
## Splash screen
The splash screen, provides a nice opener for the application while it is being launched. To build the splash screen, two classes were created: one to build the screen, and one to initialize and destroy it after the app interface was completely loaded. 

The progress bar was created using the JProgressBar component of the javax.swing package. To run the progress bar, the following code is used: 
... SwingUtilities.invokeLater(new Runnable() {
        public void run() {
        progressBar.setValue(theProgress);
        setMessage(theMessage);
      }
    }); 
    ...
The method is here is used because the application thread needs to update the UI. 

## Images

## Layout managers

## Buttons and action listeners 


# Beneath the surface
## Recording sound

## Analyzing frequencies

## Displaying threads on the UI