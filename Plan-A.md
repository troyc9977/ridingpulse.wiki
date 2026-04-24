# RidingPulse ship-five: expanded product spec

Build specification for each of the five features. Written for two developers building against an October 26, 2026 election deadline with a July 15 effective feature-freeze. Each feature includes the user problem, the core loop, the data model, the UX priorities, the edge cases that will bite you, and what explicitly not to build.

---

## Feature 1: Map-first voters' list + ward/poll heatmap

### The user problem

A municipal candidate, the day after filing nomination on May 1, has two immediate questions: "What does my ward look like?" and "Where did the vote come from last time?" Today they answer the first with Google My Maps and the Toronto ward boundaries PDF, and the second by downloading the 2022 poll-by-poll CSV and trying to render it in Excel. Neither works. Most first-time candidates don't even attempt the second.

After September 1, when the Clerk delivers the voters' list, a third question appears: "Who are my voters and where do they live?" Today this is answered by the candidate staring at a 20,000-row MPAC-format CSV and giving up. The list sits on a laptop.

### The core loop

1. Candidate lands on ridingpulse.ca, picks their municipality from a dropdown, zooms to their ward
2. Sees ward polygon, poll subdivision boundaries, and last-election results shaded by margin
3. Signs up for a free account (email magic link, no password)
4. Free account gets: full historical heatmap for their ward, ability to save views, export as image
5. Post-September 1: paid account ($15/month) uploads the Clerk's list, which geocodes against address points, renders as dots, filters by poll subdivision, exports per poll

### Four zoom levels — what each one actually does

**Country (Canada).** Purely branding and orientation. Shows Ontario highlighted, all other provinces grayed out. One sentence: "RidingPulse covers Ontario municipal elections." No interactivity. This level exists for marketing screenshots and the "we're a serious product" signal. Zoom in and you're on Ontario.

**Province (Ontario).** Shows all 444 Ontario municipalities as polygons. Color-coded by whether your five-city MVP covers them (Toronto, Ottawa, Hamilton, Mississauga, London highlighted; others gray). Click a covered municipality to drop into it. Click an uncovered one, see a "Coming for 2030" overlay with an email-signup. This level is your TAM demonstration and your waitlist capture.

**Riding / municipality / ward.** This is the level that matters most. For Toronto, zooming into the city shows all 25 wards as polygons. Click or hover to see 2022 election result summary per ward (winner, margin, turnout). Click to drop into the ward. Same pattern for Ottawa's 24 wards, Mississauga's 11, etc. This is where the "which ward am I in?" question gets answered.

**Neighbourhood / polling subdivision.** Inside a ward, render every poll subdivision as a polygon with a choropleth shade based on a selectable metric: 2022 margin, 2022 turnout, 2018 winner, 2018-to-2022 swing. Toronto has up to 94 polls in Ward 10; the rendering must stay smooth. Handle the Toronto quirk where polls 97 (mail-in), 98 and 99 (advance) aggregate across the ward and don't have geographic boundaries — render these as a side panel, not on the map.

### Data model

```
municipalities          (id, name, province, boundary_geom, covered_bool, elector_count)
wards                   (id, municipality_id, ward_number, name, boundary_geom, cycle)
polling_subdivisions    (id, ward_id, ps_number, boundary_geom, kind ['geographic'|'mail_in'|'advance'|'ltc'], cycle)
elections               (id, municipality_id, election_date, kind ['general'|'by_election'])
election_results        (id, election_id, ward_id, ps_id, candidate_name, office ['mayor'|'councillor'|'trustee'], vote_count, is_winner)
candidates_historical   (id, election_id, name, office, ward_id, vote_total, finished_position)
```

The `cycle` field on wards and polling subdivisions is load-bearing. Toronto changed from 47 to 25 wards in 2018; Ottawa redrew boundaries for 2022. A Ward 11 in 2014 is not the same geography as a Ward 11 in 2022. Every ward record is tied to an election cycle. When overlaying historical results on current boundaries, always query by the cycle the election occurred in, never by today's boundary.

Store PostGIS geometries in EPSG:4326 (lat/lng) for display, reproject to EPSG:3347 (Statistics Canada Lambert) for area calculations. Do not try to use EPSG:3857 (web mercator) for measurements — it distorts at Canadian latitudes.

### The voters' list ingestion, separately

This is the hardest engineering problem in the entire feature. The Clerk's list arrives as CSV in a format close to but not identical to the MPAC legacy format. Fields: elector name (parsed as last, first, middle — inconsistent), residential address (parsed to civic number, street direction prefix, street name, street type, street direction suffix, unit), school support designation (English Public / English Catholic / French Public / French Catholic).

