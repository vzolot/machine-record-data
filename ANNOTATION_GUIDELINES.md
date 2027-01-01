# Annotation guidelines

How the fields of a case are assigned. The register assigns them with a language model under these rules and then gates the result; a human annotator coding the same case should follow the same rules, so that agreement between the two can be measured. Every rule here is the one the production prompt and the gate code use.

## Unit of analysis

One case is one real-world event: something that happened at a time and a place involving a commercial physical robot or automated machine. A collision, the investigation of it, the recall it caused and the lawsuit that followed are one case with several timeline events, not four cases. Two articles about the same event are two sources of one case. Two events on different days are two cases even if the same machine was involved.

Automated machines include industrial palletizers and automated guided vehicles even when the source does not call them robots. Other industrial machinery, such as a packaging, press or processing line, is in scope when an official source or the machine's maker calls it a robot. An everyday name for a food preparation appliance that contains the word robot in another language (French robot pâtissier, robot de cuisine, robot ménager: a stand mixer or food processor) does not make it one, whoever uses the name; a robot vacuum, mower or pool cleaner reported in that language stays in scope.

A workplace accident is a case when the robot itself caused the harm: its movement, its start, or a load or tooling that came loose from its gripper and caused the harm. An accident near a robot that the robot did not cause (a fall in the cell, a hand tool, a part carried by a hoist) is not a case.

An attack by people on a machine is a case when the sources also report what the machine or its operator did during it, for example a robotaxi that stayed in place with passengers inside or an operator that declined to move it. It is coded `property_damage` when damage to the machine is reported, and `entrapment` with `no_harm` when people were kept inside and no damage or injury is reported. The title and summary say that people, not a fault of the machine, started the event.

Out of scope: product launches, demos that went as planned, funding news, opinion pieces, fiction, military and police robots in combat use, and anything where no physical machine was involved.

Also out of scope: lawsuits and claims that are not about a physical event (contract, antitrust and shareholder suits), analyses and video compilations that collect many events (each event in them can be a case of its own, with its own sources), business news about a machine (production delays, waiting times, service quality), security vulnerabilities with no physical effect and no regulator action, service and warranty disputes, contests in which damage to the machines is the purpose (robot combat), and a claim made only in one social media post that no outlet, company or authority confirmed. A machine that fails in real use, including at a show or in a private home, stays in scope as a malfunction even when nobody was hurt.

A failure during testing at a closed test site is a case only when a regulator or an accident investigation authority investigated or acted on that event and published a record of it, and the machine is of a model in commercial service; the title and summary say that it was a test. Testing on public roads or in flights over people is real use, not a test site.

A drone that does not deliver goods (inspection, filming, farm work, a light show, a public service) is in scope only when the flight was commercial and automated along a planned route and an official record describes harm to a person or to someone else's property. Hobby flights, military drones and drones flown by a pilot within sight are out of scope.

A recall or withdrawal of a robot over the substances it is made of (restricted chemicals in solder, cables or plastics) is out of scope: the risk does not come from how the machine works or fails. A recall over what the machine does or can do in use (cuts, fire, overheating, electric shock, unexpected movement) stays in scope.

A surgical case is in scope when a source or a court document ties the harm to the machine or to the robotic procedure itself: a malfunction, a defect, an injury by the instruments, or harm that arose during the operation (its length, the patient's positioning, monitoring). Harm attributed to care before or after a robotic procedure (medication, a missed diagnosis, a late transfer) is out of scope, even when the operation was robotic.

An automated vehicle driven by hand by a person at the wheel at the moment of the event is out of scope, unless a source says the automated driving system was engaged at that moment or within the 30 seconds before it (the window of the NHTSA Standing General Order, so every crash reported under that order meets it), or that the event arose from the handover itself (a takeover request, a system fault that made the driver take over, or an emergency takeover by the operator in the situation that led to the event). The exception needs a source's own words, not an inference. A test or service vehicle driven by hand that another road user hits is out of scope. A vehicle driven remotely through its operator's remote driving system is not driven by hand at the wheel and stays in scope. When the sources do not say which mode the vehicle was in, the case stays and its summary says that the mode is not stated.

A crash report filed under the NHTSA Standing General Order for an automated driving system becomes a case of its own only when the operator's injury label is a fatality, a serious or moderate injury, or a minor injury with hospitalisation. A report labelled property damage, no injury, minor injury without hospitalisation or unknown stays in the Standing General Order file and is not a case by itself, whoever the operator is and whatever the report says about a driverless run; the event becomes a case only when the press or a regulator's document covers it under the ordinary publication rules.

An event listed in a regulator's periodic report on automated vehicles outside the NHTSA Standing General Order file (for example the Autonomous Vehicle Pulse Report of Singapore's Land Transport Authority) is a case when there was a collision, also one with property damage only or one in which the automated vehicle was not at fault, or when the regulator names a breach of the rules or records a pause of testing or of the service. An entry with none of these is not a case by itself. The rules above on a vehicle driven by hand apply as everywhere.

