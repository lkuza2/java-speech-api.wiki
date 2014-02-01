##Is it necessary?
JARVIS uses the Java Sound API to record audio. By default, the Microphone Class (and, consequently, all subclasses) will use the Default System Microphone as determined by the JRE implementation. As such, in 99% of scenarios, selecting the microphone is unnecessary. If you ever do want to select a microphone (due to say a specific implementation on Linux or adding a front end feature for the end user), just use these easy steps to do so.

##Basics
The a TargetDataLine is a stream of audioData from an audio input device. The AudioSystem provides the default TargetDataLine based off which microphone can support the specified audio format and the default system microphone. To generate a TargetDataLine from a specific audio source, one has to use a Line.Info to specify where the TargetDataLine should originate from. Here is some code to generate a TargetDataLine from that info.

	public static TargetDataLine getTargetDataLine(Line.Info lineInfo){
		try {
			return (TargetDataLine) AudioSystem.getLine(lineInfo);
		} catch (LineUnavailableException ex) {//If the line is unavailable, it returns
			ex.printStackTrace();
			return null;
		}
	}
To set the TargetDataLine for the Microphone class or any subclasses use. `Microphone.setTargetDataLine(TargetDataLine);`
The following section will cover how to determine what the LineInfo of the specified data is. 

##Enumerating the Microphones
First, if you are selecting a specific microphone, you will need to know the properties of said microphone. Here is the basic code to list all the Microphones properties. Doing so well allow you to manually grab the data from the Microphone in a format the hardware supports. You cannot get a higher sampling rate than the Microphone allows for instance. Here is some code fragments that will print out the properties of all the lines available on your system.  

		//Enumerates all available microphones
		Mixer.Info[] mixerInfos = AudioSystem.getMixerInfo();
		for (Mixer.Info info: mixerInfos){
			Mixer m = AudioSystem.getMixer(info);
			Line.Info[] lineInfos = m.getTargetLineInfo();
			if(lineInfos.length>=1){//Only prints out info is it is a Microphone
				System.out.println("Line Name: " + info.getName());//The name of the AudioDevice
				System.out.println("Line Description: " + info.getDescription());//The type of audio device
				for (Line.Info lineInfo:lineInfos){
					System.out.println ("\t"+"---"+lineInfo);
					Line line;
					try {
						line = m.getLine(lineInfo);
					} catch (LineUnavailableException e) {
						// TODO Auto-generated catch block
						e.printStackTrace();
						return;
					}
					System.out.println("\t-----"+line);
				}
			}
		}

The way most operating systems handle the Audio Device is by using it's name (specified by Mixer.getName()). So if you are looking for a specific microphone, that is the output you should pay attention to. In the event you want user interaction of this data, you will need to transform it in some way.

##Front End Transformation
There are several manners to present this data to the user. I would recommend using a HashMap and then adding the KeySet() to a non-editable ComboBox. Then add a itemListener to change the TargetDataLine using `Microphone.setTargetDataLine(TargetDataLine)`. Here is a method that generates the HashMap.

	/**
	 * Generates a hashmap to simplify the microphone selection process.
	 * The keyset is the name of the audio device's Mixer
	 * The value is the first lineInfo from that Mixer.
	 * @author Aaron Gokaslan (Skylion)
	 * @return The generated hashmap
	 */
	public static HashMap<String, Line.Info> enumerateMicrophones(){
		HashMap<String, Line.Info> out = new HashMap<String, Line.Info>();
		Mixer.Info[] mixerInfos = AudioSystem.getMixerInfo();
		for (Mixer.Info info: mixerInfos){
			Mixer m = AudioSystem.getMixer(info);
			Line.Info[] lineInfos = m.getTargetLineInfo();
			if(lineInfos.length>=1)//Only adds to hashmap if it is audio input device
				out.put(info.getName(), lineInfos[0]);//Please enjoy my pun
		}
		return out;
	}

Such a hashmap simplifies the microphone selection process for the end user. Feel free to add any implementations of microphone selection processes to this wiki.