```
voters_lists        (id, campaign_id, uploaded_at, row_count, geocode_success_rate, status)
voters              (id, voters_list_id, ps_id, last_name, first_name, middle_name, address_raw, address_normalized, unit, geocoded_point, geocode_confidence, school_support)
```

Address normalization has to handle: "Unit 4B" / "#4B" / "Apt 4B" / "Suite 4B" / "4B-" as the same unit. Street types: "Street" / "St" / "St." / "ST" normalize to "St". Directional prefixes and suffixes: "W" vs "West" vs "W.". French characters in Ottawa addresses: "rue" vs "Rue" vs "RUE", "nord" vs "N" vs "Nord".

Geocoding: build a cached address-point database from Statistics Canada's free Open Database of Addresses + Ontario provincial address data + each city's open-data address points (Toronto Address Points, Ottawa Urban Address Points are both free). Store as PostGIS point table with a normalized-address text index. Match voters' list rows against this database first; fall back to a geocoding API (Geocodio has Canadian coverage at $0.50 per 1,000 and handles Canada well) for unmatched rows. Store geocode confidence per row.

Apartment buildings are the worst edge case. A single street address with 400 units cannot be rendered as 400 dots at the same point. Use deterministic jitter (hash the unit number to an offset within 20m of the civic address) for rendering. Store the true point + unit separately from the display point.

Expect a ~92-96% geocode success rate on a clean Toronto list, ~85-90% on rural Ottawa wards. Surface the unmatched rows to the user in a "review and manually geocode" interface — don't drop them silently.

### What explicitly not to build in v1

- Voter turnout predictions ("likelihood to vote" scores). No data to train on at municipal level.
- Demographic overlays from Census beyond ward-level profiles. Dissemination-area-level joins are a v2 problem.
- Real-time election-night result ingestion. Build this in October if you want, but it's not part of v1.
- Any integration with Elections Canada or Elections Ontario data. Different level of government, different rules, out of scope.
- Federal or provincial riding boundaries. You are a municipal product. Resist the urge.

### The freemium gate

Free: view ward, view historical heatmap, save up to 3 views per account, export PNG.
Paid ($15/month): upload voters' list, view voters on map, filter by poll subdivision, export per-poll voter CSVs, API access for the mobile canvass app.

The voters' list upload is the hard paywall — everything else on the map is free. This matches the actual commercial value: the list is what only the candidate can upload and only their authorized users should see. The historical data is public domain.

### Launch gate for May 1

- All five cities' ward and PS boundaries loaded for the current cycle
- 2018 and 2022 poll-by-poll results loaded and renderable for all five cities
- Free account signup + view-saving works
- Landing page, pricing page, privacy policy, terms of service
- Payment flow works but no upload feature yet (that ships by September 1)

### The September 1 gate

Voters' list ingestion fully battle-tested against:
- Synthetic lists of 5K, 20K, 100K rows
- Actual 2022 lists borrowed from friendly ex-candidates
- Edge cases: condo buildings, rural routes, PO-box-only entries, French addresses in Vanier and Orleans, new developments post-2022 not in your address cache

If ingestion breaks on September 2 for a paying customer, you lose the fall.

---

## Feature 2: Mobile canvass app with block-level issue tagging

### The user problem

Twenty volunteers knocked doors on a Saturday afternoon for Alejandra Bravo in Davenport in 2022. Each went home with a paper clipboard of handwritten notes. The campaign manager spent Sunday evening transcribing clipboards into a Google Sheet. Half the notes were illegible. Nobody followed up on the resident who asked about a specific bike lane installation. The "this house is a strong supporter" flag lived in one volunteer's head and was lost when that volunteer didn't come back next weekend.

Every municipal campaign runs on this workflow. It is catastrophically wasteful. The best tool most ward campaigns use is Ecanvasser at $99/month, which is designed for larger federal-scale teams and has a learning curve that eats the first three volunteer sessions. The rest use paper.

### The core loop

1. Campaign manager opens the web app, draws a turf (polygon on the map) or selects a poll subdivision, assigns it to a volunteer
2. Volunteer opens the mobile app, sees their turf on a map with numbered house pins
3. They walk to house #1. App shows the resident names from the voters' list (if paid tier), suggests a script based on the ward's top three issue tags
4. Volunteer knocks. Three outcomes: no answer, answer, refused. One tap each.
5. If answer: volunteer taps a 5-point support scale (strong support / lean support / undecided / lean against / strong against), optionally adds issue tags (this resident cares about: bike lane / development / transit / garbage / parking / housing / homelessness / taxes / policing)
6. App auto-advances to house #2. Volunteer keeps walking.
7. At end of shift: app uploads sync deltas. Campaign manager sees updated support universe in real time on the web dashboard.