## What counts as an incident

An event counts when a person, a vehicle or a piece of property was affected, or when a regulator, a court or a manufacturer acted (investigation, recall, lawsuit, fine, settlement). An event with `severity = no_harm` is kept only when `incident_type` is one of the acting or failing types: collision, malfunction, near_miss, fire, recall, investigation, lawsuit, settlement, fine, citation, runaway, entrapment. "No harm" plus "injury" is a contradiction and is rejected.

## Fields

### `date_of_incident` and `date_precision`

The date the event happened, not the date of the article. Take it from the body of the article, never from a headline or a URL. If the sources give only a month, record the first of the month and set `date_precision = month`; never invent a day. If the date is unknown, the case does not publish. A date in the future, or later than the earliest publication by more than two days, fails the gate.

### `location`

The most specific place the sources agree on, as reported: "Austin, Texas, USA" or "Shenzhen, China". Take it from the article body; a San Diego paper reporting a fire in Berkeley does not make the fire happen in San Diego. Do not infer a city from the company's headquarters.

### `company`

The manufacturer or operator the sources name as responsible for the machine. If the sources name the operator (a hospital) but the machine's maker is known (Intuitive Surgical), record the maker; the operator goes in the summary. If no company is named, leave empty. Do not guess the maker from the type of machine.

An employer or user of the machine (a factory, a mill, a warehouse) is entered only when the attached document itself says that a court or a regulator sanctioned it or found it responsible for the event; it then takes the field even when the machine's maker is known but is not held responsible. Being the workplace in a record is not enough, and an employer's own notification to an authority is never the basis for entering it. When an official report holds both the maker or integrator and the user responsible, `company` is the maker or integrator and the summary states the user's part.

### `robot_model`

The product name as the maker writes it (Jaguar I-Pace, Unitree G1, da Vinci Xi). Empty if the sources give none. Where the model is known only from an official record, the field carries the designation as that record writes it. A make without a model is not enough: the field stays empty.

### `category` (closed set)

The kind of machine, not what happened to it.

| Code | Definition |
|---|---|
| `autonomous_vehicle` | robotaxi, self-driving car, driverless shuttle or truck on public roads |
| `delivery` | sidewalk or road delivery robot, drone delivery |
| `humanoid` | bipedal humanoid platform (Unitree H1 or G1, Optimus, Figure, Digit) |
| `robot_arm` | fixed industrial or hobby manipulator arm, including chess and cooking robots |
| `cobot` | collaborative arm working next to people without a cage |
| `industrial` | other factory, plant, construction or logistics machinery with autonomy |
| `warehouse_amr` | autonomous mobile robot in a warehouse or fulfilment centre |
| `surgical` | surgical or medical robot in a clinical setting |
| `consumer` | home robot: vacuum, lawn mower, pool cleaner, toy, companion |
| `service` | commercial service robot: quadruped, security, cleaning, hospitality, patrol |
| `agricultural` | farm or field robot |
| `other` | physical robot that fits none of the above, including a powered exoskeleton worn by a person, in a clinic or at home |

### `incident_type` (closed set)

What happened, one value. When several apply, the most consequential wins in this order: fatality, injury, fire, collision, entrapment, runaway, malfunction, near_miss, property_damage, then the procedural types recall, investigation, lawsuit, settlement, fine, citation, which are used when the case was created from that procedural act rather than from the underlying event.

| Code | Use when |
|---|---|
| `collision` | the machine struck or was struck by a person, vehicle or object |
| `malfunction` | the machine failed or behaved wrongly without a collision (froze, drove into a closed road, fell, caught in a loop) |
| `injury` | a person was hurt in a way the sources do not describe as a collision (crushed, pinned, burned) |
| `fatality` | a person died |
| `fire` | the machine caught fire or exploded |
| `near_miss` | no contact, but a documented dangerous situation |
| `entrapment` | a person was trapped or pinned by the machine |
| `runaway` | the machine left its area or moved without control |
| `property_damage` | damage to property with no collision described |
| `recall` | the case is a recall notice |
| `investigation` | the case is a regulator's investigation |
| `lawsuit` | the case is a court filing |
| `settlement` | the case is a settlement |
| `fine` | the case is a fine or penalty |
| `citation` | the case is a regulator's citation |

