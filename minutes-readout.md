# Denver Storm Rebooking: Minutes Readout

Sources: storm_rebooking_call_logs.csv (CL-001 to CL-060) and INT-ROSALIND-01, recorded 17 November 2026

## Rows left out of the averages

| Call | Reason |
|---|---|
| CL-022 | Blank step cell: Check Waiver Rules is empty (agent forgot to start the fare-rule timer) |
| CL-041 | Blank step cell: Document Booking is empty (agent was pulled to the next call before stopping the timer) |
| CL-038 | Steps don't add up: the five steps sum to 13.9 min against a 16.9 min total handle time, a 3.0 min gap (seat screen session dropped mid-search) |
| CL-029 | Abandoned with partial step minutes: Confirm And Notify and Document Booking are empty |
| CL-055 | Abandoned with partial step minutes: Confirm And Notify and Document Booking are empty |

The averages below use the remaining 55 calls. On every one of them the five steps add up exactly to the total handle time, so hold time sits inside the steps rather than on top of them.

## Minutes breakdown (55 calls)

| Step | Avg minutes | Median | Range | Share of handle time |
|---|---|---|---|---|
| Find open flights | 5.41 | 5.2 | 3.2 to 8.6 | 37.5% |
| Check waiver rules | 3.03 | 2.8 | 1.6 to 5.4 | 21.1% |
| Reseat party | 2.18 | 1.8 | 0.0 to 8.4 | 15.1% |
| Confirm and notify | 1.97 | 1.9 | 1.4 to 2.9 | 13.7% |
| Document booking | 1.80 | 1.4 | 0.9 to 5.9 | 12.5% |
| **Total handle time** | **14.40** | | 7.1 to 25.1 | 100% |

Average hold time is 3.52 min and average screens switched is 11.1 per call.

## Readout

### Find open flights

This is the biggest step at 5.41 min, more than a third of every call. It grows with party size: 4.6 min for solo travellers, 5.4 for pairs, and 6.8 to 8.6 for parties of three or more.

Rosalind says this is where she loses most of her time (INT-ROSALIND-01 [00:02:06]), and the timers agree. Her screen count also holds up. She counted eleven switches on a simple two-person call (INT-ROSALIND-01 [00:02:35], [00:03:27]), and two-person calls in the log average 11.2.

**Disagreement:** she estimates six or seven minutes on a normal call (INT-ROSALIND-01 [00:02:06]). The log average is 5.4, the median 5.2, and her own logged calls average 5.3. Only parties of three or more reach six to seven minutes.

### Check waiver rules

This step averages 3.03 min, but the waiver_eligible flag splits it in two: 2.6 min on the 43 eligible calls and 4.6 min on the 12 ineligible ones. Ineligible calls carry the pricing walk-through and lead questions she describes (INT-ROSALIND-01 [00:07:05]). Two of the three supervisor escalations (CL-013, CL-042) were ineligible fare disputes.

**Disagreements:**

- She puts a Wanna Get Away waiver check at about thirty seconds (INT-ROSALIND-01 [00:05:44]). The log has no fare class column, but no call in it took less than 1.6 min on this step.
- She says the check runs three to four minutes on the first calls of a shift (INT-ROSALIND-01 [00:07:57]). Eligible calls starting before 07:00 averaged 2.6 min, the same as later calls. The timers show no early-shift penalty.
- Her two-minute estimate for Anytime and Business Select (INT-ROSALIND-01 [00:07:57]) is close to the 2.6 min eligible average, but it can't be confirmed without fare class in the log.

### Reseat party

The 2.18 min average hides a wide spread: 0.05 min for solo travellers, 2.3 for pairs, and 6.1 to 8.4 for parties of three or more. The six split-party calls average 7.6 min reseating, 8.8 min hold, 20.7 screens and 22.4 min total, against 1.5 min reseating, 2.9 min hold, 10.0 screens and 13.4 min total for all other calls.

**Disagreements:**

- She recalls her split-party call running thirty-five to forty minutes (INT-ROSALIND-01 [00:15:16]). Split-party calls in the log run 20.7 to 25.1 min, and the longest call in the whole set is 25.1 (CL-032, party of six).
- She says one split call equals three or four normal calls (INT-ROSALIND-01 [00:15:53]). The log puts it at about 1.7 normal calls. Her point about leads being tied up still stands: hold time on split calls is three times higher. The queue effect she describes isn't captured in the log.
- She describes three or four minutes typing the two linked notes (INT-ROSALIND-01 [00:14:34]). Document booking on split-party calls averages 1.85 min, with a maximum of 2.1.
- She describes twenty minutes of paging and messaging to work out a split (INT-ROSALIND-01 [00:16:36]). Find plus reseat on split calls averages 15.1 min.
- The family of four on DEN-PHX with only three adjacent seats on the evening flight (INT-ROSALIND-01 [00:12:15]) closely matches CL-004. That call is logged on 15 November under Miriam Vandersloot at 21.4 min, and Rosalind has no split-party call on 16 November in the logs. Worth confirming with Devin Bartosz whether her call is missing from the 60 or is a different call.

### Bottom line

Rosalind points at the right steps: finding flights, ineligible waiver checks and splitting large parties. Her minute figures run high, most of all on split parties. Use the timers to size the opportunity and her interview to explain where the time goes.

## Key prompt and change note

**Key prompt:** Leave out CL-022 and CL-041 (blank step cell), CL-038 (steps don't add up to total handle time), and CL-029 and CL-055 (abandoned with partial step minutes), and list each with its reason. Build a table of average agent minutes for the five steps. Then write a one-page readout on find open flights, check waiver rules and reseat party, citing Rosalind as INT-ROSALIND-01 plus timestamp and flagging where her estimates disagree with the call log timers.

**What was checked:**

- Each excluded row was confirmed against its stated reason. CL-022 is missing Check Waiver Rules, CL-041 is missing Document Booking, CL-038's steps sum to 13.9 min against a 16.9 min total, and CL-029 and CL-055 are abandoned with Confirm And Notify and Document Booking blank.
- The five steps were re-added on all 60 rows. CL-038 is the only row where they don't match the total, so no other row needed to be excluded.
- On the 55 included calls the steps add up exactly to total handle time, so hold time was treated as part of the steps and not added on top.
- Every INT-ROSALIND-01 timestamp in the readout was checked against the transcript turn it cites.
- The family-of-four story was cross-checked against the log by route, party size and seat situation. That check surfaced the CL-004 date and agent mismatch.

**Known limits:** The log has no fare class or connection column, so Rosalind's 30-second Wanna Get Away check, her two-minute Anytime and Business Select check, and her fifteen-switch count for connecting itineraries can't be tested directly. They are flagged as unconfirmed rather than wrong.
