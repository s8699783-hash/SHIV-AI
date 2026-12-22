# SHIV AI — Android starter project

यह Android Studio के लिए शुरुआती Kotlin प्रोजेक्ट है। इसमें हिंदी UI, microphone permission flow और foreground-service notification scaffold है।

## महत्वपूर्ण सीमा
यह ZIP अभी पूरा working “Hey Shiv” hotword detector नहीं है। हमेशा सुनने वाला wake-word engine जोड़ना बाकी है। Android में ऐप बंद/बैकग्राउंड में माइक्रोफ़ोन चलाने पर स्पष्ट foreground notification और runtime permission जरूरी हैं; Android/One UI बैटरी और background नियमों के कारण इसे हर परिस्थिति में 24x7 चलाने की गारंटी नहीं दी जा सकती।

## असली “Hey Shiv” जोड़ना
1. Picovoice Console पर developer account बनाकर Android के लिए AccessKey लें।
2. Porcupine Android SDK को उसके वर्तमान आधिकारिक निर्देशों के अनुसार Gradle में जोड़ें।
3. Console में custom keyword “Hey Shiv” model बनाएँ और Android `.ppn` model को `app/src/main/assets/` में रखें।
4. `WakeService.kt` में Porcupine manager initialize करें; wake callback पर ही speech recognition शुरू करें।
5. Hindi speech-to-text और Hindi text-to-speech को Android `SpeechRecognizer` / `TextToSpeech` से जोड़ें। हिंदी recognition device/provider पर निर्भर है।
6. AccessKey को public GitHub repo या HTML/JS में कभी commit न करें।

## Build
Android Studio में इस folder को Open करें, Gradle sync करें, फिर Run दबाएँ। JDK 17 और Android SDK 35 सेट करें। Android Studio/Gradle versions के साथ plugin compatibility जाँचें।

## Privacy
माइक्रोफ़ोन केवल user द्वारा सेवा चालू करने के बाद foreground service में इस्तेमाल होना चाहिए। हमेशा दिखाई देने वाली notification रखें, stop control दें, और audio को बिना स्पष्ट अनुमति रिकॉर्ड/अपलोड न करें।