A row created from a regulator's document carries the type of that document, not of the underlying event: `origin = nhtsa` is `collision` (a Standing General Order filing is a crash report), `origin = osha` is `investigation` (an inspection record), `origin = aaiu` (a final report or a listed investigation of Ireland's Air Accident Investigation Unit), `origin = stsb` (a report or a notification of the Swiss Transportation Safety Investigation Board) and `origin = ntsb` (a report or brief of the U.S. National Transportation Safety Board, read on ntsb.gov) are `investigation`, `origin = cpsc`, `origin = safetygate` and `origin = fda` (a recall record of the U.S. Food and Drug Administration) are `recall`. `origin = transportstyrelsen` is coded from the event the operator reports (a collision report is `collision`), because the document is the operator's own account of the incident, not a regulatory action. `origin = lta` is coded the same way, from the event the report records (a collision is `collision`, a vehicle that braked or stopped wrongly is `malfunction`): the Pulse Report of Singapore's Land Transport Authority is a periodic list of incidents, not an act against one operator. Its stage is `report` with `stage_evidence = document`, unless a step by the authority itself is known, which is then coded as on any case. For the same reason a row with `origin = arbetsmiljoverket` built on an employer's notification to the Swedish Work Environment Authority (chapter 3, section 3a of the Work Environment Act) is coded from the event it reports (a worker pinned by a robot is `injury`), while a row built on the authority's own investigation file is `investigation`. A row with `origin = worksafe_vic` is built on a media release of WorkSafe Victoria about the outcome of its own prosecution; it is coded from the event the court dealt with (a worker crushed by a machine is `injury`), and the stage follows what the release reports (a conviction with a fine is `fine`, with `stage_evidence = document`). A release that only announces charges reports an allegation and is not enough for this origin. The harm is in `severity`. A press case about the same event is coded from the event, and so is a row with `origin = cn_report`: a Chinese government accident investigation report goes through the same pipeline as the press, so its type is the event the report investigates (a worker crushed by a robot arm is coded from that), not `investigation`.

### `severity` (closed set, ordered)

The worst outcome to a person the sources establish. `no_harm` < `property_damage` < `minor_injury` < `serious_injury` < `fatality`. Minor: treated at the scene or outpatient. Serious: hospitalised, or an injury the sources call serious, critical or life-changing. If the sources say "injured" without detail, code `minor_injury`. Never upgrade on speculation. Severity in NHTSA-origin rows follows the operator's own label (minor or serious with or without hospitalisation, fatality): a label with hospitalisation is `serious_injury`, a minor or moderate label without hospitalisation is `minor_injury`. The label sets the field even where the report's narrative words the harm differently (a person taken to hospital with injuries the narrative calls minor is still `serious_injury`); the title and summary then give the harm in the narrative's words, so a reader of the field should read "taken to hospital", not a medical grade.

Two conventions the first inter-rater pilot showed were missing. A case built on a court filing takes the severity the filing alleges; the `lawsuit` stage already marks it as an allegation, and coding every complaint as `no_harm` would empty the field. A unit that catches fire or overheats is `property_damage` only when the sources report damage to something other than the unit itself; a recall after fires contained to the device is `no_harm` with `incident_type = recall` or `fire`.

The severity of a recall case follows the recall record and the documents tied to that recall. A medical device report in the FDA's MAUDE database raises it only when the documents themselves show the tie between that report and the recall, for example a correction number in the report that carries the recalling firm's establishment number and the date the recall began; the summary then says what the records show and does not say that the reported event led to the recall unless a record says so.

Harm to an animal is coded as `property_damage`, never as an injury or a fatality: severity records the outcome to a person. The `injury` and `fatality` incident types are likewise for people only.

### `environment` (closed set)

Where the machine was operating: `street` (roads, sidewalks, parking, public space outdoors), `factory`, `warehouse`, `home`, `hospital`, `retail`, `venue` (events, sports halls, exhibitions, gyms, stages, festivals), `other`. Every NHTSA-origin row is `street`. Rows from OSHA inspection records are left empty until the record says whether the workplace was a factory or a warehouse.

### `escalation_stage` and `stage_evidence`

The furthest point the consequences reached, as recorded on the timeline. The stages, from least to most consequential: `report`, `follow_up`, `investigation`, `regulator`, `recall`, `fine`, `lawsuit`, `settlement`, `criminal_charge`. A stage is `document` when established by a regulator or court document linked to the case, or by an operator's or employer's report filed with a regulator and obtained through a records request, otherwise `press`. A tabloid saying a company "was fined" does not set the stage to fine; a regulator's notice does. The stage is read off the timeline, not off any one article: `follow_up` means a later source added facts after the first report, and a second annotator working from a single story should code `report` unless that story itself reports a later development.

### `title` and `summary`

One factual sentence, then two to four factual sentences, every one traceable to a source. No adjectives of judgement. Written in English whatever the language of the sources. Company names as the company writes them, places in their usual English spelling.

