# Konvensjoner og workflow Onlineweb4

* Tester

### Pull requests

Vi skal slutte med å merge kode inn i onlinewebben selv. Målet er å bruke pull requests på Github til å gjøre dette.

Pull requests fungerer slik at andre i dotkom kan se gjennom koden du har skrevet før den havner i repoet med alt annet arbeid vi gjør. Dette lar oss fået bedre overblikk over hva slags kode som flyter gjennom git, og eventuelt rette opp f.eks. feil eller mangler i dokumentasjon før endringene merges.

Mer info om pull requests kan finnes på github sine hjelpesider for collaboration: https://help.github.com/categories/63/articles

### Språk i koden

Vi koder for et stort sett norskt publikum, derfor gir det mest mening at vi holder verbositeten til norsk.

Eksempel:
`
location = models.CharField("beliggenhet", ... )
`

I tillegg ønsker vi å tilby oversettelse av alt vi uttrykker på norsk gjennom kode i webben. Dette gjøres med en translate funksjon som fins i django.

Vi bruker ugettext_lazy for dette:
`
from django.utils.translation import ugettext_lazy as _
`

Det blir dermed seende slik ut:
`
location = models.CharField(_("beliggenhet"), ... )
`

Mer om translation i django kan man finne i dokumentasjonen. En link om lazy: https://docs.djangoproject.com/en/dev/topics/i18n/translation/#lazy-translations

### Lenker til innhold på forsiden

Forsidden er bygget opp av flere forskjellige seksjoner. Disse seksjonene inneholder deretter underseksjoner. En enkel måte for å skulle mellom seksjonene, og innholdet,samt permlinke til spesifikt innhold bygger vi opp lenkene innad i forsiden slik:

`/#seksjon/subseksjon`

Eks. lenke til dotKom under about/om Online: `/#about/dotkom`

på denne måten kan vi enkelt hente seksjon, og underseksjon, samt lenke direkte til innholdet.
 
### Alle modeller skal ha en permalink

Når vi skal hente url til en modell, så skal vi **__ikke__** bruke `{% url name_of_view kwargs %}`, men `<a href="{{ object.get_absolute_url }}"></a>`

Basically involverer dette at modellene selv vet hvordan de skal lenkes til, og reversing av url forgår i modellen.

Dette er mer utfyllende forklart her; https://docs.djangoproject.com/en/dev/ref/models/instances/?from=olddocs#the-permalink-decorator