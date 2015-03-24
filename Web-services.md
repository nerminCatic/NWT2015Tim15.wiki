Za registraciju:
URI: localhost:3000/users/register
Metoda: POST
Ulaz: Mogu biti uneseni svi parametri koji opisuju usera, obavezni su ime, prezime, password. 
Opis: ovaj servis postavlja rolu usera na “gost” kao defaultnu vrijednost te status usera postavlja na “W” što znači Waiting for approval te kreira usera sa unesenim podacima. 

Za kreiranje usera: 
URI: localhost:3000/users
Metoda: POST
Ulaz: Mogu biti uneseni svi parametri koji opisuju usera, obavezni su ime, prezime, password. 
Opis: Servis kreira novog usera. 

Za pregled usera:
URI: localhost:3000/users/id
Metoda: GET
Ulaz: -
Opis: Servis vraća podatke o useru sa datim id-em.

Za update usera: 
URI: localhost:3000/users/id 
Metoda: PUT
Ulaz: bilo koji parametri mogu biti proslijeđeni
Opis: Servis updateuje informacije o useru, updateuju se oni Ulaz koji se proslijede. 

Za brisanje usera:
URI: localhost:3000/users/id
Metoda: DELETE
Ulaz: idi ili email
Opis: Servis briše usera koji ima podatak id ili email (oba su jedinstveni identifikatori usera)

Za update statusa usera:
URI: localhost:3000/users/id
Metoda: PUT
Ulaz: status usera
Opis: Servis updateuje status usera u različitim situacijama, naprimjer kada se user registruje na sistem, njegov status po defaultu je Waiting, ali kada se njegova registracija potvrdi, on se mijenja u Active ili Declined. 

Za update role usera:
URI: localhost:3000/users/id
Metoda: PUT
Ulaz: -
Opis: Po defaultu, rola usera se stavlja na “gost”, update role omogućava promjeniti tu rolu na neku drugu vrijednost kao što je “doktor” i slično. 

Za kreiranje role:
URI: localhost:3000/roles
Metoda: POST
Ulaz: svi parametri vezani za rolu mogu biti uneseni, obavezni su ime i opis. 
Opis: Servis kreira novu rolu sa podacima koji su uneseni.

Za pregled role:
URI:localhost:3000/roles/id
Metoda: GET
Ulaz: -
Opis: Servis omogućava pregled tražene role.

Za update role:
URI: localhost:3000/roles/id
Metoda: PUT
Ulaz: bilo koji parametar može biti proslijeđen i zavisno od proslijeđenog parametra update-uje se rola. 

Za brisanje role:
URI: localhost:3000/roles/id
Metoda: DELETE
Ulaz: -
Opis: Za proslijeđeni id se briše rola. 

Za kreiranje kategorije:
URI: localhost:3000/categories
Metoda: POST
Ulaz: svi parametri mogu biti uneseni

Za pregled kategorije:
URI: localhost:3000/categories/id
Metoda: GET
Ulaz: -
Opis: Servis omogućava pregled tražene kategorije:

Za update kategorije:
URI: localhost:3000/categories/id
Metoda PUT
Ulaz: bilo koji parametar može biti proslijeđen i zavisno od toga koji je parametar naveden updateuje se kategorija. 

Za brisanje kategorije:
URI: localhost:3000/categories/id
Metoda: DELETE 
Ulaz: -
Opis: Za proslijeđeni parametar se briše kategorija.

Za pregled svih kategorija:
URI: localhost:3000/categories
Metoda: GET
Ulaz: -
Opis: Servis vraća listu svih kategorija koje postoje u bazi podataka. 

Za kreiranje pitanja:
URI: localhost:3000/questions
Metoda: POST
Ulaz: Mogu biti uneseni svi parametri. 
Opis: Servis kreira pitanje. 

Za pregled pitanja:
URI: localhost:3000/questions/id
Metoda: GET
Ulaz: -
Opis: Servis omogućava pregled pitanja sa datim id-em. 

