# Kompetenskvällar för IoT och AI - del två

![Snodd bild med IoT + AI = AIoT](https://miro.medium.com/v2/resize:fit:4800/format:webp/1*CV81vQUQTq-ko_ER9gvqjg.png)
## Instruktioner för del två
Nu är det dags att börja slåss med [Azure](https://portal.azure.com) i allmänhet och [Custom vision service](https://www.customvision.ai/) i synnerhet. Tanken är att du ska 

* Bestämma vilken typ av objekt du vill klassificera (t.ex. grönsaker eller frukter)
* Skapa en modell för klassificering av bilder i Azure 
* Skaffa fram ett antal bilder som kan användas för att...
* ...träna vår modell att klassificera den typ av objekt du bestämt dig för.

## Länkar
* Lektionsmaterial från MS hittar du [här](https://github.com/microsoft/IoT-For-Beginners/tree/main/4-manufacturing/lessons/1-train-fruit-detector).
* [Här](https://youtu.be/YI772q5v3yI) är en genomgång av Custom vision service.
* [Hur du skapar en Cognitive Service](https://learn.microsoft.com/en-us/azure/cognitive-services/cognitive-services-apis-create-account)
* [Quickstart - Image classification](https://learn.microsoft.com/en-us/azure/cognitive-services/custom-vision-service/getting-started-build-a-classifier)
* [Klassificering för att sortera tomater](https://www.youtube.com/watch?v=j4RWJTs0QCk)

## Bestäm vad du vill klassificera
Klassificering av bilder inom AI går, - oerhört förenklat - ut på att en modell tränas med ett antal bilder av en viss typ av objekt (djur t.ex.). Vid träningen taggas/klassificeras varje bild med en klass/kategori t.ex. 'katt' eller 'hund'. Efter att modellen tränats och visat tillräckligt bra resultat vid testning kan den användas för att avgöra om bilder, som den tidigare inte sett, föreställer en hund eller en katt. 

I lektionsmaterialet klassificeras frukter i en av två klasser: mogen och omogen men du kan såklart välja att klassificera vad du vill. Du behöver minst fem och gärna fler än 30 bilder av det du vill klassificera när du tränar modellen. En grundregel är att ju fler bilder att träna på desto bättre resultat.

## Skapa resurser i Azure
Det som behövs för att lösa det här problemet i Azure är en [Custom Vision Service](https://www.customvision.ai/). Hoppa [hit](https://github.com/microsoft/IoT-For-Beginners/tree/main/4-manufacturing/lessons/1-train-fruit-detector#task---create-a-cognitive-services-resource) i materialet för att se hur du kan göra det. När du väljer vilken förtränad modell din modell ska bygga på väljer du *General (Compact)*
