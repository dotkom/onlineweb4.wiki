### App for å holde på expires (membershipApp/mApp)
Det skal opprettes en egen app som holder på _brukernavn_ og _expire time_. For at brukeren skal kunne bli et aktivt medlem av Online, må denne appen inneholde brukernavnet til medlemmet, samt en expire date.

### Hva skjer når vi går over til nye web?
Vi vil dumpe alle brukernavn fra nåværende onlineweb3 og dytte det inn i mApp med expire date på høst 2015. Når en bruker lager seg en bruker og aktiverer denne, vil OW4 slå opp i mApp og si at denne brukeren er gyldig.

### Hvordan kan et Onlinemedlem lage seg en bruker og få sine rettigheter?
* Opprette en bruker på OW4 med en valgfri epostadresse (Ikke NTNU-adresse)
* Aktivere denne eposten. Brukeren er nå en aktiv gjestebruker
* Gå inn i et eget Online-område på brukerprofilen
* Skrive inn NTNU-brukernavn, det blir nå sendt mail til stud.ntnu.no mail for å bekrefte denne.
* Når brukernavnet er bekreftet kan brukerne i førsteomgang si når de startet på studiet og hvilken studieretning de går. (Opplyses om at feilaktige opplysninger kan føre til utestening av linjeforeningen).

### Hva skjer når en bruker expirer, eller noen bytter studieretning?
* Vi skal lage et eget interface i den samme modulen i profilen hvor man kan søke om utsetting
* Bruker taster inn hvilken studieretning de går, og når planlagt slutt er.
* Dotkom vil da få dette i en modereringskø hvor vi får info om historikk på brukeren (når den er opprettet, skifter av studieretning osv.) og kan da godkjenne utsettelse av brukerstatus, eller bytte av studieretning med ny expire-date.
