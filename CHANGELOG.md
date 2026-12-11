# Changelog

Releases are quarterly. Each release is archived on Zenodo under the concept DOI 10.5281/zenodo.22925531; the daily mirror in `data/` moves between releases.

## Unreleased (since 1.1.0)

2026-10-24: first inter-rater pilot, with a second language model as the blind annotator on 79 stratified cases: [irr/2026-10-model-pilot.md](irr/2026-10-model-pilot.md), codings in `irr/2026-10-model-pilot.csv`, scoring script `scripts/kappa.py`. Kappa 0.83 category, 0.73 severity, 0.64 incident type, 0.57 escalation stage, 0.54 environment.

Vocabulary and rules, following the pilot

- `incident_type` on rows from regulator documents is the type of the document: `collision` for NHTSA, `investigation` for OSHA, `recall` for CPSC and Safety Gate. The harm is in `severity`.
- `severity` of a case built on a court filing is what the filing alleges. A unit that catches fire is `property_damage` only when something other than the unit was damaged.
- `severity` records the outcome to a person: harm to an animal is `property_damage`, and the `injury` and `fatality` incident types are for people only (added 2026-12-09).
- Scope of surgical cases: in scope when a source or a court document ties the harm to the machine or to the robotic procedure itself; harm attributed to care before or after a robotic procedure is out of scope (added 2026-12-10).
- Manual driving: an automated vehicle driven by hand by a person at the wheel is out of scope unless a source says the automated driving system was engaged at the moment or within the 30 seconds before it, or that the event arose from the handover itself; remote driving through the operator's system stays in scope, and a case whose mode no source states stays with that said in its summary (added 2026-12-11).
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

Data, 2026-12-11

- TMR-0060 (Miami Gardens house fire) withdrawn: only a relative quoted by Local 10 named a robotic vacuum cleaner as the cause, the fire service did not confirm it and iRobot did not confirm the brand. Its date is corrected from 2026-02-05 to 2024-01-30, the company and model are removed, and WSVN is added (it reports the fire and the burns, not the robot).
- TMR-0064 (Cruise passenger lawsuit) rebuilt on the California Court of Appeal opinion A173832 of 14 July 2026: `date_of_incident` 2023-05 (`month`, the opinion refers to the May 2023 accident) in place of a 2026 article date; `severity` `serious_injury` -> `minor_injury` (the opinion says only "injured"); stage `report` -> `lawsuit` on the court document.
- TMR-0056 (Globus Medical, Excelsius GPS) linked to FDA Warning Letter 685606 of 15 July 2024: stage `regulator` on the document, `incident_type` `other` -> `citation`, date of the letter in place of an article date; "spinal cord damage" replaced by the letter's wording (damage to the dural lining of the spinal cord that required surgical repair).
- TMR-0028 (Hunan factory worker): dated 2018-12-04 and located in Hunan, China, after Yahoo News Australia, added as a source; it and the existing source both retell People's Daily, so neither is counted as independent.
- TMR-0224 merged into TMR-0102: both were the same lawsuit against Intuitive Surgical in Santa Clara County Superior Court (1-12-CV-237723). TMR-0102 now carries the settlement of 20 April 2016 (stage `settlement`), Law360 and Mealey's as sources, `year` precision for the 2009 operation and the court's county as location.
- TMR-0213 (Cruise recall 24E-067) rebuilt on NHTSA's recall record and the closing resume of investigation PE22-014: 1,194 vehicles, dated 9 August 2024 (the filing) in place of an article date, timeline entries for the opening (12 December 2022), the recall and the closing (20 August 2024); new title without "stemming from a crash". The ten Standing General Order reports NHTSA names are listed in the summary.
- The Disputed mark set on TMR-0168 by the automatic 24-hour re-check on 11 December, with no disagreement listed, is removed.
- Scope audit: eleven cases withdrawn as out of scope, each with its reason on the corrections page. TMR-0975 (a test vehicle in manual mode touched by a reversing car, under the manual driving rule), TMR-0029 (damage in a robot combat tournament), TMR-0058 (a media analysis of hundreds of incidents, not one event), TMR-0066 (long waits and stalled rides, service quality), TMR-0099 (class certification in an antitrust lawsuit), TMR-0103 (a shareholder derivative suit), TMR-0105 (production delays), TMR-0111 (a video compilation of several incidents), TMR-0128 (a server vulnerability with no physical effect), TMR-0152 (a dispute over servicing an exoskeleton), TMR-0154 (one unconfirmed video).
- Disputed marks removed from six cases after the sources were read again and no material disagreement found: TMR-0087, TMR-0123, TMR-0176, TMR-0214, TMR-0897, TMR-0903.
- TMR-0087: two timeline entries about other events detached (one is TMR-0084), stage `follow_up` -> `report`, date 2025-06 (`month`). TMR-0123: date 2025-04 (`month`), the collision, in place of the day of the recall. TMR-0176: an article about a different event detached, date 2026-04 (`month`). TMR-0214: the entry on NHTSA investigation PE22-014 removed, that investigation is followed in TMR-0213.
- TMR-0979 (Phoenix, 16 November 2026): CBS News added as a source.
- TMR-0100 (da Vinci Monopolar Curved Scissors) rebuilt on FDA recall record Z-1442-2013: stage `recall` on the document, 132,441 instruments, dated 8 May 2013 (start of the recall) in place of an article date, `incident_type` `injury` -> `recall`, `severity` `serious_injury` -> `no_harm` (the injuries are allegations in lawsuits whose filings were not seen; the company reported no confirmed injury).

