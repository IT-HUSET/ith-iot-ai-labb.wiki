# Kompetenskvällar för IoT och AI - del två

![Snodd bild med IoT + AI = AIoT](https://tm.shgstatic.com/prod/public/inline-images/AIoT.png)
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

I lektionsmaterialet klassificeras frukter i en av två klasser: mogen och omogen. 