Target: a volunteer should be able to log an interaction in under 8 seconds. Every tap above the minimum loses you a house per block.

### The municipal twist

Issue tags are the differentiator, not voter ID. Every federal tool does voter ID. None ingests structured issue data at the door. At the municipal level, where campaigns are about "what do you think about the bike lane on Bloor" rather than "do you support the Liberal Party," issue tagging is the actual intelligence.

Tags per municipality are configurable but ship with sensible defaults:
- Toronto: bike lane, development, transit (TTC), garbage, parking, housing affordability, homelessness/encampments, policing, taxes, small business
- Ottawa: LRT, bike lanes, development, rural roads, taxes, housing, policing, French services
- Hamilton: LRT/B-Line, development, waterfront, taxes, housing, policing, sewage
- Mississauga, London: similar, customized per local issues

Tags aggregate up to:
- Block level (for canvass packet targeting next week)
- Poll subdivision level (for heatmap rendering)
- Ward level (for candidate messaging and media)

This gives the candidate something they cannot get anywhere else: a data-driven answer to "what does my ward actually care about?" That's gold for debate prep, mailer design, and earned-media pitching.

### Data model

```
turfs               (id, campaign_id, name, geom_polygon, assigned_to_user_id, created_at, status)
households          (id, campaign_id, address, geocoded_point, ps_id, voters_list_id_fk, resident_names)
interactions        (id, household_id, user_id, canvass_session_id, timestamp,
                     outcome ['no_answer'|'answer'|'refused'|'moved'|'deceased'|'wrong_address'],
                     support_level [1-5|null], notes, synced_at)
interaction_tags    (id, interaction_id, tag_key, polarity ['positive'|'negative'|'mixed'])
canvass_sessions    (id, campaign_id, user_id, turf_id, started_at, ended_at, doors_attempted, doors_answered)
```

### Auto-generated walking routes

For each turf polygon, generate an ordered walk sequence using:
1. Group households by block face (same street, same side, between two cross-streets)
2. Within each block face, sort by civic number ascending
3. Between block faces, use a greedy nearest-neighbor walk minimizing cross-street traversals
4. Output as a numbered list and a rendered line on the map

Use OSRM self-hosted for routing (pull Ontario OSM data, ~15GB RAM, one EC2 instance) or Valhalla. Do not use Google Directions API — $5 per 1,000 calls will bankrupt you. For apartment buildings, treat the building as a single "household" with sub-interactions per unit; the walk order stops once at the lobby.

Canvassers hate three things, in order: jaywalking ("this route makes me cross the street four times per block"), dead-ends ("I walked to the end of a cul-de-sac with one house"), and unclear start/end points. Optimize for "hit every door on one side of a block, then cross once, hit every door back." That's worth more than minimum total distance.

### Real-time sync

Supabase Realtime over Postgres LISTEN/NOTIFY is adequate at your scale (5-30 simultaneous volunteers per campaign, 50 campaigns = 1,500 concurrent at peak). If two volunteers log the same household within a 2-minute window, merge both interactions — don't use last-write-wins. The merge rule: keep both interaction records, flag the household with a "multiple canvassers" warning for the campaign manager to review.

Offline-first is non-negotiable. Canvassers in Don Valley basements have no LTE. The app must work for a full 2-hour shift without signal, queueing all interactions to local SQLite, and syncing when signal returns. Design the sync protocol assuming conflicts will happen, not as an afterthought.

### UX priorities

- The "log an interaction" screen is one screen, no scrolling, thumb-reachable on a 6" Android
- The support scale is five buttons with color coding: strong support (dark green) / lean support (light green) / undecided (yellow) / lean against (light red) / strong against (dark red). Not a slider. Not a dropdown.
- Issue tags: three most-common tags for this ward are default-surfaced; full list is one tap away
- Optional notes field, free text, 140 character soft limit. Most canvassers will not use it. That's fine.
- House progress indicator: "34 of 62 doors" at the top. Motivation matters.
- Auto-advance to next house after logging. Back button goes to previous house.
- Day-end summary screen: "You knocked 62 doors, answered 34, found 12 strong supporters. Next turf assigned: Saturday 1pm."

### What not to build in v1