Names of private individuals never appear: victims, patients, drivers, workers, relatives, witnesses. Officials, spokespeople and company representatives may be named when their role is stated. This rule is enforced by code after writing (`strip_private_names` in the tmr-gates package) and again by a human when a leak is found; a case page records the stripping in its audit trail.

### `disputed`

True when the sources of a case contradict each other on a material fact (what happened, who or what caused it, the harm) and the case page shows the disagreement. Three situations set it: the re-verification of a case finds such a contradiction between its sources; a named company has publicly denied a source's account; or a named company has given, in an official filing to a regulator or a court, an account that contradicts another source. The mark follows the evidence, not the request: a company's reply alone does not set it, and the re-verification runs the same gates on the same sources. A difference of wording or detail that leaves the material facts the same is not a dispute, and the mark is removed when no material disagreement is recorded.

### `software_cause`, `software_cause_by` and `software_cause_source_url`

The mark records who named software as a cause of the event and where, not a finding of the register that software was the cause. `official`: the maker says so in its own recall report (`maker_recall_report`; a report filed with NHTSA under Part 573 is the maker's statement, not a conclusion of the regulator), a regulator's record says so (`regulator`), or a court says so in a ruling (`court`). `alleged`: a party claims it and nobody has decided it (`plaintiff`, or a regulator that has only opened an investigation). Empty in every other case. The value is set only after the document has been opened and it names software or the automated control system as a cause in its own words; the document is a source attached to the case, and the line is kept in the audit trail. The word "AI" alone, an engaged automated driving system in a crash report, or an unexpected start in an inspection record do not set the mark. When the record says a person changed the program and the change led to the event, the mark is set and the summary says that a person changed it. An empty value proves nothing: most sources never name a cause, and not every case has been checked.

## Sources and tiers

Every source carries its tier at the time of publication. Tier 1: wire agencies, national outlets, public broadcasters, regulators, courts. Tier 2: every other outlet that does its own reporting, including unknown regional papers. Tier 3: social networks, blogs, tabloids, content farms and syndication portals; never counted as corroboration. The lists are published in [tmr-gates](https://github.com/vzolot/tmr-gates). `counted_independent` marks the sources that counted toward the two-domain rule when the case was published.

Independence is about where the account comes from, not about how many outlets carry it. Outlets whose own staff examined the same recording of the event and describe what it shows each count, but only when the reports establish who made the recording and where and when it was made. A clip of unknown origin stays one unconfirmed social media post, however many outlets describe it. Outlets that repeat one person's words, one press release or another outlet's report count once. When every account rests on a single recording, the summary says so.

A report of the U.S. National Transportation Safety Board (preliminary, final or docket material) or an event record of the Federal Aviation Administration is a regulator's document, and a case may rest on it alone, as on reports of the AAIU and the STSB. It counts only when it was read on the agency's own site (ntsb.gov, faa.gov) or in an Internet Archive snapshot of that agency address. A copy on another site (a reprint, an aggregator, a tracker) is a lead: it may be attached as a source that is not counted, and no case, timeline entry or stage rests on it. A row built on an NTSB report is `investigation`, with stage `investigation` and `stage_evidence = document`. A row built on a brief FAA event record is coded from the event it records (`collision`, `malfunction`), with stage `report` and `stage_evidence = document`, because that record notes an event and is not an investigation.

A medical device report in the FDA's MAUDE database is never a case on its own, whoever filed it. The FDA says that such a report does not necessarily show that the device caused the event, that the reports can be incomplete, inaccurate or unverified, and that rates and causes cannot be determined from them alone; and the register does not read the database in full, so taking single reports would skew it. A mandatory report by a maker or a user facility may be attached to an existing case as a source that is not counted, with a timeline entry attributed to the reporter, only when the report itself, the recall record or the maker ties it to that case. Voluntary reports are not attached. A new case about a medical robot still needs a court filing, a recall, a regulator's document or the press under the ordinary rules.

## Publication gates

A case publishes only when every rule in the [tmr-gates](https://github.com/vzolot/tmr-gates) package passes: same event across sources, two independent domains with at least one at tier 1 or 2, three sources with a tier 1 for a death or serious injury attributed to a named company, no material disagreement, verification score at or above 0.80 and risk score at or below 0.35, no blocking flag from the adversarial pass, dates sane. Court records have their own thresholds. The README of that package documents each rule with its threshold.

## For a second annotator

To double-code a case: open the case page, read every linked source, and assign every field above from the sources alone, without reading the register's own values first. Record one row per case and field in the layout of `irr/*.csv` (`ref, origin, field, register, annotator_b`) and run `scripts/kappa.py` on it. Severity, incident type and category are the fields the inter-rater study reports Cohen's kappa on; environment and escalation stage are reported alongside.

The first pilot, with a second language model as the blind annotator rather than a person, is in `irr/`. It is the dry run for the human study: the same sample, form and script.
