# Payment

### Payment
* Generic object (Attendance event, prokom thingy, etc)
* Sum
* Payment Deadline (optional)

//for logging/history
* added date 
* change date
* last change

### PaymentRelation object 
* Payment
* User
* Datetime

### Diskusjon
* Hvordan skal vi integrere det med attendee objectet (paid flagget)
* Støtte for flere "priser" per event?
* Hidden events (Julebord etc)

#### Skal man kunne melde seg på uten og betale (sånn som det er nå)
* Betale for og melde seg på
 * Arrkom får penger med en gang (Mindre behov for og ta folk sine kneskåler)
 * De fleste ting fungerer på denne måten
* Påmelding før betaling
 * Lavere terskel (Folk kan være skeptiske til og melde seg på ting hvis de må betale med en gang)
 * Hva skjer når fristen går ut? (Blir meldt av automatisk, prikk, utsettelse, etc)
  * Venteliste bumps (Står på en mail fra thingwall at rimelig tid for betaling hvis du blir bumpa er 48 timer)

### Selve betalingen
* Slenge inn en knapp i påmeldingsboksen
* Ny boks med litt mer meta info om betalingen?

### Hvis ikke betalt
* automatisk av melding dersom man ikke har betalt
* Bump fra venteliste
* Automatisk prikk

### Knapp
* Ha en knapp på min side
* Knapp under event-info
 * Kan putte inn mer enn bare betaling
* Knapp ved siden av påmelding knapp
 * Samler din status

### pros and cons ved ikke påmeldt før betaling
* Arkom får penger med en gang
* Boolean løsning 