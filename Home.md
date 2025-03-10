# Quiz.Tools
Quiz.Tools je interaktivna web-aplikacija namenjena kreiranju i rešavanju kvizova (testova). 

- Web aplikacija koja korisnicima omogućava kreiranje, izmenu i deljenje kvizova, kao i pregled i ocenjivanje odgovora gostiju
- Gosti mogu da rešavaju kvizove odgovarajući na pitanja
- Postoje 2 tipa pitanja: Popuni odgovor i Izaberi od ponuđenih
- Svako pitanje vredi određen broj poena koje gost može da osvoji

## Upotreba aplikacije (zahtevi)

### Kreiranje, izmena i ocenjivanje - korisnik (user flow)
- Kada se korisnik uloguje, prikazan mu je „dashboard“
- Na njemu je lista kvizova, i dugme „Create Quiz“
- Svaki kviz pored sebe ima link za deljenje i izmenu kviza
- Kreiranje je unos informacija o kvizu i dodavanje pitanja 
- Pitanja mogu da se dodaju, sortiraju i brišu
- Klikom na „Save Quiz“ kviz je sačuvan
- Korisnik može izabrati kviz i izmeniti ga „Edit“ (izgled je isti kao kreiranje)
- Korisnik ima pristup odgovorima gostiju „Results“
- Na „Results“ strani može se videti lista gostiju i ocene
- Klikom na jednog gosta mogu se videti njegovi odgovori
- Na istoj strani gde se gledaju odgovori, mogu se i oceniti

### Rešavanje kviza - gost (guest participant flow)
- Kada gost otvori link kviza unosi svoje ime i svoj broj (indeks) 
- Nakon toga dobija listu pitanja na koja treba da odgovori
- Gost može da popunjava pitanja kako želi
- Nakon popunjavanja gost može da klikne završi kviz „Finish“
- Klikom zatvori kviz „Exit“ gost izlazi iz kviza

## Izabrane tehnologije
- Backend: TypeScript (Express) - Rest API
- Baza Podataka: MongoDB
- Frontend: TypeScript (Next.js - React)
- Verzionisanje i CI-CD: GitHub, Github Actions

## Osnovna Verzija Baze UML

![image](https://github.com/user-attachments/assets/b7d3e959-df2f-4ea4-bc3e-6a89f6b7e724)


### Korisnik? - User

Korisnik je osoba koja može da kreira kvizove
- Korisnik ima ime, email i šifru

### Kviz? - Quiz

- Kviz se sastoji iz imena kviza, opisa kviza i niza pitanja (questions arraz)
- Pitanja mogu da budu dva različita tipa: Upišite odgovor (answer) ili Izaberite jedan od ponuđenih odgovora (choice)

#### Pitanje? - Question

- Pitanje je deo testa i sadrži tekst pitanja, tip, koliko je odgovora