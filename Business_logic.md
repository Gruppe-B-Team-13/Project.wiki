# Geschaeftslogik-Schicht (Manager)

In unserer **Manager-Ebene** kapseln wir alle Regeln, die ueber reinen Datenzugriff hinausgehen: Validierung, Preiskalkulation, saisonale Aufschlaege, Kaskadenaktionen (z. B. Buchung → Rechnung) und zusaetzliche Komfortmethoden fuers UI. Jede Manager-Klasse nutzt genau die DALs, die sie braucht, und bleibt ansonsten entkoppelt.

---

## 1. Gemeinsame Prinzipien

| Leitidee | Umsetzung |
|----------|-----------|
| **Separation of Concerns** | DAL fuer Persistenz, Manager fuer Logik – so trennen wir Abhaengigkeiten sauber. |
| **Input-Validierung** | Jedes Public-API prueft Typen, Null-Werte und Plausibilitaet (z. B. Check-in < Check-out). |
| **Preis-Strategie** | Einheitliche Hilfsfunktion `apply_seasonal_price()` erhoeht in der Hochsaison um **20 %**, senkt in der Nebensaison um **15 %**. |
| **Transparente Fehler** | Ungueltige Aufrufe loesen **ValueError** oder **PermissionError** aus, damit GUI und API klar reagieren koennen. |
| **Kaskadenaktionen** | Storno oder Neuanlage in einem Manager koordiniert automatisch abhängige DAL-Aufrufe (z. B. Booking → Invoice). |

---

## 2. Manager im Detail

### `AddressManager`
* Verhindert Duplikate: `create_address()` ruft erst `find_address()`, gibt bei Treffer das Original zurueck. :contentReference[oaicite:0]{index=0}  
* Adresse bleibt reines Value-Objekt, daher keine Update-Methoden – Änderungen laufen uebers Neu-Anlegen.

---

### `BookingManager`
* **Preislogik:** Berechnet Naechte + saisonalen Faktor vor dem Insert. :contentReference[oaicite:1]{index=1}  
* **Storno-Kaskade:** `cancel_booking_and_invoice()` setzt sowohl `Booking.is_cancelled` **und** den Rechnungsbetrag per `Invoice_DAL` auf Null.  
* **Gastsicht-Methoden:** Weitere Methoden erlauben Self-Service-Updates, pruefen aber die Zugehoerigkeit (`booking.guest_id == guest_id`).  
* **Verbesserungspotential:** Mehrfach vorkommende Liste `self.__bookings` ist aktuell nirgends initialisiert – TODO entweder Property entfernen oder Lazy-Laden.

---

### `FacilityManager`
* Schlanke CRUD-Schicht um `Facilities_DAL`. Keine zusaetzliche Logik, da Facilities statisch sind. :contentReference[oaicite:2]{index=2}  

---

### `GuestManager`
* Fuegt Gaeste zusammen, vergibt **Treuepunkte** (`add_points()` / `deduct_points()`). :contentReference[oaicite:3]{index=3}  
* Spiegelt viele Booking-Methoden – wir behalten das bis zur Evaluation, ob wir sie mit `BookingManager` zusammenlegen.  
* Validiert eindeutige E-Mail/Name Kombination vor Insert.  
* **TODO:** Auch hier taucht die nicht definierte Liste `_guests`/`__guests` auf – Code konsolidieren.

---

### `HotelManager`
* Liefert gefilterte Hotels nach Stadt, Sternen, Gaestekapazitaet **und** Zeitraum; wirft ValueErrors bei invaliden Parametern. :contentReference[oaicite:4]{index=4}  
* Leitet Update-, Delete- und Create-Aufrufe direkt an `Hotel_DAL` weiter, behält aber Validierungslogik (min_stars ≥ 1, …).

---

### `InvoiceManager`
* Erstellt Rechnungen mit strikter Typ- und Wertepruefung (Issue-Date, Gesamtbetrag > 0). :contentReference[oaicite:5]{index=5}  
* Bietet Filter nach `invoice_id` **oder** `booking_id`, um auf GUI-Seite gezielt anzuzeigen.

---

### `RoomManager`
* **Preisfaktor** wie im BookingManager, jedoch waehrend der Raumsuche angewandt, damit UI sofort korrekte Preise anzeigt. :contentReference[oaicite:6]{index=6}  
* Zusatz-API `get_all_rooms_with_facilities()` verbindet Zimmer, RoomType und Facilities in einen String-Dump – wird spaeter durch DTO ersetzt.  
* Kann Facilities eines Zimmers im Batch aktualisieren.

---

### `RoomTypeManager`
* Filtert RoomTypes wahlweise ueber Stadt/Hotel-Sterne **oder** Verfuegbarkeit (Datums-Overlap) – so kann das UI pro Hotel nur die guenstigste Kategorie anzeigen. :contentReference[oaicite:7]{index=7}  
* Validiert Check-in < Check-out, bevor Query an DAL geht.  
* CRUD-Operationen mit denselben Not-Null-Pruefungen wie in den anderen Managern.

---

## 3. Beispiel-Flow (Buchen mit Preisaufschlag & Rechnung)

```python
# 1. Passende Zimmer laden
rooms = RoomManager().get_filtered_rooms(
    city="Bern",
    min_stars=3,
    min_guests=2,
    check_in_date=date(2025, 8, 5),
    check_out_date=date(2025, 8, 8)
)

# 2. Gast anlegen oder wiederverwenden
gm = GuestManager()
guest = gm.create_guest(
    "Mara", "Mueller", "mara@example.com", "+41 31 123 45 67", address_id=2
)

# 3. Buchung mit Hochsaison-Aufschlag anlegen
bm = BookingManager()
booking = bm.create_booking(
    check_in_date=date(2025, 8, 5),
    check_out_date=date(2025, 8, 8),
    booking_date=date.today(),
    room_id=rooms[0].room_id,
    guest_id=guest.guest_id
)

# 4. Rechnung erzeugen
im = InvoiceManager()
invoice = im.create_invoice(
    booking=booking,
    issue_date=date.today(),
    total_amount=booking.total_amount
)
