# Introduction
Interested in seeing how Resonance actually works? Here's a peek.

# GUI
## Splash screen
The splash screen, provides a nice opener for the application while it is being launched. To build the splash screen, two classes were created: one to build the screen (SplashScreen), and one to initialize and destroy it after the app interface was completely loaded (SplashScreenMain). 

The progress bar was created using the JProgressBar component of the javax.swing package. 
    
    public void setProgress(int progress){
    final int theProgress = progress;
    SwingUtilities.invokeLater(new Runnable() {
      public void run() {
        progressBar.setValue(theProgress);
      }
    });
  }
To initialize the splash screen, the SplashScreenMain class is called from the main method of the AppInterface class with a try-catch method.
       
    try {
    	   UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
    	   }
    	   catch (Exception e) {
    	      e.printStackTrace();
    	   }
    	   new SplashScreenMain();

## Images
### Importing images
Images are imported by placing the images directly in the Resonance project folder. 
### Displaying images
Images are displayed by assigned them to an ImageIcon object which is part of the javax.swing package. The image object is then assigned to a label and then displayed on a panel. 

     ImageIcon icon = new ImageIcon("fret.jpg");
### Generating random images
Image prompts are randomly displayed by placing all possible images within an ImageIcon array. java.util.Random is then used to select a random image to display. 

    ImageIcon[] note ={eImage, aImage, dImage, gImage, bImage};
			
			int noteIndex = rand.nextInt(note.length);
			promptImage = note[noteIndex];
			
 		return promptImage;
### Timed images
The image note prompts on screen are not only displayed at random but also switch at 3 second intervals. In order to do this, an ImageTimer class was extended to the thread and called by the startActionListener. The thread continually slept for 3 seconds and then proceeded to generate and display the random image. 
    
    class ImageTimer extends Thread {
	    public void run() {
	       while (true) {
	           try {
	               Thread.sleep(3000);
	           }
	           catch (InterruptedException e) {
	           }
	       	Prompt imageOutput = new Prompt();
			ImageIcon icon = imageOutput.ImagePrompt();
			imageLabel.setVisible(true);
			imageLabel.setHorizontalAlignment(SwingConstants.CENTER);
			imageLabel.setVerticalAlignment(SwingConstants.CENTER);
			imageLabel.setIcon(icon);
	       }
	    }
	}

## Layout managers
BorderLayout and GridLayout were both utilized for most of the Resonance interface. Panels in the east, west, south, and center hold UI components and were arranged using BorderLayout. Components in the center and east panels were arranged using Grid Layout. 

*GridLayout in use*

        imagePanel.setLayout(new GridLayout(2,1));
        imagePanel.add(imageLabel);
        imagePanel.add(label1);
*BorderLayout in use*

        frame.getContentPane().add(BorderLayout.NORTH, utilPanel);
        frame.getContentPane().add(BorderLayout.CENTER, imagePanel);
        frame.getContentPane().add(BorderLayout.EAST, eastPanel);
        frame.add(new JSeparator(), BorderLayout.SOUTH);