- Phone banking module. Use CallHub. It's mature, CASL/CRTC-compliant, cheap. Integrate via API later.
- Peer-to-peer SMS. Also CallHub.
- Canvasser leaderboards / gamification. Feels good in demos, alienates volunteers who feel surveilled.
- In-app training videos. Campaigns train their own volunteers. Build a support site instead.
- Multi-language UI beyond English. French for Ottawa in v2. Punjabi for Brampton in v3.
- Door-to-door fundraising at the point of canvass. Compliance nightmare — cash handling at the door is a regulated activity and you don't want to touch it.

### The single hardest thing

The "un-ID'd household" handling. A voter you've never interacted with in 2022 or earlier has no baseline. Your app will aggressively try to ID every door. Campaign managers will want a dashboard showing "% of ward ID'd." But volunteers will under-tag because tagging takes time. The tension between comprehensiveness and speed is the product question the whole feature turns on.

Default answer: optimize relentlessly for speed at the door. A 60%-ID'd ward with clean data beats a 95%-ID'd ward with rushed, lazy data. Support-level is required; issue tags are optional-but-encouraged; notes are rare.

---

## Feature 3: Development Application Radar + 311 overlay

### The user problem

Ward 11 University-Rosedale in Toronto has 300+ active development applications at any time. The incumbent councillor's staff gets daily briefings on which applications are moving through planning, which are heading to Committee of Adjustment, which have drawn resident opposition. The challenger has nothing. They learn about the 30-storey tower proposed for their neighbourhood when a ratepayer group tells them at a community meeting, two weeks after the application was filed. By that point the incumbent has already been quoted in the local paper with a position.

This information asymmetry is the structural advantage of incumbency at the municipal level. Federal tools cannot fix it because federal candidates do not care about Committee of Adjustment hearings. You are uniquely positioned to fix it.

### The core loop

1. Campaign manager sets up their ward in the onboarding flow
2. The Radar dashboard shows: active development applications in their ward, upcoming Committee of Adjustment hearings, Ontario Land Tribunal decisions affecting their ward, and 311 complaint clusters by category
3. Each morning (configurable), the candidate gets an email digest: "3 new items in your ward this week"
4. Each item links to a "prep card": what it is, who the applicant is, where it is (pin on map), the planning history, adjacent properties, and suggested talking points
5. Canvass app integration: when a canvasser approaches a household within 200m of a hot development application, the script auto-suggests asking about it

### The scrapers — the hard part

You're maintaining ongoing scrapers against civic portals. This is the dominant ongoing engineering cost of the feature and the reason it's defensible.

**Toronto Application Information Centre (AIC).** JavaScript-heavy React frontend, session-based, no API. Use Playwright with persistent cookies. Scrape the search-by-ward endpoint nightly. Fields: application number, type, status, applicant, address, ward, planning district, ward councillor, date filed, last update, hearing dates, links to attached documents. Expect the frontend to change without notice twice a year — budget re-write time. Store raw HTML alongside parsed records so you can re-parse historically if your parser breaks.

**Committee of Adjustment (Toronto).** Separate portal, separate scraper. Minor variances and consents. Fields: file number, applicant, address, ward, hearing date, decision status. Hearings are public; decisions are posted within a week.

**TLAB (Toronto Local Appeal Body).** Appeals of Committee of Adjustment decisions. Small volume but high political significance — these are the fights that dominate ward-level politics.

**Ottawa DevApps.** Arcgis-based portal, somewhat better-structured, use httpx + BeautifulSoup. Fields similar to Toronto.

**Ottawa Committee of Adjustment.** Similar scraper pattern.

**Ontario Land Tribunal via CanLII.** CanLII has an RSS feed for OLT decisions. Parse RSS, filter for decisions affecting your target municipalities, cross-reference addresses to ward polygons.

**Mississauga, Hamilton, London.** Each has its own portal. Build these in v1.1 after Toronto and Ottawa are stable. Don't try to ship all five cities' scrapers at launch.

### 311 overlay

Toronto 311 Service Requests is a Socrata API dataset. Request types include: "Garbage Collection", "Bulky Item", "Noise Complaint", "Road Maintenance", "Pothole", "Park Maintenance", "Street Light Out", "Graffiti", "Illegal Dumping". Geocoded to intersection or FSA. Pull nightly deltas.

Ottawa 3-1-1 is available via CKAN. Mississauga and Hamilton have partial open-data 311 datasets. London is limited.

Aggregation: cluster 311 requests by polygon (polling subdivision is the natural unit). Compute:
- Top 3 request categories per PS over the last 90 days
- Trend: is garbage complaints up 40% in this PS vs. citywide?
- Hotspots: single-address addresses with 10+ complaints in 90 days (usually a known problem building)