Data, 2026-12-10

- TMR-0018 (Penukonda, India) withdrawn: it names a company and reports a death on a single news source, where the rule asks for three independent sources or an official document; searches in English and Telugu found no second report. It returns if such sources appear.
- TMR-0044 (New London, Connecticut) withdrawn as out of scope: its only source describes a lawsuit about anticoagulant dosing, a missed bleed and a late transfer after a robotic operation, and reports no malfunction of the machine and no injury by its instruments (see the scope rule for surgical cases above).
- TMR-0168 rebuilt on sources that were read: the sentencing remarks R v Gallaher (JTI) Limited [2012] NICC 32, the trade journal SHP (30 October 2012, archived copy) and 4ni.co.uk (26 July 2011). `date_of_incident` 2013-12-04 (the date of a newspaper article) -> 2011-07-25; location Ballymena, Northern Ireland; company Gallaher Ltd (JTI); new title and summary (a maintenance engineer, the unsupported arm of a robotic palletiser); timeline entries for 26 July 2011, 26 October 2012 (`fine`) and 30 October 2012; stage `report` -> `fine` on the court document. The entry that rested on a Belfast Telegraph article nobody could open is removed; the article stays in the source list, not counted. The sentencing remarks do not describe the machine, so that account is attributed to SHP.
- TMR-0897 (Waymo recall of 3,791 robotaxis after the San Antonio flood) was withdrawn automatically on 10 December for a few hours and is back unchanged. One of its 14 sources went offline, and because the pipeline's automatic publication switch was off at the time, the re-check refused the case without weighing its evidence; thirteen sources are online. The Disputed mark on TMR-0987, TMR-0988 and TMR-0996 was set in error by the automatic re-check and is removed: for the two Waymo cases it compared the press report with text stored under the shared NHTSA source that belongs to another crash report, and for TMR-0996 it listed no disagreement at all.

Data, 2026-12-09

- Four cases added from fatality investigations of the NIOSH FACE program and state FACE programs (`origin` `niosh_face`, a new value; `incident_type` `investigation`, `severity` `fatality`, stage `investigation`): TMR-0993 (FACE 84-20, Michigan, 21 July 1984, die cast operator pinned by a Unimate robot), TMR-0994 (Nebraska FACE 99NE017, 8 June 1999, robotic platform of a boxed-meat handling system), TMR-0995 (MIFACE 01MI002, Michigan, 19 January 2001, gantry robot on an injection molding machine) and TMR-0996 (Washington State FACE 71-171-2018, 9 December 2015, driverless laser guided forklift). FACE reports name neither the employer nor the worker, so the company is empty and the location is the state.

Data, 2026-12-08

