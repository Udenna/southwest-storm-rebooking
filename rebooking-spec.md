# Denver Storm Rebooking Spec

Based on the Storm Travel Waiver Fare Rules Bulletin (Denver, issued 15 November 2026), INT-ROSALIND-01, and the minutes readout from storm_rebooking_call_logs.csv (CL-001 to CL-060)

## Purpose and scope

This spec defines how an agent rebooks a customer whose flight was cancelled by the Denver snowstorm. It covers what the agent must confirm before booking, how the waiver is checked, how a party that doesn't fit on one flight is seated, and what gets documented.

It applies to bookings whose original flight was cancelled between 15 and 18 November 2026 at an affected station (Bulletin 1.1, 1.2). Rebooked travel must depart between 18 and 23 November 2026 (Bulletin 2.1).

Data sources are cancelled_bookings_denver_storm.csv (waiver_eligible, fare_class, fare_paid_usd, earliest_acceptable_departure) and flight_seat_availability.csv (flight_status, departure_datetime, fare_class_open).

## Decisions

| # | Decision | What it replaces | Why |
|---|---|---|---|
| D1 | The tool shows the matched waiver clause and travel-date check. The agent confirms it without re-reading the bulletin. | The agent re-reads the waiver page on every Anytime and Business Select call (INT-ROSALIND-01 [00:06:42]). | The waiver check averages 3.0 min per call, and 4.6 min on ineligible bookings. |
| D2 | When a party won't fit on one flight, the tool shows the earliest split and the earliest all-together option side by side. The customer picks. | The agent pages through flights one at a time and works out a split by hand (INT-ROSALIND-01 [00:16:36]). | Customers turn down either option: CL-052 refused to split, and the family in INT-ROSALIND-01 [00:12:52] refused to wait for the next morning. |
| D3 | Customer consent approves a split. A lead is needed only when other passengers' seats would have to move. | The agent puts the customer on hold to message a lead (INT-ROSALIND-01 [00:13:43]). | Split calls average 8.8 min of hold, against 2.9 min on all other calls. |

## What the agent must confirm before booking

The agent can't confirm a rebooking until every item below is checked. The tool shows each item on one screen and displays it as confirmed or not.

1. **Party.** Every passenger on the cancelled booking is placed on a new flight, or the customer has declined travel for that passenger.
2. **Route.** The new itinerary keeps the original origin and destination (Bulletin 2.2). Requests for an alternate airport go to Revenue Management (Bulletin 2.5).
3. **Flight is usable.** flight_status is scheduled or delayed, not cancelled (Bulletin 2.3). Delayed flights are labelled so the agent can mention it to the customer.
4. **Not too early.** departure_datetime is at or after earliest_acceptable_departure (Bulletin 2.4). The tool doesn't show earlier flights at all.
5. **Travel window.** Departure falls between 18 and 23 November 2026 (Bulletin 2.1). Anything outside goes to Revenue Management (Bulletin 2.5).
6. **Onward connection.** If the itinerary has a second leg, the new flight arrives in time for it (INT-ROSALIND-01 [00:00:20]).
7. **Waiver outcome.** The agent confirms the clause the tool matched (see Waiver check below).
8. **Customer acceptance.** The customer verbally accepts the new flight or flights. For a split, they also accept which passengers travel on which flight.

## Flight search

The tool searches every flight on the route that passes checks 2 to 5, then sorts them by departure time. For each flight it shows the open seats, whether the whole party can sit together, and fare_class_open. This replaces paging through one flight at a time on the seat screen (INT-ROSALIND-01 [00:01:09]).

Baseline: finding a flight averages 5.4 min, 37.5% of handle time. It rises to 6.8 to 8.6 min for parties of three or more.

## Waiver check

The tool reads waiver_eligible from the cancelled booking and places it on the same screen as the flight search. Agents don't re-assess eligibility; the flag is the decision (Bulletin 1.3, 1.4).

**waiver_eligible = true.** The tool shows clauses 3.1 to 3.4 in plain words: no fare difference either way, the original fare carries over, the customer keeps their fare class benefits, and no change fees apply. The agent confirms and quotes "no fare difference." This is the same for every fare class.

**waiver_eligible = false.** The tool shows the Section 4 row for the booking's fare_class and works out the fare difference against fare_class_open on the chosen flight. The agent quotes the difference. Loyalty tier doesn't change the result (Bulletin 4.2).

**Customer disputes the outcome.** The agent escalates to a supervisor. The tool doesn't offer exceptions to the bulletin.

## Seating a party that won't fit on one flight

When no flight passing the search checks has enough seats together for the whole party, the tool shows two options side by side.

**Option A: Earliest split.** The largest possible group sits together on the earliest usable flight. The remaining passengers go on the next usable flight with seats. Every flight used meets Section 2 (Bulletin 3.5).

**Option B: Earliest all together.** The first usable flight with enough seats together for the whole party.

For each option the tool shows departure times, who sits together, and how long the split lasts. The agent reads both options to the customer, and the customer picks one.

Rules for a split:

- Each passenger keeps the full waiver fare treatment. No fare penalty, change fee or fare difference applies because the party is split (Bulletin 3.5).
- A child is never booked on a flight without an adult from the same party.
- Customer consent is enough. A lead is needed only when the customer asks to move other passengers' seats to keep the party together. In that case the agent places a seat hold while the lead checks with the gate.
- Each part of the split gets its own booking, and every booking links to all the others.

Baseline: the 6 split-party calls average 22.4 min total, 7.6 min reseating, 8.8 min hold and 20.7 screen switches.

## Confirm and document

On confirmation the tool sends the customer notification and fills in the booking note from the data already on screen: old flight, new flight, rebooking time, waiver used or not, and any promises made, such as a hotel voucher (INT-ROSALIND-01 [00:03:45]). The agent adds only what the tool can't know.

- **Waiver bookings.** The tool adds the line STORM WAIVER DEN NOV26 followed by the original confirmation number (Bulletin 3.6).
- **Non-covered bookings.** That line is not added (Bulletin 4.4).
- **Split parties.** The waiver line and original confirmation number go on every rebooked flight (Bulletin 3.6). Each note also records the split, its reason, who approved it, and the other booking numbers, filled in automatically so the links can't be mistyped (INT-ROSALIND-01 [00:14:34]).

Baseline: documenting averages 1.8 min. Notes-tool failures pushed three calls to 4.9 to 5.9 min (CL-008, CL-020, CL-037).

## Measures

These baselines come from the 55 clean calls in the minutes readout. Re-measure them with the same step timers after launch.

| Measure | Baseline |
|---|---|
| Find open flights | 5.4 min |
| Check waiver rules (eligible / ineligible) | 2.6 / 4.6 min |
| Reseat party (split-party calls) | 7.6 min |
| Hold time (split-party calls) | 8.8 min |
| Screens switched per call | 11.1 |
| Total handle time | 14.4 min |

## Open questions

- **Passenger ages.** Neither data file has an age field, so the child rule in the split options can't be enforced yet. Which source should provide it?
- **Connections.** The listed fields don't include onward legs or connection times. Where does check 6 get its data?
- **Seat holds.** Can the tool hold seats while a lead checks with the gate, and for how long?
- **Bulletin changes.** Who updates the clause mapping if Revenue Management reissues or extends the waiver past 23 November?