The canvass script integration is where this becomes magic. A canvasser knocking on Bathurst St learns that the top 311 complaint on this block is "Illegal Dumping" — opens the conversation with "I've been hearing from neighbours about the dumping issue on this street, what are you seeing?" instead of a generic pitch. This is the moat.

### Data model

```
development_applications  (id, source_portal, external_id, municipality_id, ward_id, address, geocoded_point,
                           application_type, applicant_name, status, filed_date, last_updated, scraped_at, raw_data_jsonb)
development_hearings      (id, application_id, hearing_body ['coa'|'tlab'|'olt'|'council'], scheduled_date, outcome, decision_summary)
311_requests              (id, source_portal, external_id, municipality_id, ps_id, request_type, status, created_date, closed_date, geocoded_point, raw_data_jsonb)
311_aggregates_daily      (date, ps_id, request_type, count, seven_day_trend, ninety_day_trend)
ward_alerts               (id, campaign_id, alert_type, severity, subject, body, link_url, created_at, seen_at)
```

Store raw JSONB from every scrape. When the scraper parser breaks (and it will), you want the ability to re-parse history.

### The briefing email

Daily email sent at 7am local time (respect user timezone setting). Structure:

> **RidingPulse Ward Brief — Ward 11, Friday September 18**
>
> **3 new items in your ward this week:**
> - A 15-storey mixed-use proposal at 456 Spadina Ave was filed Tuesday. Applicant: Urban Capital Developments. This is a rezoning from residential to CR3 — significant height variance.
> - Your ward has seen a 32% increase in "Illegal Dumping" 311 complaints over the last 30 days, concentrated in PS 23-31 (Chinatown West). Citywide trend is flat.
> - The OLT ruled Tuesday in 123 College St, dismissing a neighbour appeal. Development proceeds.
>
> **Upcoming this week:**
> - CoA hearing Thursday 10am: 789 Bathurst minor variance
> - Council committee meeting Friday 2pm, Agenda item 14: Affordable Housing Incentive Program renewal
>
> [See full dashboard] [Unsubscribe] [Change timezone]

This email is the product for campaign managers who never log in. Most campaign managers will consume 80% of the feature's value via email and the other 20% via the web dashboard when they're preparing for a specific event.

### What not to build in v1

- Sentiment analysis on development applications ("how controversial is this?"). Too noisy to be useful.
- AI-generated talking points beyond a simple template. Let the candidate write their own position.
- Integration with every municipality's portal. Toronto and Ottawa only for v1. Mississauga, Hamilton, London in v1.1.
- Predictions about which applications will be approved. You don't have the training data and the predictions will be wrong in politically costly ways.
- Ratepayer association and community-consultation tracking. Related but separate feature (see v2 roadmap).
- Zoning-bylaw semantic understanding. If an application involves "variance from Section 10.10.40.40 of Zoning Bylaw 569-2013," render it as a link to the bylaw, not as parsed meaning.

### Scraper operations

Deploy scrapers to Fly.io or Railway, one process per portal. Each scraper:
- Runs once daily on a schedule
- Writes results to Supabase
- Emits metrics to your observability stack (count of records processed, count of new records, duration, failure mode if any)
- Has a dead-man alarm: if no successful run in 36 hours, page you

Build a scraper status dashboard at /admin/scrapers showing last successful run per source, records ingested, recent failures. This is for you, not customers, but you will need it weekly.

Budget: 15-20% of ongoing engineering capacity for scraper maintenance after launch. When AIC breaks during a high-profile development fight, you have hours to fix it, not days.

---

## Feature 4: Sign logistics with Ontario bylaw compliance

### The user problem

Signs consume 30-40% of a council campaign budget — for a $50K campaign, that's $15-20K in cardboard and installation. The workflow today: campaign manager keeps a Google Sheet of sign locations (resident name, address, date requested, date installed, date to be removed). Volunteer drives around with a pickup truck. Resident texts "can you come fix my sign, it fell down." Nobody knows which volunteer installed it, nobody knows where the spare signs are, nobody knows which signs need to come down on November 1 at 9pm per Toronto bylaw (failure to remove = fine per sign).

Every campaign runs this workflow. Every campaign runs it badly. This is the "boring but universal" feature.

### The core loop

