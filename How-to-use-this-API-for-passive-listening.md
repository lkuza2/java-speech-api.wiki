# Passive Listening
Remember the computer from Star Trek? "Computer, write this wiki for me." Well, we might not possess sentient computers yet, but you can adapt this project to serve as a verbal interface.

## Method 1:
Just constantly analyze data in intervals (every 10 seconds). In every returned Google Response, get all possible responses and search each of them for a keyword. This technique, while easy to implement, taxes your internet connection significantly and might get your IP banned from the API (We have no control over what Google decides to do with this. 

##Method 2:
Just use the MicrophoneAnalyzer class and getAudioVolume() method. When the volume exceeds the ambient noise level, start recording and send the data to Google for analysis. Once again, search for keywords in the response. This technique is slightly more resource conservative than the previous one.

##Method 3: (Recommended)
What if you have a low signal to noise ratio? (In other words a lot of background noise?) While most programs employ spectral subtraction to amplify this effect, the developer of this project do not know enough about it to implement it at this time(any help, information or code on this topic is welcome). Instead, just analyze the frequency. Even the highest of squeakers do not have voices above 400hz typically so only send the data if the sound is above the volume threshold and below 400hz, (optionally above 50hz as well, but the frequency detection gets inaccurate around that level with current implementations). Here is some example code:
```
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.RandomAccessFile;

import javax.sound.sampled.AudioFileFormat;

import com.darkprograms.speech.recognizer.GoogleResponse;
import com.darkprograms.speech.recognizer.Recognizer;

public class RecognitionMain {

    public static void main(String[] args)  {
         try{
              ambientListening();
         }
         catch(Exception e){
             e.printStackTrace();
         }
     }
     private static final  MicrophoneAnalyzer mic = new MicrophoneAnalyzer(AudioFileFormat.Type.WAVE);
     private static void ambientListening() throws Exception{
         String filename = "test.wav";//Your Desired FileName
         mic.open();
         mic.captureAudioToFile(filename);//Rewrites a 10 second minimum audio clip over and over again.
         final int THRESHOLD = 10;//YOUR THRESHOLD VALUE.
         int ambientVolume = mic.getAudioVolume();//
         int speakingVolume = -2;
         boolean speaking = false;
             for(int i = 0; i<1||speaking; i++){
                 int volume = mic.getAudioVolume();
                System.out.println(volume);
                 if(volume>ambientVolume+THRESHOLD){
                     //mic.captureAudioToFile(filename);//You will want to keep a buffer most likely to
                     speakingVolume = volume;         //That the first few words aren't cut off in speech
                     speaking = true;                 //If you aren't concerned about that record here.
                     Thread.sleep(1000);
                     System.out.println("SPEAKING");
                 }
                if(speaking && volume+THRESHOLD<speakingVolume){
                      break;
                 }
                 Thread.sleep(200);//Your refreshRate
             }
               mic.close();
             //You can also measure the volume across the entire file if you want
             //to be resource intensive.
             if(!speaking){
                  ambientListening();
             }
         Recognizer rec = new Recognizer(Recognizer.Languages.ENGLISH_US);
         GoogleResponse out = rec.getRecognizedDataForWave(filename);
         System.out.println(out.getResponse());
        ambientListening();
     }
 }
```

You may also want to use a boolean array for increased accuracy by removing false positives, negatives, and too short segments of speech.

```
import java.util.Arrays;

import javax.speech.recognition.Recognizer;

import javaFlacEncoder.FLACFileWriter;


import com.darkprograms.speech.microphone.MicrophoneAnalyzer;

public class Test2 {
	private final static MicrophoneAnalyzer microphone = new MicrophoneAnalyzer(FLACFileWriter.FLAC);


	public static void main(String[] args){
		ambientListening();
	}

	public static void ambientListening(){
		String filename = "wav.test";
		try{
			microphone.captureAudioToFile(filename);
		}
		catch(Exception ex){
			ex.printStackTrace();
			return;
		}
		final int SILENT = microphone.getAudioVolume();
		boolean hasSpoken = false;
		boolean[] speaking = new boolean[10];
		Arrays.fill(speaking, false);
		for(int i = 0; i<100; i++){
			for(int x = speaking.length-1; x>1; x--){
				speaking[x] = speaking[x-1];
			}
			int frequency = microphone.getFrequency();
			int volume = microphone.getAudioVolume();
			speaking[0] = frequency<255 && volume>SILENT && frequency>85;
			System.out.println(speaking[0]);
			boolean totalValue = false;
			for(boolean bool: speaking){
				totalValue = totalValue || bool;
			}
			//if(speaking[0] && speaking[2] && speaking[3] && microphone.getAudioVolume()>10){
			if(totalValue && microphone.getAudioVolume()>20){	
				hasSpoken = true;
			}
			if(hasSpoken && !totalValue){
				try {
					Thread.sleep(100);
				} catch (InterruptedException e) {
					// TODO Auto-generated catch block
					e.printStackTrace();
				}
				break;
			}
		}
		if(hasSpoken){
	    Recognizer rec = new Recognizer(Recognizer.Languages.ENGLISH_US);
	    GoogleResponse out = rec.getRecognizedDataForWave(filename);
		}
		ambientListening();
	}
}
```

## Method 4: getLevel from TargetDataLine
One can also get the level of the target data line to determine the current volume. This is great for adding a noise level visualization. Click [here](https://github.com/The-Shadow/java-speech-api/wiki/How-to-get-the-level-of-the-TargetDataLine%3F) for more information.

