# Logboek Friendsbook assignment
## Assignment 2

> The assignment:
>
> Start by making a design, and decide which datamodel to use.
> Make sure that you can enter and store basic information about each friend, such as:
> 
> - name
> - birthday
> - etc
> 
> Show the friends in a listview, as you did in the note-keeping application.
>

Voordat er gestart kon worden met de opdracht, heb ik eerst een plan gemaakt voor de app. Daarin heb ik schetsten gemaakt hoe de app eruit moet komen te zien. 

![Schets voor de Friendsbook app](https://github.com/Centuriooo/Friendsbook/assets/71231148/0b07d4e5-5b7a-4e54-bf76-0a8ce025cbde)
_afbeelding 1: schets voor de friendsbook app v1.0_

Zoals in de schets (afbeelding 1) te zien is, krijgt de app een 3-tal pagina’s. De frontpage bevat alle toegevoegde vrienden. Rechtsboven op deze pagina komt een knopje “add”. Met dat knopje kan er een nieuwe vriend toegevoegd worden. Op deze pagina wordt het mogelijk om informatie in te vullen over de desbetreffende vriend, zoals naam, verjaardag, telefoon nummer en email. onder aan de pagina komen twee buttons, “save” voor opslaan en “Delete” om te verwijderen. Onderaan elke pagina komt een bar met twee knoppen, “Friends” die verwijst naar de frontpage en “About” die verwijst naar de derde pagina about page. Op de about page komt een knop met daarin naar een link naar de info pagina over de app. Ook is er op deze pagina nog ruimte voor eventueel wat informatie over de app. 

Bij het maken van de app, heb ik veel gebruik gemaakt van de tutorials uit assignment 1. Ik heb weinig ervaring met het programmeren in xamarin en C# en had hierdoor dus veel aan de tutorials. Aan de hand van de tutorial code heb ik het een en ander aangepast en bijgevoegd om zo tot de friendsbook app te komen. 

![Front-page2](https://github.com/Centuriooo/Friendsbook/assets/71231148/9acc0bf4-a621-4d5f-a83c-de6e5784e260)

_afbeelding 2: frontpage friendsbook app_

De frontpage (afbeelding 2) is gebaseerd op de forntpage van de notes app uit de tutorial. Hier wordt alleen de namen van de vrienden getoond. Wanneer je op de naam klikt, kom je op de pagina uit waar de informatie voor de vriend getoond wordt. 

Het idee was om de namen in alfabetische volgorde te laten verschijnen, echter is dit niet gelukt. Ik maakte de app hier meer stuk mee, dan dat er namen op het scherm verscheen. Op een gegeven moment wilde de app niet meer functioneren, waarna ik ben terug gekeerd naar de laatste versie die wel werkte. Dit was de versie waarop de namen op volgorde van toevoegen verschijnen. Daarnaast koste het mij teveel tijd om dit verder uit te zoeken voor nu. 

![Friend-entry2](https://github.com/Centuriooo/Friendsbook/assets/71231148/a8d65b33-9a9d-4078-b2ff-4d2cfc8d670b)

_afbeelding 3: add new friend page_

De pagina om een nieuwe vriend toe te voegen (afbeelding 3) en de informatie van een vriend te tonen, dezelfde pagina. Hierop zijn een aantal zaken in te vullen voor een vriend, zoals de naam, email, telefoon nummer en verjaardag. Daarnaast is er de mogelijkheid om een notitie te maken, welke een functie is uit de tutorials. Ook deze pagina komt weer uit de tutorials, zodat ik beter leerde omgaan met nieuwe data entry en het opslaan van de nieuwe data. Wanneer er op het invoervakje van de verjaardag geklikt wordt, verschijnt er een datepicker. Deze staat standaard op de dag van vandaag.  

Ik heb hier wel het een en ander mee lopen stoeien, maar waren er niet veel gekke dingen waar het mis op liep. 

![about-page2](https://github.com/Centuriooo/Friendsbook/assets/71231148/0452d117-29b8-4f95-9345-8c3830b8b163)

_afbeelding 4: about page_

Ook de laatste pagina (afbeelding 4) komt uit de tutorials. Aan deze pagina zijn niet veel nieuwe dingen aan toegevoegd. Wel is de link onder de “learn more” knop veranderd naar de GitHub pagina waarop de code voor deze app te vinden is. Daarnaast is de banner op deze pagina aangepast naar de Friendsbook banner. 

## Assignment 3

In Assignment 3 is het de bedoeling dat er foto’s toegevoegd kunnen worden aan een vrienden profiel.

> To start, use different ways to "get" the image: (See also: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/images)
> 
> - local
> - embedded
> - via an URI (web)
> 
> Then change the application to also use and display an image you get from the built-in camera/photostream, using a Nuget library, for instance the Xam.Plugin.Media: https://devblogs.microsoft.com/xamarin/getting-started-with-the-media-plugin-for-xamarin/
> 
> The above link does not provide you with all the information required to use the camera (in particular, it does not mention that you need to **initialize** the plugin). For a more complete overview, please see  https://github.com/jamesmontemagno/MediaPlugin
> 
> Please see the readme file for the **additional** steps involved in setting up the camera for Android.
> 

Ook hiervoor is er eerst een schets gemaakt, om een idee te krijgen hoe de app eruit moet komen te zien:
![Friendsbook-app-v1 1](https://github.com/Centuriooo/Friendsbook/assets/71231148/28f74a83-973e-40f7-804c-1a65f7e805ae)

_afbeelding 5: schets voor de friendsbook app v1.1_

De pagina’s die er al zijn, die blijven in deze versie van de app. Wel wordt op de frontpage een foto icoontje toegevoegd naast de naam. Op de Friend entry page wordt een plekje bovenaan de pagina toegevoegd zodat er een foto aan de persoon gelinked kan worden. Het moet mogelijk zijn om een foto te maken met de camera en een foto te kiezen uit de galerij. Daarnaast zou er ook een mogelijkheid moeten zijn om een foto door middel van een link te kunnen plaatsten. 

![Front-page3](https://github.com/Centuriooo/Friendsbook/assets/71231148/fb4e6f5b-a9c6-45e8-a9c6-cb06798b5562)

_afbeelding 6: update frontpage_

In afbeelding 6 is de update van de frontpage te zien. Hier is niet heel veel veranderd ten opzichte van de vorige versie. Voor de namen staat nu ook de foto die gelinkt staat aan de persoon. Deze update automatisch mee wanneer die veranderd wordt op de pagina met de informatie over de vriend. 

![Friend-entry3](https://github.com/Centuriooo/Friendsbook/assets/71231148/32bd2750-6319-452e-9e8a-52613f8c169d)

_afbeelding 7: update van de friend entry page_

In afbeelding 7 is de update van de friend entry page te zien. Dit is de pagina waarin de grootste veranderingen hebben plaats gevonden. Hier kan nu een foto geplaatst worden van de vriend of een ander willekeurige foto. Dit kan doormiddel van 2 manieren: camera of de galerij. Hiervoor is gebruik gemaakt van de mediapicker class. het implementeren hiervan ging vrij gemakkelijk door middel van de tutorials en youtube video over de mediapicker. Er zit alleen wel 1 kleine bug in de library: 

Probleem met dat de foto’s 90 graden zijn gedraaid, is een bug in de library: https://github.com/xamarin/Essentials/issues/1514#issuecomment-1004314212 . Deze fout wordt niet meer opgelost, maar er zijn wel workarounds voor deze bug. Ik heb deze fixes niet uitgeprobeerd. Ik was namelijk al lang genoeg bezig met het verkrijgen van de foto’s in de preview mode, voordat de lijst opgeslagen wordt.


![about-page3](https://github.com/Centuriooo/Friendsbook/assets/71231148/e855000c-106f-4aa6-9042-83485853df16)

_afbeelding 8: About page update_

Als laatste de update van de about page in afbeelding 8. Hier is een klein stukje tekst toegevoegd met wat er nieuw is in de app. Daarnaast is er een nieuwe button bij gekomen. De “wiki” button verwijst naar de wiki op github over deze app en de “Source code” button verwijst naar de github met het project van deze app. 

* image tutorial: https://learn.microsoft.com/en-us/xamarin/get-started/tutorials/image/?tabs=vswin&tutorial-step=1
* image picker: https://www.youtube.com/watch?v=AYfGxhEHiec
* mediapicker: https://learn.microsoft.com/en-us/xamarin/essentials/media-picker?tabs=android
* colors: https://learn.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/brushes/solidcolor



