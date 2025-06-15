# User-Stories & Funktionsumfang

Wir haben alle Anforderungen in **User-Stories** (im *Als …, möchte ich …, damit …*-Format) erfasst und in **Epics** bzw. **Unter-Stories** gegliedert. Sie dienen als Grundlage für Sprint-Planung, Tests und Release-Notizen.

---

## Epic 1 · Hotel-Suche & -Filter

| ID  | User-Story (Wir-Form) | Akzeptanzkriterien* |
|-----|-----------------------|---------------------|
| 1.0 | Als Gast wollen wir verfügbare Hotels durchsuchen, damit wir eines auswählen können, das unseren Wünschen entspricht. | 🔸 Erfolgreicher Aufruf `get_hotels_filtered()` liefert nur Hotels mit freien Zimmern.<br>🔸 Ergebnis ist sortier- und paginierbar. |
| 1.1 | Wir wollen Hotels nach **Stadt** filtern. | Eingabe *city* zeigt nur Hotels in dieser Stadt. |
| 1.2 | Wir wollen Hotels nach **Sternebewertung** (min. *X* Sterne) filtern. | Eingabe *min_stars* blendet alle Hotels darunter aus. |
| 1.3 | Wir wollen nur Hotels anzeigen, die genügend **Gästekapazität** haben. | Eingabe *min_guests* → Hotels, deren RoomTypes `max_guests ≥ min_guests`. |
| 1.4 | Wir wollen nur Hotels sehen, die im gewählten **Zeitraum** freie Zimmer haben. | Overlap-Logik (Check-in/-out) muss in SQL greifen. |
| 1.5 | Wir wollen **Kombinationen** dieser Filter nutzen. | Alle Parameter gleichzeitig → UND-Verknüpfung. |
| 1.6 | Wir wollen je Hotel **Name, Adresse, Sterne** sehen. | API gibt diese Felder in DTO zurück. |

\*Akzeptanzkriterien sind verkürzt; komplette Liste liegt in den Notebook-Cells.

---

## Epic 2 · Zimmerdetails & Verfügbarkeit

| ID  | User-Story | Kernpunkte |
|-----|------------|-----------|
| 2.0 | Wir wollen Details zu **Zimmertypen** (Preis & Ausstattung) sehen, um fundiert zu entscheiden. | RoomManager liefert: Zimmernr, Typ, Beschreibung, Facilities, Preis pro Nacht, Gesamtpreis. |
| 2.1 | Wir wollen nur **verfügbare Zimmer** sehen, wenn wir ein Datum gewählt haben. | Query filtert auf Basis Booking-Overlap. |

---

## Epic 3 · Hotel-Stammdaten (Admin)

| ID  | User-Story | Kernpunkte |
|-----|------------|-----------|
| 3.1 | Wir wollen neue Hotels anlegen. | HotelManager `create_hotel()` validiert Sterne 1-5. |
| 3.2 | Wir wollen Hotels löschen. | “ON DELETE CASCADE” entfernt abhängige Zimmer. |
| 3.3 | Wir wollen Hotelinfos aktualisieren (Name, Sterne …). | Partial-Update mit PUT/PATCH Endpunkt. |

---

## Epic 4 · Buchung

| ID | User-Story | Kernpunkte |
|----|------------|-----------|
| 4.0 | Wir wollen ein Zimmer in einem Hotel **buchen**, um unseren Urlaub zu planen. | BookingManager legt Buchung + Rechnung atomar an. |
| 4.1 | Wir wollen nach dem Aufenthalt eine **Rechnung** erhalten. | InvoiceManager erzeugt PDF/HTML stub. |
| 4.2 | Wir wollen Buchungen **stornieren**, falls wir nicht reisen können. | Storno setzt `is_cancelled = 1` und Rechnung auf 0. |

---

## Epic 5 · Preis-Management

| ID | User-Story | Kernpunkte |
|----|------------|-----------|
| 5.0 | Wir wollen **dynamische Preise** (Hoch-/Nebensaison). | Utility `apply_seasonal_price()` ± 20 %/-15 %. |

---

## Epic 6 · Administration & Reporting

| ID | User-Story | Kernpunkte |
|----|------------|-----------|
| 6.0 | Wir (Admin) wollen **alle Buchungen** aller Hotels sehen. | BookingManager `get_all_bookings()` |
| 6.1 | Wir wollen Zimmer mit ihrer **Ausstattung** listen. | RoomManager `get_all_rooms_with_facilities()` |
| 6.2 | Wir wollen sämtliche **Stammdaten** (RoomTypes, Facilities …) verwalten. | CRUD-Endpoints für jede Entität. |
| 6.3 | Wir wollen **Buchungen bearbeiten** (Tel-Nr. nachtragen …). | Partial Update auf Booking. |
| 6.4 | Gäste wollen ihre **Buchungshistorie** einsehen. | Endpoint `/api/bookings?guest_id=…`. |
| 6.5 | Wir wollen **Belegungsraten** pro Zimmertyp auswerten. | View `room_occupancy_stats` + Chart im Admin-Dashboard. |

---

## Priorisierung (MoSCoW)

| Must | Should | Could | Won’t (v1) |
|------|--------|-------|-----------|
| Hotel-Suche (1.0-1.4) | Preis-Dynamik (5.0) | Review-Durchschnitt (ERM To-Do) | Loyalty-Programm |
| Zimmerdetails (2.0) | Admin Buchungs-Übersicht (6.0) | Preis-Historie Tabelle | OTA-Channel-Manager |
| Buchen + Rechnung (4.0-4.1) | Zimmer & Facilities-Liste (6.1) | ML-Preisoptimierung | Voice-Assistant |
| Storno (4.2) | Stammdaten-CRUD (6.2) |  |  |

---

## Traceability-Matrix (Story → Modul)

| Story | Manager-Klasse(n) | DAL-Klasse(n) |
|-------|-------------------|---------------|
| 1.x   | `HotelManager`, `RoomManager` | `Hotel_DAL`, `Room_DAL` |
| 2.x   | `RoomManager` | `Room_DAL`, `RoomType_DAL`, `Facilities_DAL` |
| 3.x   | `HotelManager` | `Hotel_DAL` |
| 4.x   | `BookingManager`, `InvoiceManager` | `Booking_DAL`, `Invoice_DAL` |
| 5.0   | `RoomManager`, `BookingManager` | – (Preisfunktion Utility) |
| 6.x   | Diverse Manager | Entsprechende DALs |

---

### Naechste Schritte

1. **Akzeptanzkriterien verfeinern**: Jede Story bekommt klare „Given-When-Then“-Szenarien fuers Testing.  
2. **Sprint-Backlog**: Wir ordnen die *Must-Have* Stories in Sprint 1-3 ein.  
3. **Burndown-Chart**: Optional GitHub-Projects aktivieren.

Wenn ihr weitere Details (z. B. vollständige Gherkin-Cases oder eine Release-Roadmap) benötigt, sagt einfach Bescheid – wir ergänzen die Doku Schritt für Schritt.
