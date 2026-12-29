# CAP-05 — Comunicare cu clienții și email automat

[← Matricea generală](README.md) · [Etapele de dezvoltare](ROADMAP.md) · [Reguli de colaborare](COLABORARE.md)

**Prioritate:** Critică

**Maturitate orientativă:** 50% — parțial implementat

**Evaluare:** 29 decembrie 2026 · plan propus, nu acceptanță contractuală.

## Obiectiv

Cereri de ofertă fiabile pentru ambele segmente și notificări automate, fără pierderea solicitărilor sau confuzie privind starea lor.

## Lucrări realizate sau demonstrate

- [x] Există formularul simplu de cerere și salvarea persistentă a solicitărilor în mediul de test.
- [x] Există capturarea locală a notificărilor; livrarea printr-un furnizor real nu este încă confirmată.

Bifarea în această secțiune atestă existența lucrării în limitele descrise, nu lansarea în producție sau aprobarea comercială.

## Livrabile rămase

- [ ] Activarea primirii cererilor Individual și Corporate de către echipa comercială, cu rutare pe piață.
- [ ] Emailuri tranzacționale: înregistrare, activare, recuperare acces, confirmarea cererii, ofertă disponibilă și acceptare.
- [ ] Notificări de comandă, stadii confirmate, livrare, montaj și răspunsuri la suport, pe măsură ce modulele sunt disponibile.
- [ ] Șabloane de email în română și engleză, coadă fiabilă de trimitere, reîncercări, evidență și gestionarea mesajelor respinse.
- [ ] Configurarea domeniului de email și autentificarea expeditorului (SPF, DKIM, DMARC); separarea mesajelor tranzacționale de marketing.

## Întrebări pentru confirmarea managementului și proprietarului

Bifați după confirmarea unei decizii; consemnați răspunsul public doar dacă poate fi comunicat public. Opțiunile, refuzurile și detaliile confidențiale se clarifică separat.

- [ ] Confirmați emailul automat ca cerință pentru lansarea canalului real de ofertare?
- [ ] Ce notificări sunt obligatorii la lansare și care pot urma ulterior?
- [ ] Cine preia cererile pentru fiecare piață și segment? (Contactele se confirmă privat.)
- [ ] Există un serviciu de email al companiei care poate fi folosit sau trebuie selectat unul nou?
- [ ] Confirmați utilizarea cabinetului pentru documente sensibile, în locul atașamentelor neprotejate?

## Criteriu de finalizare

O cerere acceptată se păstrează chiar dacă emailul eșuează. Notificările corecte ajung la destinatarii autorizați, iar erorile sunt vizibile responsabilului; reîncercările nu generează solicitări sau mesaje necontrolate.

## Resurse pentru evaluare

Consultați [indexul resurselor — CAP-05](RESURSE.md#cap-05). Consultați [documentele și materialele capitolului](resurse/CAP-05.md). Aprobarea pentru publicare rămâne distinctă de includerea în Git local.

## Capitole conexe

[CAP-04](CAP-04.md) · [CAP-06](CAP-06.md) · [CAP-10](CAP-10.md) · [CAP-11](CAP-11.md) · [CAP-12](CAP-12.md)
