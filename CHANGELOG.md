# Changelog

Releases are quarterly. Each release is archived on Zenodo under the concept DOI 10.5281/zenodo.22925531; the daily mirror in `data/` moves between releases.

## Unreleased (since 1.1.0)

2026-10-24: first inter-rater pilot, with a second language model as the blind annotator on 79 stratified cases: [irr/2026-10-model-pilot.md](irr/2026-10-model-pilot.md), codings in `irr/2026-10-model-pilot.csv`, scoring script `scripts/kappa.py`. Kappa 0.83 category, 0.73 severity, 0.64 incident type, 0.57 escalation stage, 0.54 environment.

Vocabulary and rules, following the pilot

- `incident_type` on rows from regulator documents is the type of the document: `collision` for NHTSA, `investigation` for OSHA, `recall` for CPSC and Safety Gate. The harm is in `severity`.
- `severity` of a case built on a court filing is what the filing alleges. A unit that catches fire is `property_damage` only when something other than the unit was damaged.
- `follow_up` is defined from the timeline, not from a single article.
- `environment` is `street` on every NHTSA row.
- `date_precision` gains the value `year`, for events the sources date only to a year; `date_of_incident` is then the first of January by convention.

Data

- `environment` filled on 54 NHTSA cases (`street`) and corrected to `venue` on five cases coded `other` before that value existed.
- Company filled on four cases where every source named the maker (TMR-0153, TMR-0224, TMR-0229, TMR-0245).
- Date of TMR-0024 corrected to 2015-06-29.
- Eleven cases referred for a human read, listed in the pilot report. Decided on 2026-10-24: TMR-0141 withdrawn (the article describes no malfunction, harm or regulatory action); TMR-0021 and TMR-0139 moved to `year` precision (2021) and their company set to KUKA, the maker of the arm, in place of the operator; TMR-0143 company set to Tesla, the striking machine's maker, in place of the struck robot's, and its category to `autonomous_vehicle`.
- Later the same day: TMR-0021 merged into TMR-0139 as one event (its reference redirects); a 2025 lawsuit about a different worker detached from TMR-0139, whose stage is now `follow_up`; TMR-0173, the 2020 penalty for the 2016 Ajin USA death, merged into TMR-0022, whose stage is now `criminal_charge` on the federal docket; TMR-0245 dated to the surgery (2012-09-26) rather than the article; TMR-0050 raised to `property_damage` (nine incidents of property damage in the CPSC notice); TMR-0170 and TMR-0205 lowered to `no_harm` (fires contained to the unit), TMR-0170 stage set to `recall` with 2,606 units and one report; TMR-0892 kept as it was, the complaint itself dates the surgery to 2020-11-17 and alleges a death.
- Duplicate sweep, same day. The two duplicates the pilot had found were of a kind the rule-based merge does not catch: one event written up twice from different articles, with dates a year or more apart. All 227 non-NHTSA published cases were scored into 322 candidate pairs by shared words, place, company and date; a language model (claude-opus-5-5) read each pair's titles, summaries and timelines and judged 33 pairs the same event; 29 were merged after the editor's read, into 23 surviving cases (the Waymo school-drop-off strike, the Austin shooting blockage and the Xi'an hug each had three or four rows). Each merged reference redirects to its survivor and the merge is on the corrections page. Published cases went from 284 to 253.
- TMR-0051 split: it held two Waymo recalls, 1,212 vehicles in May 2025 (gates and chains) and 3,791 in May 2026 (flooded roads); the second is now TMR-0897.
- `environment = factory` on the eleven OSHA cases, after reading each narrative.

Data, 2026-12-04

- `environment` set to `street` on four NHTSA cases the pipeline had left empty (TMR-0938 to TMR-0941), under the rule above. No published NHTSA case has an empty `environment` now.
- Six NHTSA Standing General Order reports whose highest alleged injury is "Serious W/ Hospitalization" had not become cases, because the pipeline's severity table did not know that category name. They are now TMR-0980 to TMR-0985 (Waymo; Scottsdale, Las Vegas, Miami Beach, Los Angeles twice, Atlanta; June to October 2026), `serious_injury`. TMR-0983 (Los Angeles, Pico-Union, 2026-07-26) also carries two press reports and is dated to the day.
- New case TMR-0979: a four-vehicle crash involving two stopped Waymo robotaxis in Phoenix on 2026-11-16, three people taken to hospital, one with life-threatening injuries (`serious_injury`, four local outlets).
- TMR-0947 (Waymo and the Highway Patrol traffic break on I-280): stage `recall` -> `investigation`. The recall entry came from a CNBC article about recall 26E-086 that does not mention this incident and is already in TMR-0954. Four timeline entries that describe only the US-101 construction closure moved to TMR-0948; three repeats of the same articles removed.
- TMR-0978 (NHTSA PE26003, Avride): recall 26E-059 added (223 vehicles, received by NHTSA 2026-08-20); stage `investigation` -> `recall`, `units_affected` 223. NHTSA's recall record names PE26003 as the associated action.
- TMR-0037 (a humanoid fell during a Michael Jackson dance routine, Shenzhen, May 2026): `environment` `other` -> `retail`, the performance was at an event of the robot store Future Era. The timeline entry from SAYS described the same performance but read as a different robot: it now attributes the AGIBOT Expedition A3 identification to that article and notes that VnExpress and Livemint describe a Unitree robot.

Data, 2026-12-03

- TMR-0976 merged into TMR-0948 as one event (its reference redirects): it restated the California DMV freeway order of 11 November 2026 and the Waymo recalls already in TMR-0948 and TMR-0954. Its three sources, French-language retellings of that coverage, moved to TMR-0948 and are not counted as independent.
- TMR-0217 (Unitree H1, 1500-meter race, 15 August 2025): `severity` lowered from `minor_injury` to `no_harm`, no source reports an injury. The person knocked down was a human operator accompanying another team's robot, not a bystander; the remote-control handover is given as the likely cause, as its source does. Yicai added as a second, independent source; `location` now `Beijing, China`.
- TMR-0975 (AmiGo pilot, eastern Switzerland, 10 November 2026) returned to the register. It had been withdrawn automatically on 2 December because the test vehicle was driven in manual mode; the event is recorded in the ASTRA overview of pilot trial events and the title states the manual mode.
- TMR-0977 added: a driverless Waymo vehicle drove through the South Pearl Street Farmers Market in Denver during setup on 20 September 2026 (`malfunction`, `no_harm`), from KDVR and Denver7; both accounts of how it passed the barricades are given with attribution.
- TMR-0978 added: NHTSA preliminary evaluation PE26003 into Avride's automated driving system, opened 6 May 2026 (`investigation`, stage `investigation`). The timeline event about it had been attached to TMR-0928 (a duck killed in Austin, March 2026) and moved here; TMR-0928 returns to stage `report`, is linked to Avride's Standing General Order report 31101-14654 and loses "resident says" from its title.
- TMR-0960 (Starship robot and city bus, Tallinn, 26 October 2026): timeline event added from ERR of 29 October 2026 (the company's explanation, the bus operator's statement to the police); stage now `follow_up`.
- TMR-0975: the operator is now named as in the ASTRA overview, Swiss Post Move AG (it was "Swiss Post"); title and robot model follow. Its `url` changed; the old address redirects. The ASTRA document page now names the responsible organisation of each trial.

Data, 2026-12-01

- `severity` lowered to `no_harm` where no source reports an injury: TMR-0177 (an alleged touch at a launch in Riyadh), TMR-0131 (a humanoid at a festival in China moved toward attendees and guards intervened; `incident_type` now `malfunction`) and TMR-0890 (an alleged touch in Cologne under police investigation; `incident_type` now `investigation`). TMR-0125 stays `minor_injury`: the sources report a bleeding nose and only a possible fracture.
- TMR-0968 (Underåsgatan, Gothenburg, 23 October 2025): `incident_type` `malfunction` -> `collision`, new title and summary. On 2026-12-01 Transportstyrelsen released the operator's incident notice of 24 October 2025 and the supplier's undated, largely redacted investigation report: the autonomous bus touched the open rear door of a parked van, damaging the bus's front right lidar mount. Both documents are now sources of the case; the notice adds a timeline event. `severity` stays `property_damage`. Neither document states whether the automated system was driving.

Data, 2026-11-27

- Eight cases from reports that trial permit holders filed with the Swedish Transport Agency (Transportstyrelsen), released to the register under the Swedish principle of public access on 2026-11-26: TMR-0961 to TMR-0966 and TMR-0968 with the new `origin` value `transportstyrelsen` (the source is a register page per document at themachinerecord.com/documents, with the agency's case number and the passages relied on; the files are not republished because they carry staff names), and TMR-0967, a press case (25 May 2026, Gothenburg) whose timeline adds the operator's internal investigation. `incident_type` on `transportstyrelsen` rows is coded from the reported event, since the document is the operator's account, not a regulatory action.

Data, 2026-11-12

- `tier` is recomputed under the current lists every day. It had been stored when a source was first recorded and not updated when the lists changed on 2026-08-10, so 129 of 722 sources carried an older tier (98 showed 2 where the lists now say 3, mostly tabloids and rewriters; 27 showed 2 where they now say 1; 4 showed 3 where they now say 2). The change reaches this mirror with the first refresh after 2026-11-13. `tier_at_publication` is unchanged: it records the decision as it was made.
- A withdrawn case keeps status `unpublished` and its page. Ten cases had been left in an internal `pending` state (eight since August, one since September, one since the morning of 2026-11-12), out of the data and with no page; five came back on 2026-11-12 because what withdrew them was later found wrong (TMR-0041, TMR-0088, TMR-0219, TMR-0232, TMR-0171), five stay withdrawn with the reason on their pages (TMR-0039, TMR-0086, TMR-0109, TMR-0132, TMR-0765).
- TMR-0171 dated to June 2026 (`date_precision` `month`) instead of 2026-07-25, which was the date of a forum post; the only article about it is from 2026-06-16 and places it in Chandler, Arizona, now in `location`.
- Names of private individuals removed where the name stripper had missed them or cut them short. A language model read every visible text of all 281 published and withdrawn cases, and its findings were checked by hand. Names came out of three case titles and summaries (TMR-0018, TMR-0102, TMR-0126), out of TMR-0138 (removed everywhere with the erasure tool) and out of timeline entries. In all, 45 timeline entries and two more case titles (TMR-0088, TMR-0109) were rewritten. In most of them the stripper had also replaced places, products and shows with "a person" ("America's Got Talent", "Harrison Streets", "T10", "Florida"), and the originals were restored from the register's own text. Entries of published cases are in `events.csv` (`description`). The `url` of TMR-0018, TMR-0102, TMR-0126 and TMR-0138 changed because the old address carried the name. The first three old addresses redirect; the one with the erased name does not. The `url` of 14 more cases changed the same day because the address still carried "a-person" where the stripper had cut a name or a place out of the old title (TMR-0007, TMR-0019, TMR-0020, TMR-0022, TMR-0023, TMR-0043, TMR-0044, TMR-0139, TMR-0151, TMR-0152, TMR-0167, TMR-0177, TMR-0217, TMR-0232); their old addresses redirect permanently. Earlier copies of this mirror, of the Hugging Face and Kaggle datasets and of their history still hold the old text.
- Preprint version 5 (Zenodo 10.5281/zenodo.24253920) describes the mirror as exported at 12:29 UTC on 2026-11-15, commit 3e3a0a9: 281 cases, 365 events, 683 sources, 737 links, 345 domains, 624 archived. Later the same day TMR-0187 was withdrawn and TMR-0042 refocused, so the mirror now differs from the preprint by a few units in these counts and in the composition; the January release will carry fresh figures.
- 2026-11-15: TMR-0042 had joined two incidents at Tesla's Fremont factory; it now describes the one with a robot (a technician struck by a robot arm during disassembly in July 2023, and his 2025 lawsuit against Tesla and FANUC), and the 2019 conveyor incident and its source were removed. Its `url` changed; the old address redirects. TMR-0187 withdrawn: the injury came from a net washer machine, not a robot.
- 2026-11-15: TMR-0012 dated September 2023 at month precision (the sources give the month; the day had come from a 2024 article date). TMR-0024 no longer lists three sources about a different death, at Manesar, India, in August 2015.
- Two cases withdrawn on 2026-11-15 because neither involves a robot or an autonomous machine: TMR-0918, a building collapse in Brooklyn, published because the subject check read the word "robot" in the verifier's own sentence that no robot was mentioned, and TMR-0929, a tanker that struck an American Cruise Lines ship, published because "Cruise" was read as the robotaxi company (fixed in tmr-gates 0.2.4 and 0.2.5).
- Timeline entries that described a different incident, attached by an earlier merge, removed from four cases (TMR-0024, TMR-0159, TMR-0164, TMR-0176); TMR-0024 and TMR-0176 are back at stage `report`. Two duplicates merged: TMR-0239 into TMR-0052 (the same Zoox recall of 332 vehicles) and TMR-0241 into TMR-0214 (the same Cruise crash of 3 June 2022 and its recall); their references redirect and the merges are on the corrections page.
- Source headlines that name a person the case itself does not name are no longer shown on case pages (79 sources); the page lists the outlet and the link. `sources.csv` never carried headlines, so its columns are unchanged.

Method, 2026-10-25

- Press in a language other than English is judged with two disclosed allowances (tmr-gates 0.2.0, `evaluate(..., lang=)`): the adversarial flags `named_private_individual` and `stale_as_new` do not block on their own, because the name stripper removes the name before publication and the event date is still required, and the risk ceiling is 0.5 instead of 0.35. The two-source rule, the tiers, the three-source rule for deaths and serious injuries and the date rules are unchanged. The allowances are recorded on each case's audit entry (`flags_waived`, `foreign_press`). Reason: a first pass over 300 non-English finds published nothing, with these two flags and the ceiling accounting for most refusals after verification.
- The verification prompt now resolves relative dates in local press ("yesterday", "am Montag", "昨日") against the source's publication date instead of leaving the event undated.
- Timelines hold one entry per step. Merging duplicates had carried every outlet's write-up of the same step into the surviving case, so a timeline could repeat the incident seven times. A language model grouped the entries of every published case with two or more of them into steps (the incident, each investigation, regulator action, recall, fine, lawsuit, settlement or charge) and one entry was kept per step: the one dated to the step, from the strongest source, with the most concrete description. Documents from regulators and courts were never dropped, and an escalation label was never lowered. 418 of 544 entries were removed across 74 cases; the sources of removed entries stay in the case's source set (`sources.csv`), so no source left the register. Each case's audit entry `timeline_cleaned` holds the removed rows. Script: `tmr_pipeline/timeline_clean.py` in the pipeline repository.
- GDELT is no longer queried for corroboration. Since September 2026 it answered 429 to the first request from the pipeline's address, so the channel contributed nothing and cost a pause per query. Corroboration runs on Google News (English plus the find's own locale) and Bing News; the two-source rule is unchanged.

## 1.1.0 (2026-10-23): first research release

Data as of 2026-10-23: 284 published cases, 720 timeline events, 694 source links across 326 domains, 14 links to NHTSA filings. Release 1.0.0 had 230 cases.

New files

- `data/events.csv`: the timeline of every case, one row per event, with the source that establishes it.
- `data/sources.csv`: every source with its tier, whether it counted as independent corroboration, its language, publication date and archived copy.
- `data/sgo_links.csv`: news cases about autonomous vehicles joined to the operator's NHTSA Standing General Order filing by rules (strong and probable links only).
- `CODEBOOK.md`, `ANNOTATION_GUIDELINES.md`, `LIMITATIONS.md`: column definitions, the rules by which fields are assigned, and what the data cannot support.

New columns in `cases.csv` (the first eleven are unchanged): `date_precision`, `environment`, `robot_model`, `company_slug`, `summary`, `origin`, `stage_evidence`, `disputed`, `units_affected`, `incident_reports`, `events`, `published_at`, `updated_at`.

Vocabulary changes

- `environment` is now a closed set (`street`, `factory`, `warehouse`, `home`, `hospital`, `retail`, `venue`, `other`); free-text values in earlier data were mapped to it.
- One free-text `incident_type` value was mapped to `malfunction`; one missing `severity` on a recall was set to `no_harm`.

Method changes since 1.0.0, all described on the register's methodology page

- Court records (dockets on CourtListener) can carry a case alone, with their own thresholds; six such cases were published in October 2026.
- The collector reads press in German, French, Italian, Spanish, Dutch, Polish, Japanese, Korean and Chinese; `sources.lang` records the language.
- The verification score threshold for press cases moved from 0.85 to 0.80 on 2026-10-22.
- The publication gates were released as the open-source package tmr-gates and the pipeline imports them unchanged.
- Three cases about the Cruise pedestrian-dragging event of 2023-10-02 were merged into TMR-0119; two Waymo recall cases of May 2025 and May 2026 remain to be separated.
- Four archived copies that pointed at the wrong page were removed from `archive_url`.

## 1.0.0 (2026-09-22)

First archived release: 230 cases, 11 columns, daily mirror from the public API.