- TMR-0034 merged into TMR-0219 as one event (its reference redirects): both recorded the dancing humanoid robot at the Haidilao restaurant at Main Street Cupertino, California; "China" in TMR-0034 came from a retelling of social media posts. TMR-0219: `date_of_incident` 2026-03-20 (the date of an article) -> March 2026 (month precision), no source gives the day; the summary now carries Haidilao's statement to NBC News that the robot was not malfunctioning, the different account reported via The Mercury News, and the robot's model as TechCrunch's identification; NBC News and TechCrunch added as sources; `disputed` set.
- TMR-0967: the Teknikveckan timeline entry said only that no one was reported injured; it now adds that Vy's later investigation says passengers went to emergency care on their own initiative to be checked.
- TMR-0777: no longer merged into TMR-0159; published again as a separate case that records only the Coco Robotics incident (bus shelter at North Avenue and Larrabee Street, Old Town, Chicago, 24 March 2026); new title, summary, slug and location; sources Block Club Chicago, ABC7 Chicago and Fox Business.
- TMR-0159: `date_of_incident` 2026-03-23 (the date of the first article) -> 2026-03-22; summary written; a duplicate timeline entry for the ABC7 Chicago article removed and the remaining one dated 25 March 2026.
- TMR-0169: title and summary rewritten from the HSENI press release of 21 March 2019 (new slug); the Belfast Live timeline entry reworded.
- TMR-0011: CBS Austin report of 2 October 2025 (published by KABB) added as a second independent source, with a timeline entry.
- TMR-0005: the Nj.com timeline entry reworded without the name of the injured cyclist.
- TMR-0156: `escalation_stage` report -> criminal_charge: timeline entry for the verdict of the three-judge misdemeanour court in Alexandroupolis of 10 June 2026 (three of eight defendants convicted of negligent homicide by omission); sources Voria.gr and Eleftheri Thraki added; title and summary no longer say the man was "reaching inside the bin", which the source does not state.
- TMR-0119: title and summary said California regulators revoked Cruise's robotaxi permits; corrected to say California's DMV suspended Cruise's driverless permits (DMV statement of 24 October 2023). A Guardian timeline entry that spoke of a "revocation" reworded.

Data, 2026-12-07

