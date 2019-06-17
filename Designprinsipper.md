Notat fra forelesninger om emnet fra NTNU.

Designprinsipper kan benyttes til navigering, organisering av skjerm, lede oppmerksomheten, forenkle datainnput.

## Generelle heuristikker 
– retningslinjene fanger ikke opp spesifikke aspekter ved brukskonteksten. 

Designprinsipper fungerer ofte som ”sjekklister” i designprosessen som kan redusere ressurser (kostnad, tid) og antall iterasjoner i utvikling av nye designløsninger. Generaliserbarhet: Når vi har funnet en god regel, ønsker vi at andre skal bruke den.

# [Don Normans](https://en.wikipedia.org/wiki/Don_Norman) prinsipper

## 1. Visibility: "Kan jeg se det?"
Gjør det lettere for brukeren å oversette mål til aksjoner og å se tilstand. Jo mer synlig funksjonaliteten er, desto mer sannsynlig er det at brukerne forstår hva de kan gjøre.  Funksjoner ute av syne er vanskeligere å finne og skjønne hvordan skal brukes.

## 2. Affordance:  "Hvordan kan jeg bruke det?"
Refererer til hvilken handling en gjenstand signaliserer. Ting ”inviterer” til visse handlinger. Eksempel: Stolen sier: ”Sitt på meg”.

* Real affordance: hva kan en aktør faktisk gjøre
Ofte åpenbart hva vi kan gjøre med dem, og krever ikke læring. F.eks at fysiske gjenstander kan gripes

* Perceived affordance: hva oppfatter en aktør at han kan gjøre
Grafiske grensesnitt har ikke “real affordance”, de er virtuelle. I GUI design er det hva brukeren oppfatter av mulige aksjoner som er viktig. F.eks:  Er dette en knapp?

* False affordance (feller): Usammenheng melom invitasjon og funksjon
Ikke sammenheng mellom handlingene objektet inviterer til og faktisk funksjon. f.eks ”Dører” som bare er dekor, labels som ser ut som knapper

## 3. Constraints: "Hvorfor kan jeg ikke gjøre sånn?"
Signaliserer begrensninger i forhold til handlinger. Altså hva som ikke lar seg gjøre med et produkt. F.eks lego-klosser kan bare settes sammen på visse måter, og knapper som er ”grået ut” og ikke kan trykkes på.

* Fysiske begrensninger: Kroppen og gjenstandens anatomi
* Kulturelle begrensninger: Konvensjoner som læres.
* Logiske begrensninger: Resonering
* Kontrollelementers plassering og hva de styrer eller styres av.

## 4. Feedback : "Hva skjer nå?"
Informasjon til brukeren om at en handling har blitt utførte og hvilken tilstand systemet har. Gyldige handlinger skal alltid gi feedback. Eksempel: Når du trykker en knapp, forandres rammen, når du du knepper en jakke, sier det ”knepp”. Affordance gir informasjon om handlinger som kan gjøres, mens feedback fullfører dette med hva som hendte. Eksempel: Det ser ut som en knapp og det oppfører seg som en knapp.

* Visuell tilbakemelding: Musepeker, progress-bar, knapp som trykkes ned.
* Auditiv tilbakemelding: Knappe-knepp, feil-beep, varsel ved mottat SMS.
* Taktil tilbakemelding: Varierende motstand, vibrasjon.

## 5. Mapping: "Hva fører til hva?"
Overføring - sammenhengen mellom kontrollelementer (layout og interaksjon) og deres effekt i ”verden”. At ting har direkte overførbart layout i forhold til hvordan det fysisk opptrer. Eksempel: Bilratt  Drei mot venstre bilen svinger mot venstre.  Drei mot høyre bilen svinger mot høyre.

* Natural mapping: Layout på kontroll tilsvarer layout på apparat, Sammenheng mellom interaksjon og effekt

## 6. Consistency : "Har jeg ikke sett dette før?"
Elementer som ser like ut bør ha samme funksjon. Oppførsel bør være konsistent mht en bestemt oppgave. Dette hjelper brukeren til å bruke tidligere erfaringer med lignende produkter og gjør det enklere å lære. Inkonsistenser gir forvirring da brukere må huske unntak. Eksempel: Konsistens mht konvensjoner  (operativsystemer, kontrollelementer)

# [Jacob Nielsen](https://no.wikipedia.org/wiki/Jakob_Nielsen)’s 10 brukbarhets-heuristikker

## 1. Visibility of system status
Systemet skal alltid vise brukeren hva som foregår i maskinen, gjennom relevant tilbakemelding innen rimelig tid.

## 2. Match between system and the real world
Bruk begreper, ord og framstillingsmåte (metaforer) som brukeren forstår. Eksempel:: itunes: Bibliotek med forskjellig medieinnhold og Buttikk for kjøpe innhold

## 3. User control and freedom
La brukeren ha kontroll og implementer angre-mulighet på alle nivåer.

## 4. Consistency and standards
Sammenheng i grensesnittet, begrep bør alltid bety det samme. Følg retningslinjene for den plattformen du bruker (Windows, OS X, Android, IOS) og style guides (f.eks. iOS)

## 5. Error prevention
Lag systemet slik at minst mulig feil er mulig, for eksempel ved å støtte fleksible løsninger. Eksempel: ikke avhengig av rekkefølge.

## 6. Recognition rather than recall
Brukere bør ikke måtte huske tilbake fra tidligere fra en plass til neste. Tilgjengelig og lettfinnbare forklaringer der det passer seg.
* Recall: Kommandoer, hurtigtaster, Menyer: Huske hvilken meny man skal velge, og hvilke valg man skal gjøre videre
* Endre referanseformat: Hvordan huske hvordan man endrer på ”setting”? Logisk oppbygning av menyene og Brukertesting

## 7. Flexibility and efficiency of use
Shortcuts of autocompletes o.l gjør det lettere for erfarne brukere, men er usynlige for de uerfarne brukerene. Forenkler ofte brukte handlinger.

## 8. Aesthetic and minimalist design
 Alt som ikke tjener en hensikt skal vekk! Presentere kun data som er nødvendig

## 9. Error recovery
Hjelp brukeren unngå feil, og hjelp brukeren håndtere feil. Error recovery. Unngå kodetekst i hjelpevinduer, det forvirrer brukere. Enkelt språk, lettvint løsning er best.

## 10. Help and documentation
Lag et godt men enkelt hjelpesystem. Hurtigreferanse, brukermanual.