1. Resident requests a sign via a public form on the campaign's website (hosted by RidingPulse, branded to the candidate)
2. Request appears in the campaign manager's dashboard with geocoded location
3. Manager assigns the installation to a volunteer with available truck-day capacity
4. Volunteer opens mobile app, sees assigned installations for today, drives route in optimized order
5. On install: volunteer takes photo of installed sign, confirms location, taps "installed"
6. Sign enters the "deployed" state with tracking: installed date, installer, photo
7. Weekly automated check-in: volunteer re-visits N random signs per week to confirm still up, photos saved
8. On post-election recovery: all deployed signs become a pickup route, assigned to volunteers, recovered with photo confirmation
9. Per-municipality bylaw compliance rules run in the background and surface warnings: "Toronto signs must come down by 9pm October 29, 2026. You have 47 deployed signs. Assign recovery routes now."

### Per-municipality bylaw rules engine

Ontario has no unified sign bylaw. Each municipality has its own rules about window (when signs may be placed), location (public property: no; private property with consent: yes; road allowance: depends; utility poles: no in most), size (Toronto: 1.2 m² max), and removal deadline (typically 72 hours after voting day).

Hardcode the rules per municipality as a versioned table:

```
sign_bylaws          (id, municipality_id, cycle, rule_key, rule_value_jsonb, effective_from, effective_to, source_url)

Example rules:
- toronto:placement_window_days_before = 25
- toronto:max_sign_area_m2 = 1.2
- toronto:removal_deadline = "2026-10-29 21:00 EDT"
- toronto:public_property_allowed = false
- toronto:road_allowance_allowed = "with_deposit"
- toronto:utility_poles_allowed = false
- ottawa:placement_window_days_before = 60
- ottawa:max_sign_area_m2 = 0.56 (for most signs)
- ...
```

Review and refresh for the 2026 cycle by April 2026 (before launch). City bylaws change. Confirm against each municipality's current bylaw, not the 2022 version. Maintain a changelog with source URLs.

### Data model

```
sign_inventory        (id, campaign_id, quantity_ordered, quantity_on_hand, cost_per_sign, storage_location)
sign_locations        (id, campaign_id, address, geocoded_point, requester_name, requester_contact,
                       consent_obtained_bool, property_type ['private_residential'|'private_commercial'|'road_allowance'],
                       requested_at, status ['requested'|'assigned'|'installed'|'recovered'|'damaged'|'removed'])
sign_events           (id, sign_location_id, event_type ['installed'|'rechecked'|'repaired'|'reported_down'|'recovered'],
                       performed_by_user_id, occurred_at, photo_url, notes)
sign_routes           (id, campaign_id, route_type ['install'|'recheck'|'recovery'], assigned_to_user_id,
                       scheduled_for, status, optimized_order_jsonb)
bylaw_warnings        (id, campaign_id, warning_type, severity, subject, body, triggered_at, acknowledged_at)
```

### The bylaw warnings are the killer feature

Most campaign managers don't know Toronto's sign removal deadline is 9pm October 29. They find out when a bylaw officer leaves a ticket on one of their deployed signs on November 1. Auto-surface the deadline with a countdown 7 days out, 48 hours out, 24 hours out. Generate the recovery route automatically. Make compliance impossible to miss.

Similar warnings:
- "You have 12 signs on road allowance in Toronto without recorded deposits. Toronto requires a $15 deposit per road-allowance sign."
- "You have 3 signs on utility poles. Toronto prohibits this. These signs risk removal by Hydro."
- "Ottawa's placement window opens September 4, 2026. You have 60 signs marked for installation — do not place before this date."

### What not to build in v1

- Per-sign cost tracking beyond inventory-level. Campaigns care about budget totals, not per-sign unit costs.
- Sign design / printing integration. Campaigns use local print shops. Stay out of it.
- Competitor sign tracking ("how many signs does the incumbent have?"). Tempting but petty, and the data is noisy.
- QR codes on signs linking to the candidate website. Nice to have, campaigns can do this themselves on their printed signs.
- Public-facing "find a sign near you" map. Feels cool, no user value.

### The integration with issue tagging

Sign requests are a signal. A resident who requests a lawn sign is a strong supporter. When the sign request form submits, auto-create an interaction record in the canvass database with support_level = 5 (strong support), source = "sign request." This quietly upgrades the canvass data without requiring separate entry.

---

## Feature 5: Slate coordination workspace with MEA compliance guardrails

### The user problem

Progress Toronto endorsed 9 council candidates in 2022 and elected 5 new councillors. The slate's operational reality: 9 separate campaigns, 9 separate bank accounts, 9 separate volunteer pools, 9 separate donor lists, 9 separate compliance obligations. Coordination happens via shared Google Docs, a WhatsApp group, and occasional all-hands meetings at the Labour Council office. Donor deduplication ("has this person donated to more than one slate candidate?") happens in a spreadsheet somebody updates weekly, maybe. The $5,000 aggregate cap across the slate is enforced retroactively, which means compliance surprises in December when the audits come in.