- TMR-0090: `date_of_incident` 2024-05-13 -> April 2024 (month precision); the case covers two crashes, so the title and summary no longer say "in San Francisco" and the location lists San Francisco and Spring Valley, Nevada; SGO reports 30610-7589 and 30610-7578 linked as probable (an inference, stated in the summary); timeline entries added for the opening of NHTSA investigation PE24015 (10 May 2024) and for its closure (press reports of 3 and 4 April 2025).
- TMR-0768: timeline entry added for Zoox's notification to NHTSA on 25 June 2026; Automotive World added as a source.
- TMR-0157: `date_of_incident` 2016-07-07 -> 2016-07-08 (the robot was used in the early hours of 8 July); sources CBS News and PBS NewsHour added.
- TMR-0167: `date_of_incident` 2025-05-26 (the day of the sentence) -> 2019-02-15; fine entry added from the Health and Safety Authority press release of 26 May 2025; `escalation_stage` report -> fine, `stage_evidence` document; Kildare Nationalist added as a source.
- TMR-0169: `date_of_incident` 2019-03-22 (the date of an article) -> 2016-08-11; location Lurgan; fine entry added from the HSENI press release of 21 March 2019; `escalation_stage` report -> fine, `stage_evidence` document; Irish News added as a source.
- TMR-0020: three timeline entries added (company convicted of corporate manslaughter 14 January 2022, owner convicted 24 April 2023, sentence reported 18 June 2023); `escalation_stage` report -> criminal_charge; Health and Safety Matters added as a source.
- TMR-0020: withdrawn automatically on 7 December 2026 as "source went dead" after the publisher moved the Health and Safety Matters article; the source address is corrected and the case is published again. The sentence entry is dated 9 June 2023 (was the report's date, 18 June 2023). Kingsley Napley and Yorkshire Post added as sources, not counted as independent.
- TMR-0090: the closure of NHTSA investigation PE24015 is dated 31 March 2025 from NHTSA's own investigation record (was 3 April 2025, the first press report); the record and the closing resume added as sources.

Data, 2026-12-06

- TMR-0049: a July 2026 timeline entry that presented the December 2025 recall of 3,067 vehicles as a new recall removed (its source, a review article, stays in the source list); the recall is now a December 2025 entry sourced to NHTSA record 25E-084, `units_affected` 3067; the NTSB preliminary report of 3 March 2026 (HWY26FH007) on the 12 January 2026 incident in Austin added to the timeline.
- TMR-0047: `severity` fatality -> property_damage, `incident_type` injury -> malfunction. Severity records the worst outcome to a person; the animal that died is coded as property damage.
- TMR-0023: two independent sources added (Guinness World Records, Computer History Museum); the name of the worker who died removed from the working texts of the case.
- TMR-0124 merged into TMR-0090: the Zoox recall of 258 vehicles (NHTSA 25E-019, 14 March 2025) is the outcome of investigation PE24015, which TMR-0090 follows. TMR-0090: recall entry added, `units_affected` 258, `escalation_stage` investigation -> recall; a wrong automatic link to SGO report 30610-7819 rejected.
- TMR-0101: recall entry added (FDA Class I, recall Z-0170-2024, 15 September 2023), `units_affected` 21, `escalation_stage` report -> recall.
- TMR-0053: recall entry added (field safety corrective action FA1492, listed by the UK MHRA on 10 June 2025), `escalation_stage` report -> recall.
- TMR-0096: recall entry added (Health Canada RA-74597, 21 December 2020), `escalation_stage` report -> recall.
- TMR-0768: "all 105 robotaxis" and "entire fleet of 105" removed from the title and summary (the NHTSA recall record gives 105 potentially affected vehicles and does not state the size of the fleet); recall entry added (NHTSA 26E-044, received 10 July 2026), `units_affected` 105.

Data, 2026-12-05

- TMR-0118: linked to NHTSA SGO reports 30412-6144 and 540-6148 (the operator's and the manufacturer's copy of the same crash report); six links to other August 2023 crashes rejected. The summary now records that the report lists the highest injury severity as Serious, while the case keeps `minor_injury` on Cruise's statement at the time.
- TMR-0162: linked to SGO reports 30412-6051 and 540-6057 as probable; six links to other crashes rejected.
- TMR-0119: the manufacturer's copy 540-6400 of SGO report 30412-6395 linked.
- TMR-0954: a timeline entry about the California DMV freeway ban moved to TMR-0948; two repeats of one article and an entry from a news feed that gave "about 4,400" vehicles removed (NHTSA's records list 4,488 for each recall); one entry reworded to match its article.
- TMR-0947: a recall entry that belongs to TMR-0954 removed again; `escalation_stage` back from `recall` to `investigation`.
- TMR-0038: `location` China -> United States (China was the maker's country); `date_of_incident` 2025-11-05 (day) -> 2025-10 (month), the earliest dated copy of the footage being 31 October 2025; title and summary rewritten, the man slipping is now attributed to the one report that says so; three sources added.
- TMR-0987..TMR-0991: five cases added from archive NHTSA SGO reports with reported severity Serious that had never become cases: 30270-6579 (Waymo, San Francisco, 3 November 2023, with ABC7 News), 30270-7681 (Waymo, Los Angeles, 13 May 2024, with ABC7; `minor_injury` on the CHP's account, the reported severity is recorded in the summary), 30270-8968 (Waymo, San Francisco, October 2024), 30270-10112 (Waymo, Chandler, Arizona, February 2025) and 30412-2588 with the manufacturer's copy 540-2590 (Cruise, San Francisco, March 2022).
- TMR-0770: three press sources added to the NHTSA report; `date_of_incident` 2026-08 (month) -> 2026-08-07 (day), `location` Maple Avenue, Dallas; title and summary rewritten, the redacted narrative is no longer used as the summary.
- TMR-0218: second independent source added; `date_of_incident` 2026-03-25 -> 2026-03-21 (the earlier value was the date of an article).
- TMR-0133: two sources added; `company` set to Unitree Robotics, both name the G1; `date_of_incident` 2025-12-29 (day) -> 2025-12 (month); title and summary rewritten.
- TMR-0029: second independent source added; `date_of_incident` 2026-07-17 -> 2026-07-16; `location` now names the venue.
- TMR-0011: lawsuit entry added to the timeline (filed in Travis County in September 2025); `escalation_stage` report -> lawsuit; the summary gives the claim as the complaint's and carries Avride's denial.
- TMR-0005: two independent sources added; summary rewritten. No lawsuit entry yet: the court docket could not be read.
- TMR-0037: `date_of_incident` 2026-05-20 (day) -> 2026-05 (month), no source dates the performance; `escalation_stage` follow_up -> report, the second article retells the same video.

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