## Buttons and ActionListeners 
In order to make the application interactive, ActionListeners were implemented for each button. When a button is clicked, the button's ActionListener is called. Within the ActionListener, methods to perform actions are called. For this reason, the ActionListeners serve as the backbone of the application. 
An example of ActionListeners utilized with the Help button
   
    class HelpListener implements ActionListener{
        public void actionPerformed(ActionEvent event){
        	// call Help method
### The Mixer Menu
The mixer radio buttons are created differently because they must be generated to correspond with whatever mixers the current operating system has. To create the mixer buttons the following code was used: 

    ButtonGroup group = new ButtonGroup();
        JRadioButtonMenuItem []buttons = new JRadioButtonMenuItem[mixerInfo.length];
        for (int i = 0; i < mixerInfo.length; i++) {
        		buttons[i] = new JRadioButtonMenuItem(i + ". " + mixerInfo[i]);
        		group.add(buttons[i]);
        		buttons[i].setSelected(true);
        		buttons[i].setMnemonic(KeyEvent.VK_M); //mixer
        		
        		buttons[i].addActionListener(this);
        		menu.add(buttons[i]);
        }
The button array calls information from the SoundRecordingUtil class to determine the amount of mixers an operating system has and their respective names. The ActionListener for the button array overrides the method declaration in a supertype. It determines the button source and then passes this value over to any other methods called within the listener. 

    /**
     * Get mixer choice from user
     */
	@Override
	public void actionPerformed(ActionEvent e) {
		//JButton buttonPressed = (JButton)e.getSource(); 
				JRadioButtonMenuItem buttonPressed = (JRadioButtonMenuItem)e.getSource();
				buttonPressed.setVisible(true);
				if (!busy) {
					mixerChoice = Integer.parseInt(buttonPressed.getText().substring(0,1));
						if (mixerTester.testMixer(AudioSystem.getMixer(mixerInfo[mixerChoice])))
							label1.setText("Mixer not supported. Select a different mixer");
						else
							label1.setText(buttonPressed.getText() + " selected. Ready to record.");
					
				}
				else
					label1.setText("Busy");
	}

### Scroll Pane
As the list of instructions for the app grew, a scrolling label was needed to maintain component spacing. This was created using the following code: 

    JScrollPane helpScrollPane = new JScrollPane(helpLabel);
                helpScrollPane.setVerticalScrollBarPolicy(
                                JScrollPane.VERTICAL_SCROLLBAR_ALWAYS);
                helpScrollPane.setPreferredSize(new Dimension(250, 250));
                helpScrollPane.setPreferredSize(new Dimension(250, 250));
                helpScrollPane.setBorder(
                    BorderFactory.createCompoundBorder(
                        BorderFactory.createCompoundBorder(
                                        BorderFactory.createTitledBorder("Welcome to Resonance"),
                                        BorderFactory.createEmptyBorder(5,5,5,5)),
                        helpScrollPane.getBorder()));
A ScrollPane was initialized with the helpLabel inside. The helpLabel's text was called using a method that could be easily changed whenever developments were needed. After that, the pane's dimensions were set, a scroll bar and a border was created. Finally the entire pane was added a panel. 

# Beneath the surface
## Recording sound
Due to the limited amount of time available to develop Resonance, a pre-written Sound Recording Utility was modified for use. Input was taken from the computer's mixer from the guitar and stored in a byte array through the ByteArrayOutputStream. A sample was taken at the rate of 44100 samples a second. The basic record method is as follows: 

     public void start() throws LineUnavailableException {
        format = getAudioFormat();
        DataLine.Info info = new DataLine.Info(TargetDataLine.class, format);
        
		
		Mixer.Info[] mixerInfo = AudioSystem.getMixerInfo();
		
		Mixer mixer = AudioSystem.getMixer(mixerInfo[mixNum]);

        audioLine = (TargetDataLine)mixer.getLine(info);
        
		//}
        try {
        	audioLine.open(format);
        } catch (LineUnavailableException ex) {
        	ex.printStackTrace();
        }
        audioLine.start();
 
        byte[] buffer = new byte[BUFFER_SIZE];
        int bytesRead = 0;
 
        recordBytes = new ByteArrayOutputStream();
        isRunning = true;

        while (isRunning) {
            bytesRead = audioLine.read(buffer, 0, buffer.length);
            recordBytes.write(buffer, 0, bytesRead);
			NoteID note = new NoteID();
			int max = 0;
			for (int i = 0; i < buffer.length; i++) {
				max = Math.max(buffer[i], max);
				output[i] = buffer[i];
			}
			if (max > 5) {
				//System.out.println(note.noteID(buffer) + " ");
				currentNote = note.noteID(buffer);
			}
        }
    }
## Analyzing frequencies
The data coming into the computer from the guitar are stored in a byte array. This first byte array acts as a buffer; the data in the buffer are analyzed and new audio data overwrites the buffer. The data from that array are written into 12 arrays. Each of these arrays represents a frequency that corresponds with a note. The buffer array is much longer than the frequency arrays, so each frequency array is filled (but not overwritten) multiple times before the buffer array is empty. If the data from the buffer array are at the same frequency as the frequency array that it is writing into, then the peaks and troughs of the buffer array will add to the same indexes in that frequency array every time. This will result in a large difference between the minimum and maximum values in the frequency array. When the data in the buffer array are at a different frequency, the peaks and troughs will add to different places in the frequency array, resulting in insignificant maximum and minimum values. Whichever frequency array of the 12 has the greatest difference between its minimum and maximum values determines which note is being played. 

*Determining min and max values from array in order to determine noteID*
    
    public int fillAndMaxMinDiff(byte[] a, byte[] b) {
		int max = a[0];
		int min = a[0];
		int x = 0;
		for(int i = 0; i < b.length; i++) {
			if (x >= a.length)
				x = 0;
			a[x] += b[i];
			x++;
		}
		
		for (int i = 0; i < a.length; i++) {
			max = Math.max(a[i], max);
			min = Math.min(a[i], min);
		}
		return max-min;
	}

## Threads
### Image Prompts
Image prompts were displayed on 3 second intervals using threads. The Thread.sleep method controlled the timing of the images. The following code was used to generate images onscreen: 

    class ImageTimer extends Thread {
    	boolean keepGoing = true;
    	ImageIcon icon;
	    public void run() {
	    	while (keepGoing) {
	           
	    		Prompt imageOutput = new Prompt();
	    		icon = imageOutput.ImagePrompt();
	    		imageLabel.setVisible(true);
	    		imageLabel.setHorizontalAlignment(SwingConstants.CENTER);
	    		imageLabel.setVerticalAlignment(SwingConstants.CENTER);
	    		imageLabel.setIcon(icon);
	    		try {
	    			Thread.sleep(3000); // 3 seconds
	    		}
	    		catch (InterruptedException e) {
	    		}
	    	}
	    }
	}

### User Feedback
User feedback is displayed in real time using a thread that depends on both the audio recording thread and the noteID class. The input is received and analyzed by the noteID utility against the prompted note. The accuracy of the played note is then displayed to the user as follows: 

    Thread noteIDOutput = new Thread(new Runnable() {
        			public void run() {
        				//System.out.println(continueOutput);
        				while (continueOutput) {
        					try {
        						if (noteIDUtil.currentNote.equalsIgnoreCase(timer.icon.toString().substring(timer.icon.toString().length()-5, timer.icon.toString().length()-4)) || noteIDUtil.currentNote.equalsIgnoreCase(timer.icon.toString().substring(timer.icon.toString().length()-6, timer.icon.toString().length()-4)))
        							label1.setText("Note Detected: " + noteIDUtil.currentNote + "CORRECT");
        						else
        							label1.setText("Note Detected: " + noteIDUtil.currentNote + " INCORRECT");
        					} catch (NullPointerException ex) {
        						ex.printStackTrace();
        					}
        				}
        			}
        		});
### Waveform Display
The waveform is drawn from the byte array to which all incoming audio data is written. This for loop draws the data by moving along the x axis and drawing an oval at each spot on that axis. The y position of that oval is determined by adding the value at the corresponding index to the halfway line of the panel.

      for (int x = 0; x < waveformLabel.getWidth(); x++) {
          g.fillOval(x, waveformLabel.getHeight()/2 + wavBytes[x], 5, 5);
      }