The slate director — the one person at Progress Toronto or ABC Toronto or Labour Council responsible for all 9 campaigns — has no tool. They have a Gmail inbox and a to-do list. This is the person you are selling to. One buyer, 10-25 deployments, price that reflects it.

### The core loop

1. Slate admin creates a slate organization, invites candidate campaigns
2. Each candidate campaign opts in — they retain full control of their own data, but share specific fields with the slate (endorsement status, volunteer list, donor list)
3. Slate admin dashboard shows: all candidates with latest polling/canvass status, cross-ward volunteer availability, donor deduplication, shared event calendar, joint messaging library
4. When a donor contributes to a slate candidate, the system checks cross-candidate aggregate; if approaching $5,000, flags; if at cap, blocks additional contributions to other slate candidates
5. Weekly: slate admin sees a digest — "Progress: Candidate A is 200 doors behind plan, Candidate F has hit fundraising target, we need to shift volunteers"

### Permissions model

This is the hardest architecture question in the whole product. Four roles:

- **Candidate admin**: full access to their own campaign's data, no access to other campaigns' data
- **Slate admin**: read access to aggregated slate data, explicitly configured access to per-candidate data
- **Shared volunteer**: can canvass for any candidate in the slate they're approved for, sees only the turf they're assigned
- **Super admin (you)**: support role, audit-logged access

Use Supabase Row Level Security. Every query against canvass or donor data filters by campaign_id, with an explicit slate-visibility flag if the campaign has opted in. Default: nothing is shared. Slate admin sees counts and aggregates; sees names only where the candidate has opted in.

Data sharing is configurable per-candidate, per-slate, per-data-type. A candidate can be in a slate but choose not to share their donor list while sharing their volunteer list. Let candidates retain maximum agency; the slate coordination is additive, not reductive.

### The donor deduplication engine

This is the compliance-critical piece. MEA rules:

- $1,200 max per individual contributor to any single candidate (Toronto mayor exception: $2,500)
- $5,000 aggregate max per individual contributor to candidates on the same council

Engine requirements:

1. Global donors table, unique on normalized (first_name, last_name, email, postal_code)
2. On every contribution intake, compute per-candidate total and slate-aggregate total
3. Warnings at 80% and 95% of each cap
4. Hard block at 100% of each cap: the payment flow refuses the contribution with a clear explanation
5. Return-of-excess workflow for cases where multiple contributions land at the same cycle: system flags the order they arrived, the candidate's treasurer approves the return

```
donors                 (id, normalized_name, primary_email, primary_address, primary_postal_code)
donor_aliases          (id, donor_id, alt_name, alt_email, alt_address)  -- for matching variations
contributions          (id, donor_id, candidate_id, amount, currency, method, contribution_type ['monetary'|'in_kind'], timestamp, form4_reported)
contribution_rejections (id, attempted_donor_id, attempted_candidate_id, attempted_amount, reason, rejected_at)
```

Matching is imperfect. "John Smith" in Toronto is not unique. Use fuzzy matching: normalized name + email OR normalized name + postal code prefix + address fuzzy-match. Surface probable matches for human review; never auto-merge without review above a confidence threshold.

### Form 4 export

Each candidate at filing time (January 2027) needs a Form 4 (Candidate Financial Statement). Automate the draft:

- Ingest all contributions from the database
- Classify as monetary / goods or services / fundraising function
- Compute totals per bucket
- Pre-fill the form with the known data
- Export as PDF matching the Ministry of Municipal Affairs template
- Flag items requiring human judgment (in-kind valuation, unusual transactions, etc.)

The candidate still signs. You don't file for them. But you turn 12 hours of accountant time into 2 hours of review time.

### Toronto Contribution Rebate Program receipts

Toronto's rebate program issues rebates of up to $1,000 per eligible contribution to the contributor. The candidate must be opted in (there's a choice at nomination). Contributions from Toronto residents to opted-in candidates are rebate-eligible.

Automate the receipt generation:
- On contribution, if candidate is opted in and contributor is a Toronto resident giving >$25, generate a standard rebate receipt
- Receipts are PDF, sent to contributor by email with the candidate's campaign branding
- Maintain a ledger of issued receipts for the candidate's financial statement

The Toronto program is currently under review and may change. Design the receipt generator as a configurable template, not hardcoded.