Za update pitanja:
URI: localhost:3000/questions/id
Metoda: PUT
Ulaz: bilo koji parametar
Opis: Servis update-uje pitanje na osnovu parametara koji su proslijeđeni. 

Za pregled svih pitanja po kategoriji:
URI: localhost:3000/questions?category_id=x
Metoda: GET
Ulaz: -
Opis: Servis vraća listu pitanja koji pripadaju kategoriji sa proslijeđenim id-em.

Za brisanje pitanja:
URI: localhost:3000/questions/id
Metoda: DELETE
Ulaz: -
Opis: Servis briše pitanje sa proslijeđenim id-em, ali prije toga briše sve komentare koji se odnose na to pitanje. 

Za kreiranje komentara:
URI: localhost:3000/questions/id/comments
Metoda: POST
Ulaz: svi parametri mogu biti uneseni, kreira se komentar vezan za pitanje

Za pregled komentara:
URI: localhost:3000/questions/id/comments/id
Metoda: GET
Ulaz: -
Opis: Servis omogućava pregled traženog komentara odredjenog pitanja

Za pregled svih komentara vezanih za pitanje:
URI: localhost:3000/questions/id/comments
Metoda: GET
Ulaz: id pitanja
Opis: Servis vraća listu komentara koji pripadaju pitanju sa proslijeđenim id-em.

Za brisanje komentara:
URI: localhost:3000/questions/id/comments/id
Metoda: DELETE 
Ulaz: 
Opis: Za proslijeđeni parametar se briše komentar.

Za kreiranje feedbacka:
URI: localhost:3000/feedbacks
Metoda: POST
Ulaz: svi parametri mogu biti uneseni mogu biti uneseni
Opis: Servis kreira novi feedback

Za pregled svih feedbacka:
URI: localhost:3000/feedbacks
Metoda: GET
Ulaz: - 
Opis: Servis omogućava pregled svih feedbacka 

Za kreiranje rezervacije:
URI: localhost:3000/reservations
Metoda: POST
Ulaz: svi parametri mogu biti uneseni
Opis: Servis kreira rezervaciju, i po defaultu, stavlja user_pacienta na logged_user-a, status na “”W” i receive_date na datum kreiranja. 

Za update rezervacije:
URI:localhost:3000/reservations/id
Metoda: PUT
Ulaz: svi parametri mogu biti uneseni
Opis: Servis radi update za rezervaciju po proslijeđenom parametru. 

Za potvrđivanje rezervacije:
URI: localhost:3000/reservations/id/confirm
Metoda: PUT
Ulaz: user_doctor, user_receive
Opis: Servis radi update rezervacije i unosi user_doctor-a i user_receiva, postavlja status na “A” te confirmdate na datum kada je potvrđena rezervacija. 

Za odbijanje rezervacije:
URI: localhost:3000/reservations/id/decline
Metoda PUT:
Ulaz: -
Opis: Servis radi update rezervacije i postavlja joj status na “D” 

Za brisanje rezervacije:
UR: localhost:3000/reservations/id
Metoda: DELETE
Ulaz: -
Opis: Servis radi brisanje rezervacije sa proslijeđenim id-em.

Za pregled termina po statusu:
URI: localhost:3000/reservations?status=x
Metoda. GET
Ulaz: -
Opis: Servis vraća sve rezervacije sa tim statusom. 
Za pregled termina po doktoru:
URI:localhost:3000/reservations?user_doctor_id=x
Metoda:GET
Ulaz: -
Opis: Servis vraća sve rezervacije vezane za doktora čiji id se proslijeđuje. 

Za update doktora:
URI: localhost:3000/reservations
Metoda: PUT
Ulaz: user_doctor_id
Opis: Servis vrši update doktora.

Za update appointmenta rezervacije:
URI: localhost:3000/reservations
Metoda: PUT
Ulaz: appointment
Opis: Servis vrši update appointmenta rezervacije. 

Za update statusa rezervacije: 
URI: localhost:3000/reservations
Metoda: PUT
Ulaz: status
Opis: Servis vrši update statusa rezervacije. 
