# Text to Speech & Speech to Text

##One line solution for android Text to speech and text to Speech conversion for Android.

**Project demonstarting how to :-**

- Convert Text to speech ins Android
- Convert Speech to text without Prompting dialog
- Handling errror and Updating UI
- Sharing text content over social media
- Voice search using Speech to text 

## Usage 

Translator used factory pattern to create translators and does job in one line

**Speech to Text** :- One line solution

                TranslatorFactory.getInstance().getTranslator(TranslatorFactory.TRANSLATOR_TYPE.SPEECH_TO_TEXT, HomeActivity.this)
                                              .initialize("Hello There", HomeActivity.this);
                                              
 **Text to Speech** :- One line solution
 
                 TranslatorFactory.getInstance().getTranslator(TranslatorFactory.TRANSLATOR_TYPE.TEXT_TO_SPEECH, HomeActivity.this)
                                                 .initialize((null != message && !message ? message : "Invalid Input"), HomeActivity.this);

 **Error Handling** :- make your view/Activity implement ConversionCallaback
 
    public class HomeActivity extends AppCompatActivity implements ConversionCallaback {
 
 
 override this callabacks
 
 
    @Override
    public void onSuccess(String result) {
        Toast.makeText(this, "Result " + result, Toast.LENGTH_SHORT).show();
    }

    @Override
    public void onCompletion() {
        Toast.makeText(this, "Done ", Toast.LENGTH_SHORT).show();

    }

    @Override
    public void onErrorOccured(String errorMessage) {
       Toast.makeText(this, "Error " + errorMessage, Toast.LENGTH_SHORT).show();
    }


##Screenshots of Demo screen

For demo import and app in Android Studio

**Text to speech **

![](https://github.com/KandulaVenkatesh/MobileAssignment/blob/master/part2assignment3/Documentation/TTS.png)

**Speech to Text **

![](https://github.com/KandulaVenkatesh/MobileAssignment/blob/master/part2assignment3/Documentation/STT.png)

**Process converted output eg. Share converted text on social media

![Alt text](https://github.com/KandulaVenkatesh/MobileAssignment/blob/master/part2assignment3/Documentation/5.png)

**Real time error Handling

![Alt text](https://github.com/KandulaVenkatesh/MobileAssignment/blob/master/part2assignment3/Documentation/6.png)


##Use in your project

Simply drop translation_engine package in your project and start using one liners.