### Shared volunteer pool

A volunteer signs up with the slate once, opts in to which candidates they'll canvass for, and can be assigned turf in any of those candidates' wards via the mobile canvass app. Individual campaigns retain approval authority — no candidate is forced to accept a slate volunteer they don't want — but the default is open.

This is a massive efficiency gain over the current workflow where each campaign recruits separately. A Labour Council volunteer who knocks in Ward 9 on Saturday morning and Ward 13 on Sunday afternoon is now trivially possible. Today it requires two separate sign-ups and two separate training sessions.

### Messaging library

Slate admin maintains a shared bank of:
- Endorsement language (how do we describe our endorsement of this candidate?)
- Issue position statements (slate position on housing, transit, taxes)
- Event language (joint GOTV events, fundraisers)
- Attack lines (where the slate is positioning against a common opponent)

Each candidate can pull from the bank and customize. This prevents the "9 candidates, 9 slightly different positions on the same issue" problem that lets opponents wedge the slate.

### Data model additions

```
slates             (id, name, description, cycle, organizing_body, admin_user_id)
slate_memberships  (id, slate_id, campaign_id, status ['invited'|'active'|'withdrawn'],
                    data_sharing_config_jsonb, joined_at)
shared_volunteers  (id, slate_id, user_id, approved_campaigns_array, joined_at)
message_library    (id, slate_id, category, title, body, tags_array, updated_at)
```

### Pricing

This feature is not $15/month. Slate tier is a flat fee:
- 3-5 candidate slate: $2,500 for the cycle
- 6-15 candidate slate: $5,000 for the cycle
- 15+ candidate slate or mayoral coalition: $10,000-15,000 custom

This is where margin lives. Slates have budgets ($5,000 is a rounding error against a coordinated Progress Toronto spend). The volume of data, the compliance stakes, and the custom onboarding justify the pricing. You can have 5 slate deals that generate more revenue than 200 individual ward campaigns.

### What not to build in v1

- Full CRM functionality. Slates aren't CRMs. They coordinate campaigns that have CRM functionality.
- Public-facing slate endorsement pages. Slates have websites. Don't clone them.
- Polling aggregation across the slate. Slates run private polls; the data is owned by the slate, not something you aggregate.
- Multi-slate comparison ("how is Progress Toronto doing vs ABC Toronto?"). Two customers should not see each other's data even at aggregate level.
- Integration with third-party advertiser spending. TPAs are legally separate from candidates under MEA; crossing that line creates compliance exposure you don't want.

### The single hardest thing

The data-sharing permissions model. If you get it wrong and a candidate's donor list leaks to their slate-mate, the slate is dead, the candidate is dead, and you're sued. If you get it too restrictive, the slate doesn't actually coordinate and the tool is useless. Spend disproportionate design time here. Default to minimum sharing. Let candidates explicitly grant additional access. Log every cross-campaign query for audit.

---

## How these five features reinforce each other

Feature 1 (voters' list + heatmap) is the free top-of-funnel. Every municipal candidate lands there the day they consider running.

Feature 2 (canvass app) is the daily-active-use retention. Once a campaign is canvassing, they log in every day.

Feature 3 (Dev App Radar + 311) is the differentiation. When a candidate compares RidingPulse to NationBuilder or Ecanvasser, this is the feature that decides the purchase.

Feature 4 (sign logistics) is the "I didn't know I needed this until I tried it" delight. Low expectation going in, highest NPS coming out.

Feature 5 (slate workspace) is the enterprise tier that makes the unit economics work.

Together they form a stack where a single candidate moves from free viewer → paid individual campaign → engaged canvass user → differentiated by ward intelligence → coordinated with their slate. Each step has a clear value trigger and a clear pricing step.

If you cut something, cut from within each feature (smaller scope) rather than cutting a feature entirely. Feature 4 is the most cuttable at the feature level if week 7 looks bad — the others all reinforce the core value proposition in ways that break if any is missing.

---

## The unifying principle

Every feature takes an existing workflow that municipal campaigns do badly in Excel or on paper, and makes it one order of magnitude easier. Not ten orders — one. Canvassers still knock doors. Signs still get installed. Slates still coordinate. The work doesn't change. The tooling does.

This is why the product wins: it doesn't ask the customer to change what they do, just how they do it. A 60-year-old campaign manager who ran Barbara Hall's 1994 mayoral does not want to learn NationBuilder's automation rules. They want the clipboard to become a phone, the spreadsheet to become a map, and the sign deadline to stop sneaking up on them. Ship exactly that.