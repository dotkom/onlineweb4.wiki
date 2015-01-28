# Payment

### Payment
* Generic object (Attendance event, prokom thingy, etc)
* Sum
* Payment Deadline (optional)

### PaymentRelation object 
* Payment
* User
* Datetime

### Diskusjon
* Hvordan skal vi integrere det med attendee objectet (paid flagget)
* Skal man kunne melde seg på uten og betale (sånn som det er nå)
* Hva skjer når fristen går ut? (Blir meldt av automatisk, prikk, utsettelse, etc)
 * Venteliste bumps (Står på en mail fra thingwall at rimelig tid for betaling hvis du blir bumpa er 48 timer)
* Støtte for flere "priser" per event?

### Selve betalingen
* Slenge inn en knapp i påmeldingsboksen
* Ny boks med litt mer meta info om betalingen?

### Historikk 
* logging
 * added date 
 * change date
 * last change

### Hvis ikke betalt
* automatisk av melding dersom man ikke har betalt
* Bump fra venteliste
* Automatisk prikk

### Forskjellige priser
* ikke relevant?
* kan bli relevant i fortiden?

### Knapp
* Ha en knapp på min side
* Knapp under event-info
 * Kan putte inn mer enn bare betaling
* Knapp ved siden av påmelding knapp
 * Samler din status

### pros and cons ved ikke påmeldt før betaling
* Arrkkom får penger med en gang
* Hidden events
* Boolean løsning 