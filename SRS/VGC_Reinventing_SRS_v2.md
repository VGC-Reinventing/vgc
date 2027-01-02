# VGC Reinventing — Software Requirements Specification

> **Version 2.9 · 2026 · Confidential**

---

## Document Revision History

| Version | Date | Summary |
| --- | --- | --- |
| 1.0 | 2025 | Initial release |
| 2.0 | 2026 | Design review incorporated: free-plan tech constraints; under-18 registration; marketplace escrow wallet; manual session verification replacing timed OTP; universal paid voting; revised contract penalty; admin security; DPDP compliance; logic fixes across all sections |
| 2.1 | 2026 | Second review pass: mobile number made optional at registration; guardian email-only verification; minor account guardian link made historically inert at age 18; active marketplace orders addressed in account closure; auto-settlement escrow split trigger corrected; Entry Type field wording clarified; Platform Outflow Reason/Remark visibility made per-entry toggle; hardcoded formula coefficient (10) documented; public group post visibility restricted to logged-in members; stale cart rule added; two Pioneer Candidacy items formalised; multi-way election tie resolution clarified; session auto-end (4 hours past scheduled end) added; contract budget field locked post-listing; force-close escrow disposition rule added; Backup Admin trigger defined (login inactivity + Vacation Mode); contract applicants notified on deadline expiry; ticket re-visibility after post-auto-hide amendment |
| 2.2 | 2026 | Free-plan implementation strategy formalised (no functional changes): §1.4.1 extended with the architectural rule that **no feature depends on a XANO scheduled/background task** — all time-dependent behaviour is achieved via lazy evaluation on read, with an optional free external cron for push-only notifications; in-app notifications delivered via client polling (XANO Realtime is paid); email sent inline with optional external provider for volume; Cloudinary for heavy media. §4.7 and §17 updated to specify on-demand computation of L_invest and amortised values instead of a nightly batch. |
| 2.3 | 2026-06-11 | §8.7 simplified: removed monetisation consent step at abandonment. Abandoned blog records are retained in the backend for audit purposes; VGC Admin has full discretion over abandoned content without requiring prior member consent. Member is shown a plain disclaimer before confirming abandonment. |
| 2.4 | 2026-06-27 | §14.3 extended: contract applicants may optionally submit a proposed price (counter-offer in VGC Points) and a proposed completion date alongside their pitch. These are visible to the Giver when reviewing applications. Both fields are optional — omitting either means the applicant accepts the Giver's posted budget or requested date. |
| 2.5 | 2026-06-28 | §14.11 added: Contract Application Chat. Private 1-to-1 messaging between a Giver and each individual Applicant, accessible before assignment to clarify requirements and negotiate terms. Chat thread becomes read-only once the application is assigned or rejected. |
| 2.7 | 2026-08-16 | §14 rewritten against `VGC_Contract_Feature_SRS_v1.0`: the two-stage Opportunity → Contract flow, with applications carrying no terms and a Giver-initiated Request Detailed Proposal gating who may propose (§14.3); proposal revision history; request-changes and decline; Candidate withdrawal; Opportunity drafts and lazy expiry; completion submissions carrying evidence; and an audit trail. §14.12 records what v1.0 was deliberately not followed on, and why. §1.3, §18 Phase 15 and §19 corrected — all three still described the two contract types deleted on 2026-08-12. |
| 2.6 | 2026-08-12 | §2.6 added: Interest Sector and the sector home screen. Members choose one of Gaming, Education or Farming; the home screen shows the core features to everyone plus only the chosen sector's. Explicitly a display filter, not an access control — §2.6.3 states the non-enforcement rule, because a reader who assumes otherwise would build a permission check the platform does not have. |
| 2.9 | 2026-08-27 | §9.4.1–9.4.2 added: a loan can only be approved when the Admin INR balance *exceeds* the disbursement, and approval now writes its own Platform Outflow expense rather than relying on the Admin to log one — closing the one payout that debited nobody. §17 corrected as a direct consequence: `I_loan` is no longer subtracted from D, because disbursements now arrive inside `I_expense` and subtracting both deducted every disbursed rupee twice. §8.7 extended: abandoning a blog deactivates its Revenue Generator ticket (sale stops), deletes the blog from every saved list, and notifies Admin; the ticket-holder refund gap is recorded as an open item. §7.4.1 added: group description is editable after creation by Admin/Co-Admin, name/sector/type stay write-once. |
| 2.46 | 2026-09-29 | §3.7.1/§13.2.1 (owner): **investment instalments are paid from both INR pools** — 20% from the INR PTS Pool and 80% from the INR Spendable Pool. A pool that cannot give its share is covered by the other; if both together cannot cover it, the instalment is still paid in full (investors are always repaid) and the remainder is recorded against the Spendable Pool, which may go negative. Supersedes 2.28's Spendable-first/PTS-fallback for investment payouts (Admin's mark-paid action and Investment Payout expenses both use it). Same day, the owner's member-by-member review cleared non-genuine test entries (see the review log) and recorded Vishal's real funding of Varun's six loans as six investments (₹52,600: 8% four-instalment plan under ₹5,000, 10% plan above), each dated to its loan. |
| 2.47 | 2026-09-30 | Blog (owner): **members can flag a published blog to VGC Admin**, alongside like/dislike. Reasons: spam, offensive, misleading, copied, or something else (a note is required for "something else"). One flag per member per blog; the author cannot flag their own blog; a Revenue Generator blog can be flagged only by ticket holders; a member may withdraw their flag while the blog is up. Admin is notified of every flag. When a blog's active flags reach **7% of all member accounts (secondary accounts included), rounded up, or 7 — whichever is higher** (7 today, with 20 accounts), it is **taken down automatically** — the same effects as an Admin takedown (hidden from the feed, RG ticket stops selling, ticket holders keep read-only access, author notified); points the blog already earned are not touched. Admin reviews flags under Blog Review → Flagged and can **dismiss** them (blog stays up) or **restore** a taken-down blog; both clear the flags, which are kept for the record. Flag counts are Admin-only. Same day: members have a profile **UPI ID** (pre-filled wherever their own payout UPI is asked, editable per request) and a **profile photo** (shown on their profile, group posts and members, and transfer screens). |
| 2.48 | 2026-09-30 | §3.6 Token surrender (owner): **tokens are held when the request is made** — they leave the member's wallet at once (a request needs the tokens to be there) and wait in VGC Admin's token wallet, **counted as the member's in the PTS rate** (like every other escrow) until the request ends. **Mark paid** keeps them with VGC Admin and pays out exactly as before (PTS Pool first, spread to Spendable). **VGC Admin can reject** a pending request with a reason the member sees; **the member can cancel** their own pending request. Either way the held tokens go straight back. New status: cancelled. Requests made before this rule hold nothing and still debit at payment. |
| 2.49 | 2026-10-01 | Contracts (owner): the twelve contract categories are replaced by **five plain types** — *Get a task done* (moving, repairs, cleaning, delivery, errands), *Make or fix something* (design, code, bug fixing, videos, writing, handmade items), *Learn or get advice* (tutoring, coaching, skills, ideas), *Join or team up* (game partners, trips, events, company), *Care or support* (looking after someone, sitting, day-to-day help). Stored in `contracts.sector`; older categories map onto them for display and filtering, and the six existing contracts were moved over. **Posting a contract is one question per screen**: type → "in a few words, what do you need?" (the title, with an example for the type) → details (with prompts for the type) → budget → dates → optional conditions and private notes → review, then Publish or Save as draft. Browse filters by the five types as chips. |
| 2.50 | 2026-10-02 | Contracts (owner): **every proposal commits to a delivery date** (required; pre-filled with the Giver's requested date; an older proposal accepted without one takes the Giver's date). **A Taker still "assigned" at the end of the day after the agreed delivery date has defaulted** (Indian calendar days): status `defaulted`, the escrow returns to the Giver in full, the Taker receives nothing, both are notified. Safeguards: the Taker is reminded the day before and on the day; **only the Giver can extend the date**, later only and only before a default (the original date is kept); **defaults are listed on the Taker's public profile**. Enforced lazily whenever contracts or a profile are read (no scheduled tasks). |
| 2.51 | 2026-10-02 | Marketplace (owner): **five plain shelves** replace the eight gaming categories — *Classes & coaching*, *Gaming*, *Things to buy*, *Services*, *Blogs & digital* (renamed in place: Courses, Gaming Gear, Collectibles, Esports Services, Blog Tickets; Digital Goods, Apparel and Art & Design retired). System listings now file themselves: blog reader tickets under Blogs & digital, season and voting tickets under Gaming (they had no category before). The **Market home shows a "New this week" row and one sideways row per shelf with "See all"**; a shelf chip or See all shows that shelf as the full grid. |
| 2.52 | 2026-10-02 | Marketplace (owner, supersedes 2.51's shelves): shelves by **what the buyer gets** — *Physical goods*, *Digital goods*, *Services* (a person's skill or expertise) — the only three a member can propose under; plus **VGC System Generated**, where the system files every ticket it issues (season, event, voting, blog reader) and members cannot list. *New this week* stays on top. Items moved: Dinner Set → Physical; WoW 60 Days Gametime → Digital; Vishal Sir's Tuition, Kalam Kala, Gujarati Medium → Services; Casual, Farmer, WoW Player and the blog ticket → VGC System Generated. |
| 2.53 | 2026-10-02 | Marketplace (owner): inside a shelf, **one toolbar** — search the shelf, sort (Newest · Price ↑ · Price ↓ · Most bought, from each item's sales count), and a **Filters** bottom sheet (price range, how you get it, one-time or pass, seller, tags, in stock) with removable pills for active filters. **Hidden tags**: a proposer may add up to 8 optional tags (lowercase, no #); Admin sees them when reviewing; they are copied to the listing, which the proposer can re-tag directly. Tags are never shown on cards; they are matched by the shelf search, the shelf's Tags filter, and the app-wide search (`tags_text`). |
| 2.54 | 2026-10-02 | Marketplace (owner): the member page is **My shop** (propose + manage listings; each half folds, opened per Marketplace tile). **Proposing is step by step and the shelf drives the questions**: Physical goods → sell or rent (delivery is physical); Digital goods → a one-off sent digitally; Services → how it is delivered (in person · online live · remote) and how people pay (one job · pass for N days · one session · pack of N uses). Then name & description, photo/details/tags, stock & delivery time (quick choices 1/3/7/15/30 days or custom, ≤90), price & share with what the seller receives per sale (and its rupee value), buyer questions pre-filled per shelf, and a preview before sending. Blog-ticket proposals skip the shelf questions and file on VGC System Generated. Accepted proposals link to Manage listing with live stock. |
| 2.75 | 2026-10-04 | §12 Education phase 4, **tests that pay points** (owner): a teacher sets a test — on a topic, or as part of one of their courses — step by step (Basics → Questions → When & seats → Review). Questions are **multiple choice** or **exact answer** (marked automatically, case-insensitive) or **written** (marked right/wrong by the teacher); **each carries VGC Points paid to every student who answers it correctly** — no marks. Setting the test **holds total points × seats** from the teacher's points (counted member-side in the rate); what is not won returns to the teacher. Free, or paid with a **ticket** in tokens (one per student; **90% teacher / 10% VGC Admin**, released when the test settles). **No VGC Admin review.** Each student gets **one attempt** within the open window, with an optional time limit (handed in automatically when time runs out); answers and results stay hidden until the test closes. **Written answers still unmarked 3 days after closing count as correct** (blank ones don't). The test settles — points paid, remainder returned, ticket money released — at that deadline or as soon as everything is marked; then everyone sees the **results table** and their answers against the correct ones. Tests are listed on topic and course pages and in the teacher dashboard. |
| 2.76 | 2026-10-04 | §12 Education, **six areas** (owner): like the market's three shelves, every topic sits under one of six broad areas that between them cover anything anyone teaches — **Studies** (school subjects, exams, languages), **Professional Skills** (computers, business, trades, finance; renamed from "Work & money" the same day), **Creative** (art, crafts, music, writing), **Body & mind** (fitness, yoga, sport, health), **Everyday life** (cooking, home, speaking, parenting), **Games** (video games, esports); no "Other". They replace the ten earlier categories everywhere (topic filters, Admin's new-topic category). Teaching a course now starts with **What will you teach?** — the six area cards — then **Which topic?** showing only that area's topics, with a box to type a new one (it joins the chosen area). The 20 starter topics were moved into the six areas. Separately, on **Your interest**, double-tapping a card chooses and saves it. |
| 2.77 | 2026-10-04 | §12 Education, **teacher-set split** (owner): the 90/10 split is no longer fixed. The teacher sets **their share in percent** when proposing a course (Price & seats step, starts at 90; covers the course pass and session tickets) and when setting a paid test. **VGC Admin always keeps at least 2%**; the teacher's share is at least 1%. VGC Admin sees the proposed split when approving a course and may change it (within the same limits) before listing. Tests have no Admin review, so the teacher's split stands. Session payouts and test settlement use each course's or test's own split. |
| 2.78 | 2026-10-04 | Marketplace & tickets (owner): **system-generated tickets** (season/event passes, blog reader, course, session, test and election tickets) are **not shown on the marketplace or in search**; they are bought **where they are used** — a test seat on the test page (also before it opens), a blog reader ticket on the blog — with a confirm-and-pay box that unlocks at once (not enough tokens → a link to the wallet). The Education screen lists **open and upcoming tests** from every topic. Admin **Proposals** is organised like Declarations: Items / Courses, then Pending / Accepted / Rejected (+ Changes asked / Withdrawn when present). |
| 2.79 | 2026-10-04 | §12 Education, **edit a test until it opens** (owner): the teacher edits everything — title, topic/course, instructions, questions, times, seats, price, split — until the opening time, then it locks. Changing points or seats **holds the extra or returns the difference at once** (refused if the teacher lacks the points). **Once anyone has paid for a seat**, the entry price and split are fixed and seats can't go below the seats paid for. If the open or close time changes after a seat is paid, **every seat holder is notified** with the new times. |
| 2.80 | 2026-10-05 | §12 Education, **tests inside a course** (owner): the teacher chooses who a course test is for — **Included for course students** (default: course pass holders take it free, anyone else pays the entry price if any), **Course students only** (only pass holders; no ticket), or **Separate** (everyone pays the entry price, pass holders too). Standalone tests work as before (everyone pays the price, if any). A test inside a course takes the course's topic; a course without a topic gets a clear message. |
| 2.81 | 2026-10-05 | §12 Education, **cancel a test** (owner): the teacher may cancel a test any time before it opens. Every paid seat is **refunded in full** to its buyer automatically, the points held for the test return to the teacher, the seat ticket comes off sale and each seat holder is notified. A cancelled test is no longer listed; its page says it was cancelled. |
| 2.82 | 2026-10-05 | §12 Education, **shared seats** (owner): a course's seat number is the capacity of **every session** — the people in a session are the course pass holders plus that session's single-ticket holders. A single-session ticket sells only while its session has an empty seat; the course pass sells only while **every session still ahead** has one ("No seats left." otherwise). Seats freed by refunds or cancellations become available again. |
| 2.83 | 2026-10-05 | §12 Education fixes from the Vishal Sir's Tuition review: a topic page with a listed course no longer fails to load; an **exact-answer key may list several accepted answers separated by commas** (capitals ignored); the **course pass and single-session tickets are paid on the course page** (no trip to the marketplace); the course description is **folded to a preview** so the pass is reachable. |
| 2.84 | 2026-10-05 | §12 **Community Classroom** (owner): the Education interest's page is **Community Classroom** (as Community Games is Gaming's) — where members teach sessions on their topics and others attend. The interest itself stays **Education** (Gaming · Education · Farming). Like the market's shelves, its page shows the **six areas as shelves of live classes** (courses on sale, each with its topic, teacher, seats and price); an empty area is one line inviting the first class. **Topics with nothing in them are no longer listed** — a topic appears through its classes (its own page still compares teachers). Open tests, your classes and followed topics stay on top; search covers classes, topics and teachers. Teachers still pick from every topic (or name a new one) when proposing. |
| 2.85 | 2026-10-05 | §12 Community Classroom **taxonomy** (owner): everything anyone can teach or learn sits in three buckets — **Intellect** (what we think: *Brain & Books* — Science & Nature, Math & Logic, Languages & Reading; *Culture & Society* — History & Stories, Civics & Law, Social Studies), **Action** (what we make and do: *Tools & Tech* — Digital World, Trades & Building, Business & Finance; *Arts & Expression* — Visual Arts, Performance, Communication) and **Existence** (how we live and interact: *Life & Self* — Home & Survival, Mind & Growth, Relationships; *Body & Play* — Physical Fitness, Sports, Strategic Games). Six areas replace the earlier six; every topic sits under an area **and a subject**. Tie-breaks: physical geography → Science & Nature, human geography/economics → Social Studies; algorithms → Math & Logic, building apps → Digital World; craft as art → Visual Arts, carpentry → Trades & Building; speaking/writing to an audience → Communication, one-to-one/family/leadership → Relationships; business money → Business & Finance, personal money → Home & Survival; eating for fitness → Physical Fitness, cooking → Home & Survival. Teaching a class: **area → subject (required) → topic** — an existing one, or a **new topic the teacher names** (a course's is created when Admin approves it; a test's at once, joining an existing topic of the same name). The page shows the three buckets, each with its two area shelves of live classes, each class labelled with its subject. |
| 2.86 | 2026-10-05 | §12 **Search tags** (owner): a teacher adds up to 8 tags when proposing a course and when setting (or editing) a test — words people might search for. Community Classroom search matches class names, topics, subjects, teachers and tags; the app-wide search now also returns **Classes** (courses on sale) and **Tests** (open), matched by name, tags or topic. |
| 2.87 | 2026-10-05 | §12 **Education mirrors Gaming** (owner): Topic ≈ Game (the hub), Course ≈ Season (a teacher's programme with a course pass), Session ≈ Event (dated, own ticket, own description). Each session has a required rich **"What this session covers"**, shown on the course and session pages **before anyone pays**; the teacher edits it until the session starts. **Tests belong to a topic and may also belong to one of the teacher's sessions** — listed under that session on the course page and on the topic page; for an *Included* or *Students only* test, the course pass holders **and that session's ticket holders** count as students. |
| 2.88 | 2026-10-05 | §12 **The course pass covers everything linked to the course** (owner): every session, the tests the teacher includes, and any **reader-ticket blogs the author includes in the course** (the author picks one of their own courses on the blog's page; course pass holders then read it free; everyone else still buys the reader ticket). The course page lists them under **Reading**; a locked blog says it is free with that course's pass and links to it. A single-session ticket covers that session and its included tests, not the course's blogs. |
| 2.89 | 2026-10-05 | §12 **Topic page like a game page** (owner): hero with the topic's area and subject and Follow; teachers, learners, followers and its bucket; **Teachers** (everyone who teaches it — a course or a test — with open courses, tests and rating, like a game's pioneers); **Courses open now** (like seasons, soonest first); **Tests**; finished courses. |
| 2.90 | 2026-10-05 | §12 **A course is a package** (owner): its parts are its **sessions**, any of the teacher's **tests** and **reader-ticket blogs** they add (step "Also in the package"). Every part has its **price alone** and **split alone** — a session ticket and a test seat: the teacher's choice, VGC Admin at least 2%; a reader-ticket blog alone: strictly **85 / 15**. The **package price** is the teacher's choice (any amount; the form shows the parts' total beside it) and its **split applies to the package price only**. Money: each package purchase freezes each part's **share = package price × part price ÷ parts total**; the teacher's package split is paid on each share **as the part is delivered** — a blog's at purchase, a test's when it settles, a session's 2 days after it; a **cancelled session or test refunds its share** to the buyer. Admin approves from one package card (each part, its price and split alone, parts total, package price, seats, package split); the course page shows what the pass includes. |
| 2.91 | 2026-10-05 | §12 **Favourite teachers** (owner): a member marks teachers as favourites (on the course page, the teacher's ratings page and a topic's Teachers list). On Home, a member whose interest is Education sees **tiles for upcoming and live sessions from their favourite teachers** — live first, then soonest; tap opens the course — like Gaming's live events from followed games, without the clutter of every session. With no favourites (or none upcoming), one line points to Community Classroom. |
| 2.92 | 2026-10-05 | Discover (owner): under **Live gaming seasons**, a shelf **Sessions open to join** — tiles for sessions of courses on sale that have not ended (live first, then soonest; up to 12), each with the course picture, Live/Soon, course, teacher and time, opening the course; **All** opens Community Classroom. Like the market's shelves. |
| 2.93 | 2026-10-10 | §12 **Education v2 — sessions are what is sold** (owner): a **course has no price**; it is the shop window (title, area › subject, tags, picture, description). Each **session** is sold on its own: a **seat** (the teacher's price, may be free; **95 / 5**) and, when the teacher links tests or reader-ticket blogs to that session, a **bundle** — the seat with that session's tests and reading at one price (may be free; **98 / 2**). A **test seat** alone is **90 / 10**, a **blog** alone **85 / 15** (fixed; teachers no longer choose splits). Tests and blogs are linked to a specific session (written while proposing, or picked from the teacher's own); a bundle unlocks its session's tests free and its blogs for good. Buying a seat or bundle works like a marketplace order: the **teacher must confirm the seat within 24 hours and before the session starts**, or it is cancelled and refunded in full; one seat per member per session; seats are shared between seat and bundle buyers. A cancelled session refunds its seats and bundles (blogs are kept). Admin still approves each course, seeing each session's seat, bundle and contents. Supersedes the course pass of 2.90 for new courses. |
| 2.94 | 2026-10-10 | §12 (owner): **Cancel a course** — the teacher cancels the whole course; every session still to come is cancelled (seats and bundles refunded in full, seats awaiting confirmation too); its **tests and blogs are released** and carry on as the teacher's own. **After approval** the teacher may change each session's **seat price, bundle price and which tests and blogs its bundle includes** — new prices apply to new buyers; once anyone has bought the bundle, tests and reading may be added but not taken away. **Report a problem** — a student who booked a session can report it (like a marketplace buyer's dispute) once it was due to start and until it is paid out (2 days after it ends); attendance is not required; the seat's payout is held until VGC Admin decides. |
| 2.95 | 2026-10-10 | §12 **My learning** (owner) — one page for a student, from Community Classroom and the Education shortcuts on Home: **Sessions** (waiting for the teacher to confirm; coming up with the seat's state; done — attended, missed or cancelled), **Tests** (each test taken with points won of the total and rank once it closes; opens the question paper, their answers and the model answers), **Reading** (reader-ticket blogs bought or received with a session's bundle — kept for good) and **Record** (sessions attended, tests taken, points won from tests, tokens spent on learning, and the ratings teachers gave them, visible only to them). Ratings in Education stay as they are. |
| 2.96 | 2026-10-10 | §12 **Teacher dashboard tabs** (owner): **Overview** (seats to confirm, courses and sessions), **Students** (per session: everyone who booked a seat or bundle — waiting to be confirmed, confirmed, attended, refunded or reported — and seats taken), **Earnings** (tokens earned from sessions, test seats and reader tickets, what confirmed seats will still pay, points held in open tests and won by students, and the latest payments) and **Tests** (each test: how many took it, average points, seats sold, points won, and which need marking). |
| 2.97 | 2026-10-10 | §12 **Reminders** (owner), in-app, each sent once: a session **tomorrow** (24 h before) and **within the hour** — to students with a confirmed seat and to the teacher; **seats still to confirm** with under 6 hours left — to the teacher; a **test now open** — to those whose seat or bundle covers it; a **closed test with written answers** — to its teacher to mark. Sent as the app is used (no scheduler), so on a quiet day a reminder can arrive a little late. |
| 2.98 | 2026-10-16 | §12 **Education v3 — courses** (owner): a course goes **on at once — no VGC Admin review** (the splits are fixed). It is its **title, picture, description, area › subject and tags**; **topics are retired** (the 20 topics became tags; courses and tests took their topic's area › subject; topic pages give way to **subject pages** — every course, open test and teacher in one subject). The five courses still waiting for review were cancelled. "Start a course" is for something new; it leads straight to adding its first session. |
| 2.99 | 2026-10-16 | §12 **Education v3 — sessions** (owner): sessions are **added to a course at any time**, each with its own life — what it covers, start and end, online / in person / both (a link and/or venue, given up front), **its own seats** and **one price** (may be free). The teacher may attach any of their **published** tests and blogs (Revenue Generator or not); whoever pays for the session gets them all, as if bought too. **Every session splits 95 / 5**, with or without them (owner: the 98 / 2 bundle split is removed for all sessions). To sell the seat both with and without them, the teacher publishes two sessions (e.g. 4 tokens without, 12 with). Sessions published before this keep their seat and bundle. A published session is **fully locked** — no price, bundle or detail changes, no amendments; it can only be cancelled (everyone refunded). A test or blog joins a session only as the session is published: from the form the teacher can **Publish a test** or **Write a blog** and come back; a blog is then published by its author, or sent for review if they want points from VGC Admin, and added once published. |
| 2.100 | 2026-10-16 | §12 **Course flags and take-down** (owner): any member but the teacher may **flag a course** that is on, once (misleading, not held, offensive, copied, spam, something else); VGC Admin is told. In Admin › **Courses** (Flagged · On · Ended) Admin **keeps it on** (flags cleared, kept for the record) or **takes it down** with a reason the teacher sees — every session still to come is cancelled and every seat and bundle refunded; its tests and blogs go back to being the teacher's own. No automatic take-down by flag count. |
| 2.101 | 2026-10-16 | §12 **Courses run on; tidy dashboard** (owner): a course no longer finishes on its own (a new course with no session was being marked finished at once, hiding Add a session); a finished course takes new sessions and is on again. On the Teacher dashboard each course shows its state and a prominent **Add a session**; a course with no sessions can be **deleted**, a finished or cancelled one **removed from the list** (students keep what they bought; **Removed courses** puts it back). A course still on with sessions must be cancelled first. |
| 2.102 | 2026-10-17 | §12 **Tests v2** (owner). **Nine question kinds**: one right option, all that apply, true/false, short answer (comma alternatives), number (± margin), fill in the blanks (marks shared across gaps), match the pairs (marks shared), put in order, and **written** answers in styles — one sentence, in brief, define, short note, long answer — marked by the teacher with **part marks**. Any question may carry a picture and a model answer. **Life of a test**: questions open at a set time; a **fixed time to finish** (required) from starting; **model answers** at a set time, shown only to those who have handed in. **One attempt per member, ever.** Every question is worth the **VGC Points** the teacher sets; students win what they score, part points included. **Escrow**: seats × the test's full points are held from the teacher (counted as members' points for the PTS rate); every taker, on time or late, uses a seat and is paid from it — on-time takers when the test settles, late takers as soon as they are fully marked (unmarked written answers count as full 3 days after handing in). After the answers are out, while **listed** and seats last, anyone may take it **late** and see the model answers as soon as they hand in. When seats run out it closes until the teacher **adds seats**; the teacher may also give it a **new window** (new opening and model-answer times; the price stays). The unused escrow goes back to the teacher only when they **stop listing** it. Others see the score table, never anyone's answers. Price like a reader-ticket blog (90 / 10, paid out as late tickets sell); a test in a session comes with the session's price. Editable until it opens. |
| 2.103 | 2026-10-17 | §12 **Test leaderboard** (owner): **rank is prestige — only those who sit the test in its official window, before the first model answers, are ranked**; later takers (late, or in a new window after a top-up) win their points but no rank, listed apart under "Also took it". A premium card: podium for the top three (gold crown, silver, bronze). Every test has its own leaderboard once its model answers are out (the teacher sees it all along): most points first; **ties share a rank and are listed alphabetically** (1, 2, 2, 4). The top 10 show — everyone when fewer — and the rest expand with **Show all**. A student always sees **their own rank** ("You are #13 of 14 (tied)") and their row, pinned under the top 10 when further down. Shown above the answer review. |
| 2.104 | 2026-10-17 | §5 **Member profile showcase** (owner): beside stars, ratings and testimonies, a member's public profile shows **Test ranks** (premium card — only ranks from tests' official windows, once their model answers are out; count of firsts and top-three finishes; best first), the **tests they have set** (subject, points, how many took it, open / answers out), and their **published blogs** (date, reader ticket or free). Five of each, with Show all. |
| 2.105 | 2026-10-17 | §4.0 **Surrender requests and the PTS rate** (owner; changes 2.48): the moment a member asks to surrender tokens, those tokens leave their wallet **and stop counting as members' tokens in the PTS Token Pool** — while VGC Admin decides, whatever the outcome. A rejected or cancelled request puts the tokens back in the member's wallet, where they count again. Completing it then removes the INR backing as before. On the day: 170 tokens were pending, and the rate moved from 255.30 to 300.84 points per token. |
| 2.106 | 2026-10-17 | §9 **The Library** (owner). Published blogs are catalogued on **Community Classroom's area › subject** (sector stays only for which interest's home shows a blog); authors choose the shelf when writing and can place or move a published blog from its page; the 39 existing blogs were shelved from their titles and tags, two left "Not yet shelved". The Blog's first tab is **The Library**: search (title, author, shelf, call number, tag); filters free / reader tickets / curated; **New arrivals**, **Most read this week** (new readers in 7 days, counted from blog opens), **Curated** (blogs VGC Admin awarded points on review); the **wings** (Intellect · Action · Existence) → halls (areas) → **shelves of book spines** (reader-ticket spines carry a seal); an **A–Z index** of authors and tags. Each blog's **catalogue card**: call number (e.g. BB·LR·099), title, author, edition date, reading time, readers, reader-ticket seal with price, Curated stamp, Course reading. Volumes (a bundle of an author's blogs at one price) come next. |
| 2.107 | 2026-10-17 | §9 **Volumes** (owner). An author bundles their own **published** blogs, in order, as chapters of a **volume** — title, cover, description, Library shelf and **one price** for the whole volume (**85 / 15**, paid at purchase like a reader ticket; free volumes leave reader-ticket chapters to be bought one by one). A blog sits in one volume at most. **Buyers get every chapter, including chapters added later.** Once a volume has buyers its price is fixed and chapters can be added and reordered but not taken out. The author can take a volume out of the Library (buyers keep it) and put it back. The volume page shows the cover, chapters with reading progress (from blog opens) and **Continue reading**; each chapter shows "Chapter n of N" with previous / next; the Library has a **Volumes** row (and per shelf / author); My Blogs has **My volumes** and **New volume**. |
| 2.108 | 2026-10-17 | §2 **Discover: live and upcoming courses** (owner): under Live gaming seasons, the Education counterpart — courses with a session on now (**Live**) first, then those whose next session is soonest (**Soon** · date and time · seats left); each opens its course, **All** opens Community Classroom. Replaces the "Sessions open to join" row. Hidden when no course has a session coming up. |
| 2.109 | 2026-10-17 | §12 **The Exam Hall** (owner): tests get their own space, as blogs have the Library, with its own **Discover tile** (the Blogs tile is now **Library**). **Discover**: Open now (sit it before the answers to be ranked), Upcoming, Answers out — still open (points, no rank), the **Hall of fame** (each test's top three, for anyone), and every test by wing › area › subject, with search. **My tests**: the member's history — handed in or in progress, points, rank ("#2 of 14") or "after the official window", being marked — each opening the test page with their answers beside the model answers. A member's points and rank show only once they may see their answers. Community Classroom links to it. |
| 2.110 | 2026-10-17 | §12.6 **Attendance without QR** (owner): the app has no camera scanner, so the QR code and scanner are gone. **In person**: the teacher's **class register** lists every confirmed seat (photo, name, 4-digit code) with **Present** buttons, plus a box to type a student's **check-in code** — marking present makes them Verified at once; the register can still be marked after the session ends, until payout. The student's page shows their code large and clear, and "Present" once marked. **Online** unchanged: tapping Join marks them present and reveals the meeting link — only to holders of a confirmed seat. |
| 2.111 | 2026-10-17 | §12 **Seat requests** (owner): booking a seat sends the teacher a **Seat request** notification ("Asha wants a seat in …; confirm within 24 hours and before the session") that opens the Teacher dashboard's **Seats to confirm**. On the order page a seat shows **Confirm seat / Decline** (the same as the dashboard); the marketplace's Confirm order and vendor Cancel are refused for seats, so a seat is never "confirmed" without the student getting their place on the register. |
| 2.112 | 2026-10-17 | §12 **Last-minute seats** (owner; after Sonal's seat in Vishal's session was auto-cancelled 16 s before it began): **free seats confirm themselves** at booking (the teacher is told "New student"); paid seats are confirmed by the teacher within 24 hours **and before the session ends** (was: starts) — otherwise refunded. Seats can be **booked until the session ends**, so a student may book at the door. |
| 2.113 | 2026-10-17 | §12 **Sessions share tests and blogs** (owner): a test or blog may be in **any number of sessions** (of the same course or others). Add a session lists **all** the teacher's published tests (not cancelled) and published blogs; whoever holds a confirmed seat in **any** session that includes a test or blog gets it free. Kept as one record per session and test/blog (session_parts); the two existing links (Vishal's Drainage System blog and test) were carried over. |
| 2.114 | 2026-10-18 | §4.0 **Manual PTS rate** (owner): VGC Admin may set a **manual rate** (VGC Points per VGC Token) on Admin › PTS, with a reason kept in the audit log. The rate then has two values — the **pool ratio** (Point Pool ÷ Token Pool, with idle drift) and the **manual** one — and **every conversion uses the higher** (points → tokens, tokens → points, and the season-candidacy deposit). Removing it (0) returns to the pool ratio alone. Admin sees both and which is in use; members see the one rate that applies. |
| 2.115 | 2026-10-18 | §12 **Model answers** (owner): the teacher gives a model answer for every question when publishing — a **written** question cannot be published without one; for automatically marked kinds the answer marked right is the model answer (an explanation is optional). When the answers are released each question shows, in order: **Question · Your answer · Model answer** (with any explanation), then the points scored. |
| 2.116 | 2026-10-18 | §12 **Confirmed marking** (owner): for a written answer the teacher types the points, then confirms them ("Give 700 of 1,000 points to Sonal Kumawat for question 3? Check for typos …"). **Confirmed points are final** — no re-marking — and the test **settles and pays out as soon as every on-time, handed-in paper is marked** (late or never-handed-in attempts and part marks no longer hold it back); a late taker is paid once their paper is fully marked. |
| 2.117 | 2026-10-18 | §12 **Hand-in button with the clock** (owner): while taking a test the hand-in button shows the time left ("Hand in my answers · 12:34 left"), turns red in the last minute, and once time runs out it is inactive ("Time's up") — the answers having been handed in automatically just before. |
| 2.118 | 2026-10-18 | §9 **Search your own blogs** (owner): My Blogs has a search box (title, tag or Library shelf) and status filters with counts — All, Drafts, In review, Published, and Rejected / Taken down / Archived when there are any; the chosen filter is remembered on the device. |
| 2.132 | 2026-10-22 | §12 **Sessions not held, and the report window** (owner): a session the teacher never starts is cancelled once its end time passes — no payout, every student who paid is refunded and told, and it reads "Not held · refunded", never "Missed" (Missed is only for a session that happened without the student). A student can report a problem from the session's start until **one day after it ends**; the teacher is paid two days after it ends, and an order under report is held back until VGC Admin decides. First case: Sneha's Recipes, session 34 — Vishal's 5 tokens refunded 2026-10-22. Shown to the student as **Refunded**, with "Session not held" as the reason. Its students may **rate the teacher** once (owner: a refund alone doesn't answer the wait); such a rating is marked "Session not held" on the teacher's ratings. A session the teacher cancels in advance is not rateable. |
| 2.133 | 2026-10-24 | §2 **Marketplace shops, phase 1** (owner): any member can open a shop — name, kind, about, logo, cover, location and a delivery note. VGC Admin approves the **shop once**, not its items; after that everything its owner adds goes on sale straight away. The revenue split is **per shop**, between the shop and VGC Admin (default 90/10, set or changed by Admin on approval and applied to every item); VGC Admin stays seller of record, the shop owner is the fulfiller, and **delivery is the seller's**. Shops have sections (up to 30), items take up to 6 photos, stock and an availability switch (On sale / Sold out / Off — adding stock to a sold-out item puts it back on sale), and an item can be duplicated. Admin can reject, suspend (items go off sale), reactivate or change the split. Phase 2: variants and add-ons; phase 3: opening hours, pickup/delivery, shop ratings. |
| 2.134 | 2026-10-26 | §2 **Item descriptions are rich content** (owner): every marketplace item's description — shop items, member-proposed listings and change requests — is written in the rich editor (headings, bold, lists, pictures, links) and shown formatted on the item page and in Admin's change review. Listings written before this keep their plain text and line breaks. |
| 2.135 | 2026-10-26 | §2/§6.5 **Buyer questions on shop items, answered once per order** (owner): a shop item can ask the buyer up to **8** questions, as other listings do. At cart checkout the buyer answers each **distinct** question once for the whole order — a question is the same when its name is the same (e.g. "Contact number" on items A, B and C) — and each question says which items ask it. Each order keeps only the answers its own item asked for. The shop's item editor offers the questions its other items already ask, so the same name is reused. Applies to every cart checkout, so answers to other listings' questions are now collected in the cart too (before, cart orders carried none). |
| 2.136 | 2026-10-26 | §11 committee (owner): the pioneer states the **Treasurer's part** of the season funding in the proposal (in the funding's currency, up to what is held; 0 = none). The Treasurer's invitation shows the proposal at a glance — funding model and amount held, budget, dates, events, their share and their part — and **accepting pays the part at once** (Treasurer → pioneer, so the held total is unchanged; refused with a clear message if their wallet is short). Before paying, the Treasurer can decline, or step out after accepting, until VGC Admin confirms; the pioneer is told either way. Once paid, the Treasurer can't step out and their share and part are fixed. If the pioneer changes the Treasurer's share or part, or re-prices the funding (which returns the Treasurer's part), the Treasurer is asked again; a change of funding model clears the part to be restated. Extra payments beyond the stated part remain possible as before (2.65). |
| 2.137 | 2026-10-26 | §11 committee, **Independent** seasons (owner): the Treasurer may chip in part or all of the points funding (2.136), but **nothing goes back to them from the game wallet on its own** — neither their part of the funding nor their top-ups. After the season ends and before VGC Admin settles it, the **pioneer shares out** the points left in the game wallet: how much to themselves, how much to the Treasurer and how much to the Manager (in one or more goes, up to the wallet's balance); what they leave stays in the game wallet for its next season (and passes to the next pioneer once decided, as before). The Treasurer and Manager are notified of what they receive; the season page shows the pioneer what the Treasurer put in. Supersedes 2.64/2.65's Treasurer-first return for Independent seasons. **Secure** is unchanged: each gets their own part of the token deposit back at settlement, and a Secure Treasurer's top-ups still come back to them first. |
| 2.138 | 2026-10-27 | §11.6 **voters from day one** (owner): every game's **Voters** tab lists its voters at all times, not only once an election opens. A member is a voter (free) as soon as they **join any season** of the game — buying a season pass or an event ticket (seasons not started yet included), or entering an event / sending a proof. Anyone else can buy the game's **voter rights**: a game-wide ticket, bought once (one per member), that makes them a voter in **every** election of the game from then on — like an RG blog reader ticket; the buyer is added to the same list, marked "Voter rights". VGC Admin sets the price per game in VGC Tokens (Admin → Gaming → the game) and the tokens go to VGC Admin; the first price lists it in the Marketplace. Per-election voting tickets keep working. Who has voted stays visible only to the election's candidates and VGC Admin. |
| 2.139 | 2026-10-30 | New feature **Log Sheets** (owner) — like the cleaning schedule on the back of a mall's door, for any regular task over a period (attendance, daily routines, rounds, time spent on activities). **Any member (the planner) creates one by paying VGC Admin a flat fee in VGC Tokens** (set by VGC Admin in Admin → System Config, default 10; into the VGC Admin token wallet); each new sheet is a new payment. The planner names it, says what it is for, sets its dates (up to a year) and days of the week, and its format: **at set times** (up to 12 rounds, each open for a window that closes by midnight; missed rounds show) or **any time**; how often each member signs (once per round, once a day, or no limit); up to 6 questions of their own; who signs (only members they add, or anyone who can see it) and who sees it (**private** to the planner and added members, or **public**). **Beneficiaries sign free** with one tap — the system records their name, photo and the time — plus an optional note and the planner's questions. The sheet shows day by day who signed each round and when, with a per-member count. Entries are permanent for members; **the planner can strike out a wrong entry** (kept on the sheet, struck, with the reason). The planner can later rename it, change who sees and signs it, add or remove members, or close it; dates, rounds and questions stay as paid for. Found under Discover → Log Sheets; added members are notified. |
| 2.140 | 2026-10-31 | §7 **Selling a blog** (owner): a member can sell the blog itself — its ownership — whatever its state (draft, in review or published) and whatever points it has earned. **Direct offers both ways:** the owner offers it to a named member at a price, or a member bids a price on a published blog; the other side accepts or declines (a new offer from the same buyer replaces their open one; either maker can withdraw). On acceptance the **buyer pays in VGC Tokens — 85% to the seller, 15% to VGC Admin —** and becomes the owner: they edit, publish, set its reader ticket and earn from it from then on (its reader ticket now pays them); other open offers lapse. **Points** already earned stay with the seller; points given later (likes, dislikes, a review award) go to whoever owns it then. Reader tickets already bought keep working. The writer stays credited — "Written by … · Owned by …" — and every sale is listed as the blog's ownership history. A blog in a volume or a course leaves it before it can be sold. Both sides are notified. (Money operations on declarations and blog sales now take a one-time lock inside their transaction, so a double click or retry cannot pay twice.) |
| 2.141 | 2026-11-14 | Polish and fixes (owner, 2026-10-30 → 11-13): **Log Sheet** view is a register — one card per day, one row per round, compact signature chips (name and time), details on a tap with each question on its own line and dates read as dates. **Rich editor**: the toolbar stays pinned while writing — under the header on a computer, at the bottom of the screen on phones (above the keyboard), one sideways-scrolling row, tool boxes opening beside it; on phones the writing box grows with the text (one scroll). **Passbook** shows each transaction's full description, wrapped. **Item page**: a long description folds into "About this item" so the order inputs are in reach; both folds have Show less. **Data fixes:** declaration 117's duplicate credit reversed (see 2.140's locks); Computer Usage Charge billed per 30 minutes (1 quantity = 1 use = 1.5 tokens; 3 tokens/hour shown) and order 108 given its 3 sessions; Vishal's Vacation Log Sheet started 30 Oct. |
| 2.142 | 2026-11-15 | §6 **Seller fulfilment for multi-quantity orders** (owner): (1) session / pack items — **Deliver all** records every remaining use in one tap (one notification), or **Record 1** for one at a time; recording the last starts the buyer's response window as before. (2) **Can only deliver part** — on an ordinary item's order of more than one, until dispatch (products) or until every use is recorded (session / pack items, never below the uses already recorded), the seller delivers K of N; the other N − K are **refunded to the buyer at once at the price paid**, the **reason is required** and shown to the buyer, the undelivered quantity returns to stock, and the order carries on for K. Both sides see "Delivering K of N · X refunded" with the reason. (3) **Settlement and cancellation pay or refund only what is still held** (total − refunded − released): buyer "mark received", VGC Admin settle / auto-settle / dispute resolution, buyer and vendor cancellation and cancel-request decisions — so a partial refund is never paid twice. Tested 2026-11-15: 3 bought, 2 delivered, 1 refunded; the seller was paid 90% of 2, VGC Admin 10%. |
| 2.143 | 2026-12-16 | §new **Leases** (owner): a shop owner and a tenant keep their lease on VGC (Discover → Leases). (1) **Draft** — either side sets the terms (shop, address, start date, 1–120 months, monthly rent in VGC Tokens, due day 1–28, yearly rise %, notice months, recorded-only security deposit, other terms) and the **owner's share of the agreement fee** (0–100%, tenant pays the rest), and invites the other; the other **accepts or declines**. (2) **Fee** — on accept, VGC Admin **quotes the agreement fee per lease** (stamp duty, registration, service; changeable until someone pays); each side pays its share in VGC Tokens **to the Admin wallet** (a 0% share counts as paid). Paying the authority is recorded by Admin as an **admin expense**. Either side can call the lease off until both shares are in (paid shares returned); after that only Admin can cancel, choosing whether to return them. (3) **Agreement and signing** — VGC does not write the agreement: the parties **bring their own** and either side attaches photos of its pages (replaceable until signed) so both read the same text. Once both fee shares are in, Admin **sets the signing appointment** in VGC — notary for 11 months or less, **Sub-Registrar** for longer (Admin can override) — with date, time, place and a note; both are told, see what to bring (stamp paper / e-stamp, ID and address proof, two witnesses; both in person for registration) and answer **I'll be there / I can't make it** (with when they could come instead), which reaches Admin and the other side; Admin can move it, which resets the answers. After signing, the **owner — or the tenant if the owner does not — uploads the signed, notarised / registered agreement** (mandatory) — **one or more PDFs and/or photos of its pages, up to 40 files** (owner: not only one PDF) with the signing date and the notary entry or registration number (required for registration); it cannot be replaced, both sides (and Admin) can open it from the lease at any time as the lasting proof between them, and **the upload makes the lease active** with a rent schedule: month 1 due on the start date, each later month on the first due day on or after it starts, rent rising by the yearly % every 12 months. (4) **Rent** — the tenant pays each month in VGC Tokens **straight to the owner's wallet**, in order, up to a month ahead. (5) **Notice** — either side ends an active lease after its notice period (never cutting short a paid month, never past the term); unpaid months after the end date are dropped. Every money step takes an op_lock. Tested 2026-12-16 end to end on live with test members (fee split 70/30, refunds, rent order and look-ahead, notice drops; agreement pages, appointment, attendance yes/no, upload refused before the appointment, with no files, for files that are not PDFs/images or not uploaded here, without a registration number for a registered lease, for a non-party, and a second time); test data removed. Photos open straight away; PDFs open only once Cloudinary's "Allow delivery of PDF and ZIP files" is on (owner action). |
| 2.144 | 2026-12-16 | §new **Rentals — member-to-member leases** (owner; reshapes 2.143): the goal is that owners **list a shop or home** and others **rent it in VGC Tokens**, like the marketplace — VGC Admin is not the controlling authority. (1) **Properties board** (Discover → Rentals): an owner lists a shop or home (title, area and city, size, address, description, up to 12 photos, rent, deposit, minimum months, available from) — on the board at once, no approval; the owner edits, pauses, marks it rented out or removes it, and it leaves the board by itself when a lease for it starts. Members filter Shops / Homes and tap **Request to rent**, which drafts the lease from the listing (the tenant may propose different terms); the owner accepts or declines. Leases can still be drafted directly between two members. (2) **Signing**: by default **the two sides arrange it themselves** (stamp paper, notary, or Sub-Registrar for over 11 months) — no Admin step, no fee; optionally the draft asks **VGC Admin to arrange registration** for a quoted fee split as agreed (the 2.143 quote / pay / appointment steps, now only for those leases). Either way the uploaded signed agreement starts the lease; either side can call it off until then. (3) **VGC share on rent**: Admin sets an owner % and a tenant % (0–15 each; **0 to start**) in Admin › Config; each lease locks the rates of the day it is drafted; on each rent payment the tenant pays rent + tenant %, the owner receives rent − owner %, and both shares go to the **Admin wallet** (`lease_rent_share`). Admin › Leases now only needs the leases that asked for VGC registration. Tested 2026-12-16 on live: listing → request → accept → upload → rent at 2% / 3% (tenant 10.3, owner 9.8, Admin 0.5 on 10); listing marked let; owner cannot request own listing; rates restored to 0 and test data removed. |
| 2.145 | 2026-12-16 | §6 **Marketplace: four ways to pay** (owner): the marketplace is token transfers between members, organised by how the buyer pays — (1) **One-time** (pay once: goods, food, a job, a ticket, a pass for some days, an item lent for a while — natures product, service_job, session_ticket, period_pass, lifetime_access, rental), (2) **Subscription** (pay every week / 15 days / month until either side stops — coming; the buyer taps Pay each period, no automatic charge), (3) **Fixed-term agreement** (a set term with a payment each period — today Rentals; to be generalised), (4) **Usage-based** (pay per unit — today prepaid use packs; postpaid metered billing to come). The four are a **selling choice**, not the browse menu: the propose wizard now opens with "How will the buyer pay?" (one-time continues as before; usage-based goes to Services with Use Pack; subscription and agreement shown as coming soon, with a link to Rentals for property). Buyers see "How you pay" on the item page and can filter a shelf by One-time / Usage-based; Admin proposals show the type. Derived from item_nature — no data change. **Contracts stay separate** (they pay in points, not tokens). Planned order: this restructure → general agreements → usage billing → subscriptions. |
| 2.146 | 2026-12-16 | §6 **Shares by listing route; shop types** (owner): (1) **Single items** — the proposer states the % they share with VGC on each item; VGC Admin approves it and the item goes live (as before). (2) **Shops** — each shop is **one of the four payment types** (one-time or usage-based open today; subscription and fixed-term coming); the shop has one blanket split approved by Admin, and every item in it is of the shop's type (a usage-based shop's items are use packs with uses per pack). A member may have **any number of shops, several of the same type**; existing shops became One-time. Shown on shop cards, shop pages, Manage shop and Admin › Shops. (3) **Rentals** — Admin sets one **minimum VGC share of rent** (Admin › Config, 0–15%; also the default); an owner listing a property sees it and may set more, never less; a direct draft by the owner does the same, a direct draft by the tenant takes the minimum; each lease keeps the share it was made with. VGC's share comes **from the seller/owner only** — the tenant pays the rent, no % on top (replaces 2.144's tenant %). Tested on live: below-minimum refused, default applied, listing share locked into the lease, owner draft raised to the minimum, subscription shop refused, usage shop opened; test data removed; minimum left at 0% for Admin to set. |
| 2.147 | 2026-12-16 | §6 **Fixed-term agreements on the marketplace** (owner): the third way to pay opens for anything with a set term — coaching for 6 months, a year of maintenance. (1) **Listing**: a new item nature **fixed_term** — price **per payment**, paid **every week / 15 days / month**, for **2–120 payments**, with the seller's optional **policy / agreement document** (PDFs or page photos). Listed like any item: a single proposal with the seller's % (Admin approves) through "How will the buyer pay? → Fixed-term agreement" (term step after delivery), or inside a **Fixed-term agreement shop** (now open) with its blanket split. (2) **Request**: it cannot be bought or put in the cart; the item page shows the terms, total and policy document, and the member picks a start date (and a message) and taps **Request this agreement**; the seller accepts or declines. (3) **Start**: a **signed agreement or the policy document is compulsory** — either side uploads the signed agreement (PDFs / photos) or starts with the seller's policy document in one tap; that starts it with its schedule (weekly / 15-day payments fall due on each period's first day; monthly as for rent). (4) **Payments**: the buyer pays each period from the agreement's page, in order, up to a month ahead; the seller receives their share and VGC the rest of each payment, by the item's split (proposal or shop). Agreements and rentals share one place: Marketplace → My agreements / Rentals → My agreements; the page reads seller / buyer / payments for these. Tested on live: agreement shop + item (1 payment refused), buying it refused, own-agreement request refused, request → accept → start with policy → 3 monthly payments; first payment 100: buyer 100, seller 90, VGC 10; weekly and 15-day schedules checked; test data removed. |
| 2.148 | 2026-12-16 | §6 **Pay per use** (owner): the usage-based way to pay gains billing after use, beside the prepaid Use Pack. (1) **Listing**: item nature **metered** — a price **per unit** (hour, session, kg…) and an **advance deposit**; listed as a single proposal (Usage-based → Pay per use) or in a usage-based shop (an item there is a pack or pay-per-use); split as per the marketplace. Not bought from the cart. (2) **Sign up**: on the item page the buyer signs up and **pays the deposit, held by VGC** (debited, tracked on the plan — like order escrow); the seller accepts or declines (declined or withdrawn → deposit returned). (3) **Each logged use is a bill** (owner: "every usage that is logged by seller"): the seller logs units, day and a note; the bill is units × unit price. The seller can only log what the free deposit covers (deposit − unpaid bills); beyond that the buyer pays bills or **tops up**. (4) **The buyer pays** a bill from the wallet, or **disputes it within 3 days** with a reason; a bill left unpaid and undisputed for 3 days is **taken from the deposit** automatically (on the next read or action). A disputed bill: the seller **withdraws** it, or **asks VGC Admin**, who charges it from the deposit or voids it. (5) **Close**: either side, once no bill is disputed; unpaid bills are taken from the deposit and the rest returns to the buyer. Plans appear under My agreements → Pay per use; notifications open the plan. Tested on live (100 tokens in): deposit 50; bill 20 paid by buyer (seller 18, VGC 2); a 40 bill over the free deposit refused; 30 disputed → Admin charged from deposit; 10 overdue taken from deposit; late dispute refused; close returned 10 — buyer 40, seller 54, VGC 6; test data removed. |
| 2.149 | 2026-12-16 | §6 **Subscriptions** (owner) — the fourth way to pay. (1) **Listing**: item nature **subscription** — a price **per week / 15 days / month** and an **advance deposit** (term_period, usage_deposit); single proposal (How will the buyer pay? → Subscription) or a **Subscription shop** (now open); split as per the marketplace; not bought from the cart. (2) **Subscribe**: the buyer picks a start date and pays **the first period + the deposit** (held by VGC); the **seller accepts** or declines (declined / withdrawn → both returned). (3) **Each period** opens when the last ends; the **buyer taps Pay**; a period **unpaid the day after it starts is taken from the deposit**, or the subscription **pauses** (both told) until the buyer pays. (4) **Every payment is held 3 days** before it reaches the seller (less VGC's share); the buyer may **dispute** it in that window; the seller **refunds** it (to the wallet, or back into the deposit if it came from there) or **asks VGC Admin**, who releases or refunds. (5) **Stopping**: the **buyer any time** — it ends after the paid period (a future unpaid period is dropped); the **seller with one period's notice** — it ends after the next period. On ending, once no payment is held or disputed, the **rest of the deposit returns**. (6) A background tick (`rentals_tick`, run with the rate tick like `orders_tick`) releases held payments, opens periods, takes overdue ones from deposits and ends stopped subscriptions — and also collects overdue pay-per-use bills — so nothing waits on someone opening the page. Subscriptions appear under My agreements → Subscriptions. Tested on live (100 in): weekly 10 + deposit 20; accept; period 1 released after 3 days (seller 9, VGC 1); period 2 opened for the next week and, unpaid, taken from the deposit; disputed → seller refunded into the deposit; buyer stopped → ended and the deposit 20 returned — buyer 90, seller 9, VGC 1; rate calculation re-checked; test data removed. |
| 2.150 | 2026-12-16 | §6 **Market home: Buy and Sell** (owner: "super catchy", two navigation buttons). The Market tab (/explore) opens on **two large doors**: **Buy** (violet-blue; "Spend your tokens on food, goods, services, rentals and more"; shows the member's token balance and how many items are on sale) and **Sell** (orange-pink; "List anything — paid once, by subscription, on a fixed term or by use. Or open a shop."). **Buy** (/market/buy) is the shopping space: shelves and search, cart, Shops, My agreements & subscriptions, My orders — and a "Want to sell instead?" link. **Sell** (/market/sell) is the seller's space: the four ways to pay; Start something new — List an item (proposal, the seller sets their share, Admin approves), Open a shop, Let a shop or home; and Yours — each of the member's shops with its type, share and approval state, My proposals (with how many are waiting or sent back), Sales & orders to fulfil (opens on the Sales tab), Agreements / subscriptions / pay per use, My properties. Wallet "Marketplace" and the empty cart now open Buy. |
| 2.151 | 2026-12-16 | §Profile **Share your profile** (owner): the member's own Profile card has **Copy my profile link**, and every member page has **Copy profile link** (replacing the small pill) — both copy `https://baroda.app/members/{id}/reputation`, show the address once copied, fall back to a press-and-hold address where the clipboard is refused, and add **Share** (the phone's share sheet — WhatsApp and the rest) where the device offers it. Someone opening a shared link is asked to log in and then lands on that profile. |
| 2.152 | 2026-12-16 | §Growth **Shareable links, step 1 of 3** (owner: "many things should be shareable … people on internet should be able to see that thing, but to interact they should be prompted to log in or register"). (1) **Public address for everything shareable**: `https://baroda.app/s/{type}/{id}` for blog, volume, marketplace item, shop, course, live session, test, gaming season, event, property and member. (2) **Share button** (header of each of those pages; profiles keep Copy/Share): a sheet with **Copy link** and **Share to an app** (phone share sheet); it notes that anyone with the link can see it. (3) **Public page** (no login; a logged-in member goes straight to the thing in the app): VGC header with **Log in** / **Join free**; pictures, title, kind, owner, price, facts and description; **everything free in full** (owner choice) — a free blog's whole text; paid things by title, price and description; then a call-to-action card ("{action} on VGC — Join VGC, it's free / Log in"). Not public → "This isn't available right now". (4) **Privacy**: member pages show name, photo, city and rating only — **never members under 18** (and an under-18 owner shows as "A VGC member"), never email or mobile; drafts, taken down, removed, unapproved or unfunded things are not shown. (5) **Return path**: Log in or Join from a shared page brings the visitor back to that thing after login — through sign-up and email verification too. Backend: public endpoint `share/{type}/{id}` (group Share, called on its v1 address) and function `share_owner`. Next: step 2 — share into a group as a preview card; step 3 — rich previews when the link is pasted into WhatsApp etc. |
| 2.153 | 2026-12-16 | §Growth **Shareable links, step 2 of 3 — share into a group**: the Share sheet gains **Share to a group** — pick one of your groups, add a line (optional), **Post to the group**; it posts as a link post carrying the thing's public preview (picture, kind, title, price, a short description) and shows in the group as a **card that opens the thing inside the app** (other links still open in a new tab). Things that aren't public can't be posted. No server change (group link posts already carry title, description and picture; the card adds `media.share` = {type, id, kicker, price}). |
| 2.154 | 2026-12-16 | §Growth **Shareable links, step 3 of 3 — link previews**: `/s/{type}/{id}` is served by a Vercel Edge function (`FrontEnd/api/share.ts`, rewrite in `vercel.json`) that returns the app's own index.html with **Open Graph / Twitter tags** for that thing — title "{title} — on VGC", a description (kind · price · opening text), and its first picture (or the first image in a blog, else the VGC icon) — so WhatsApp, Telegram, Facebook, X and others show a preview card; the app then loads as usual. Private or unknown things get a general VGC card. Previews are cached by the edge for 5 minutes, and by the apps themselves per link. |
| 2.155 | 2026-12-16 | §UI **Share and Report easy to spot** (owner): the Share control in page headers is a labelled **Share** pill (violet gradient) instead of an icon; reporting is a labelled amber-outlined **Report** pill — on blogs (was a bare flag icon; shows "Reported" once flagged), **Report this course** (was a small grey text link) and **Report a problem** on a seat (was a ghost button). |
| 2.156 | 2026-12-16 | §Education **Questions and answers tiles** (owner): each question on a test's teacher view is a tile with the question type and points as chips on top, the question, then a green-edged **Model answer** block (was "right answer:" squeezed into a caption line) — several right options as a bulleted list, an order as a numbered list, matches one per line; a written question shows its model answer text, or "No model answer given — marked by the teacher"; an explanation on an auto-marked question shows under a dashed rule. |
| 2.157 | 2026-12-17 | §Marketplace **Sell: way to pay first, then item or shop** (owner): the Sell page starts with four tiles — One-time, Subscription, Fixed-term agreement, Usage-based. Picking one shows the next choice: **One item** (a proposal VGC Admin approves; opens the form with that way already chosen, on its next step) or **A shop** (opens Open a shop with that way chosen); Fixed-term also offers **A shop or home for rent** (Rentals). The hero's four way chips are gone (the tiles replace them). |
| 2.158 | 2026-12-17 | §Marketplace **Sell tiles read in three parts** (owner): on each way-to-pay tile the **name** is large and in the tile's own colour, the **meaning** is plain body text, and the **examples** sit under a dashed line and a "FOR EXAMPLE" label as small tag chips ending in a dashed "and more…" chip — so first-time members see they are examples, not the full list. |
| 2.159 | 2026-12-17 | §Marketplace **No special rent door when selling** (owner): renting out a shop or home is covered by the basic structure — Fixed-term agreement → One item or A shop. The Sell page no longer offers a third "A shop or home for rent" choice under Fixed-term, and the item form's "Renting out a shop or home? List it on Rentals" line is gone. Existing Rentals listings and leases are untouched and still reachable from Sell → Yours. |
| 2.160 | 2026-12-17 | §Marketplace **One item vs A shop, explained** (owner): the two choices on Sell now say what differs. **One item** — best for a single thing or to try selling first; share agreed for this item alone; VGC Admin approves the item before it goes live; each further item is a new proposal, approved again. **A shop** — best for many items under one name; share agreed once for the whole shop; VGC Admin approves the shop once; add as many items as you like, live at once on the same share. |
| 2.161 | 2026-12-17 | §Marketplace **Sell page simplified** (owner): the start heading is just "Start something new". Under Yours, "My properties" is removed (Rentals stays reachable from Discover → Rentals); "Sales & orders to fulfil" is renamed **One-time sales to fulfil**; "Agreements, subscriptions & pay per use" is renamed **Ongoing deals** — kept because it is the seller's only door to accept requests, log uses and see payments for the other three ways to pay. |
| 2.162 | 2026-12-17 | §Marketplace **Proposal form review** (owner asked for a look): opened from a Sell tile, the form no longer repeats "How will the buyer pay?" — steps count from the first real question, the step label names the way to pay (e.g. "Subscription · Step 1 of 6"), and Back on the first step returns to Sell. Usage-based asks **pack or pay per use** before delivery. Fixes: sending a proposal or Start over now clears every field (pass days, pack uses, unit, deposit, term, payments and policy files used to carry into the next proposal); the autosaved draft now keeps unit, deposit, term, payments and policy files; a draft of another way to pay is left alone instead of overriding the tile picked. Intro line now says "You are listing one item…". |
| 2.163 | 2026-12-17 | §Marketplace **Preview shows the buyer's page** (owner): "Preview and send" now renders the real item page a buyer will see — photo, name, seller, description, buyer questions, price / how you pay / delivery / stock, the subscription, agreement or pay-per-use panel, full details and the price bar — built from the form, inside a dashed frame tagged "What buyers see", with every buy, cart, request and sign-up button switched off. Below it, "Only you and VGC Admin see this": what you receive per sale / payment / unit, the VGC share, and search tags; then the Change links. The item page and the preview share one component (ItemView), so they cannot drift apart. |
| 2.164 | 2026-12-17 | §Marketplace **Short summary + full description** (owner): an item's `description` is now a **Short summary** — plain text, required, up to 200 characters with a counter, shown in full under the name — and `details` is the **Full description** — rich, optional, folded lower on the item page as "Full description" (was "Full details"). Both sit on one step ("Name and describe it") in the proposal form; the photo step is now photo + search tags. Same pair in the shop item editor and in listing change requests. Older items: a short description becomes the summary as plain words; a long one, or one with pictures, moves to the top of the full description so nothing is lost and the member writes a summary. Live listings are not rewritten. |
| 2.165 | 2026-12-17 | §Marketplace **Examples everywhere + one rule for rentals** (owner): (1) Rule shown on Sell and the form's first step — *choose by how the buyer pays, not by what you sell*. One-time → Physical's "Rental" is now **Short rental — paid once** ("pays once, keeps it a few days, then returns it"), with a hint "Renting it for months, paid every month? That's a Fixed-term agreement →" that switches over keeping what was typed; Fixed-term and Usage-based carry the reverse hint to One-time → Short rental. (2) Subscription, Fixed-term and Usage-based gain a **Physical** delivery choice (milk, furniture, equipment), which files the item on the Physical goods shelf. (3) Every choice card in the form (ways to pay, shelves, sell/short rental, delivery, service payment kinds, pack/per use) shows "FOR EXAMPLE" tags + "and more…", varying with the way to pay (e.g. In-person: gym membership under Subscription, shop rent under Fixed-term, haircut under One-time); the Name box's example follows the choices. All examples live in `features/market/examples.tsx`. |
| 2.166 | 2026-12-17 | §Marketplace **Title and summary colours** (owner): sellers may pick **any colour** for an item's title and short summary — in the proposal form, the shop item editor, and later from a "Make it stand out" panel on their own item page. Colours always show on the item page (free). To show them on **marketplace and shop cards** too, the seller pays a **one-time fee per part** (title / summary), set by VGC Admin in Admin → Config (0 = not on offer), from their token wallet into the **PTS Token Pool**; it lasts as long as the item is listed and the colour can be changed freely afterwards. A paid summary colour also adds the coloured summary (2 lines) to the card. Backend: `title_color`, `summary_color`, `*_color_paid` on items, colours on proposals (copied on approval), `system_config.title_colour_fee / summary_colour_fee`, `POST marketplace/items/{id}/colours`, `GET marketplace/colour-fees`, `POST admin/marketplace/colour-fees`. Tested end to end (fee 5 + 3 → seller −8, PTS Token Pool +8, no double charge, colour changes free; test data removed). |
| 2.167 | 2026-12-17 | §Marketplace **Square listing photos** (owner): every listing photo is shown **1:1** — marketplace cards (were ~3:2), the item page (was ~16:9, now square up to 420 px), the form preview (was 4:3) and shop tiles (already square) — so one size never crops differently in different places. Wherever a listing photo is picked (proposal form, shop item editor, Manage listing) a note says **"Square photo · 1080 × 1080 px (1:1) — JPG or PNG; other shapes are trimmed to a square from the centre, keep the item in the middle"**, and after upload it reads the photo's size and warns when it is not square (e.g. "864 × 576 — its left and right sides will be trimmed, as the preview shows"). |
| 2.168 | 2026-12-17 | §Marketplace / §Editor **Full description under the summary; HTML blocks count as content** (owner): (1) On the item page (and so in the proposal preview) the **Full description** now sits directly under the short summary — folded to a two-line peek, with a **Show / Hide** toggle — instead of at the bottom below the Buy button, where it was easy to miss. (2) A rich field holding only an **HTML block** (code in the editor's HTML embed) is no longer treated as empty: one shared check (`isBlankRich`) now counts HTML blocks with code, pictures, video, tables, galleries, buttons and dividers as content, and every form that required a rich field (item descriptions, pioneer events/rules/season, contract requirements, course and session descriptions, sponsorship details) uses it. |
| 2.169 | 2026-12-17 | §Marketplace **Open a shop starts at the name** (owner): opened from a Sell tile → "A shop", the form no longer repeats the four ways to pay — it starts with **Shop name**, then a one-line "Subscription shop — every item in it is paid this way · Change" (Change brings the four choices back). Opened any other way, the four choices show as before. |
| 2.170 | 2026-12-17 | §Marketplace **Sellers' own words instead of a fixed shop kind** (owner): "What you sell" on Open a shop and Shop details is no longer a closed list (Food, Electronics…). The seller types and picks **up to 3 words** — suggestions come from words other sellers use (most used first), and anything new can be added as it is ("Add 'Epoxy coasters'"). New words go to **Admin → Shops → Sellers' words**, where VGC Admin looks at each once: **Place** it under a heading (any marketplace category, or a **new heading** made under one), **Rename** it, or **Merge** it into a word that means the same — shops using it follow, and a merged word typed later counts as its target. Buyers: the Shops page shows the words in use as chips grouped by heading (unplaced ones under "More"), tapping one filters the shops, and search matches the words; the Buy page shows the 8 most used under Shops. Existing shops' kinds became their first word. Backend: `market_words` table, `shops.word_ids/words`, `market_words_pick/list/relabel`, `GET marketplace/words`, `GET admin/marketplace/words`, `POST admin/marketplace/words/{id}`; tested live (dedupe by case, too-short skipped, place / new heading / rename clash / merge; test data removed). |
| 2.171 | 2026-12-17 | §Marketplace **While a shop waits for approval** (owner): a pending (or not approved) shop's page no longer offers sections or items. It shows the waiting note, the **shop details open for editing**, **Your other shops** (if any), and **Shops like yours — for ideas**: approved shops of other members that share a word with it (most shared first), or, if none, others paid the same way — so the owner can polish their own details from good examples. Sections and items appear once VGC Admin approves the shop. |
| 2.172 | 2026-12-17 | §Marketplace **Several shop requests at once** (owner): a member may send any number of shop requests, of any way to pay, while earlier ones still wait for VGC Admin — the "You already have a shop waiting for approval" rule is removed (backend only; the app never blocked it). |
| 2.173 | 2026-12-17 | §Marketplace **A sent shop shows as a tile** (owner): while a shop waits for approval (or was not approved), its page shows what was submitted as a tile — cover, logo, name, way to pay and share, words, about, place and delivery — with an **Edit** button, instead of an open form with Save / Cancel. The note reads "Sent — waiting for VGC Admin to approve your shop. You can still change its details with Edit." |
| 2.174 | 2026-12-17 | §Marketplace **What it is called, and how buyers deal with it — in the owner's words** (owner): (1) **Naming:** the owner picks what they call it — Shop, Store, Business, Studio, Kitchen, Clinic, Academy, Agency, Dealership, Facility, Service, or Other (their own word, up to 24 characters). Their screens use it ("Dealership name", "About the studio", "Manage this studio", "waiting for VGC Admin to approve your studio"), buyers see it on cards and the page ("Studio · One-time · Resin art"), and the app's own menus read "Shops & businesses" / "Open a shop or business" / Sell → "A shop or business". (2) **How buyers deal with you** replaces the single "How you deliver" box: up to 5 lines, each a short heading in the owner's words plus optional details — no fixed menu, so nothing shown can be inaccurate (a dealer: "Test drive — at our yard in Gotri"; a tutor: "Online classes on Zoom"). Tap-to-start suggestions only (home delivery, pick up, visit us, we come to you, online on video call, sent online, courier, by appointment, site visit, test drive, consultation call, book a slot, or write your own). At least one line is required. **Where you are** and **Hours** are optional (online-only businesses leave the place empty). Shown on the shop page, the waiting tile, Admin's approval card and the item page's shop bar. Existing shops became "Shop", their delivery note their first line. |
| 2.175 | 2026-12-17 | §Education **Sessions settle again** (owner asked to settle Vishal's free sessions): bug — the "2 days after a session ends" step looked for sessions whose payout date was empty (null), but unpaid sessions store 0, so **no completed session had ever been settled** and every seat order stayed "awaiting delivery". Fixed in `education_tick` (null or 0), and `session_payout` now also closes a **free** seat's order as settled (nothing to pay). Data: Vishal Gorana's 8 completed free sessions (Class 9 Social Studies 31, 32, 33, 35, 36, 37; Class 9 Beehive English 39, 40) settled by hand — 23 seat orders (Prisha, Sonal, Sneha, Priya, Dhrumil, Einstein) marked settled, sessions marked paid out with 0 tokens; sessions 8 and 30 (no orders) closed by the fixed tick. No tokens were held anywhere, so no money moved. |
| 2.176 | 2026-12-17 | §Marketplace **Shop logo and banner, done properly** (owner): uploads now preview in their real shapes — **Logo** square (512 × 512 px, shown round-cornered) and **Banner** wide **3:1** (1500 × 500 px; taller pictures lose top and bottom) — each with Upload / Replace / Remove. The shop page header is redesigned: the banner across the top, the logo overlapping its lower edge, and the name, kind, way to pay and owner below on the page itself (no text printed over the pictures). **Tapping the banner or the logo opens it full size.** The same header is used on the waiting tile; cards and the tile use the 3:1 banner shape too. |
| 2.177 | 2026-12-17 | §Marketplace **Shop headings, separate from item shelves** (owner): placing sellers' words used the item category tree, so a new heading could only go *under* an existing shelf — the owner's "Physical Facility" landed inside "Physical goods", twice. Shops now have their own two-level **shop headings** (`shop_headings`: groups → headings), managed in Admin → Shops → Sellers' words → **Headings**: add a group, add a heading in a group, rename, move a heading to another group, delete when empty (guards: a group with headings or a heading with words cannot be deleted). Words are placed (or moved) under a heading ("Physical › Physical facilities"). The Shops page shows group titles, headings under them, and words as chips; unplaced words under "More". The Sellers' words box has tabs New / All words / Headings. Data: groups Physical (Physical goods, Physical facilities), Digital (Digital goods), Services (Coaching & classes); the 5 placed words moved accordingly; the two empty "Physical Facility" categories (10, 11) removed from the item shelves. |
| 2.178 | 2026-12-17 | §Marketplace **Shops approved per kind** (owner): a shop is approved for its way to pay (already fixed) **and for the kinds it sells** — Physical goods, Digital goods and/or Services, chosen on Open a shop and shown on Admin's approval card. Items can only be of an approved kind: the item form shows the kind locked ("Kind: Services — what this shop is approved for") or a choice among the approved ones, and the backend refuses any other. To sell another kind the owner asks from Manage shop → "What this shop sells" → **Sell another kind? Ask VGC Admin** (kind + note). Admin sees the request on the shop's card and **approves** — optionally with a **different share for that kind only** (`shops.kind_pct`), so a concession on the original kind does not carry over — or **declines** with a note; the owner is notified either way. Admin can also change a shop's kinds directly. Shop items are now filed on the matching item shelf (Physical goods / Digital goods / Services), with `shop_shelf` on each item. Existing shops set by hand: Happy home, V-Play Gaming Hub, Sundarvan Commercial Properties → physical; Digital Gaming Keystore → digital (its game key item moved to Digital goods); Vishal Sir's Maths Classes → services. Tested live (refused → request → approved at 85% → allowed at 85/15 on the Physical shelf; reverted, test notification removed). |
| 2.179 | 2026-12-17 | §Marketplace **Report an item; Admin's "New & reported items"** (owner, the passive half of the shop controls): every item a member did not list themselves has **Report this item** (misleading / doesn't belong here / fake or unsafe / offensive / spam / something else + note), once per member; VGC Admin is notified. New Admin page **New & reported items** (Admin home → work queue): **Reported** — items with open reports and what was said; **New** — shop items that went on sale without review and Admin has not looked at (proposed items were already approved). Per item: **Looks fine** (leaves the list; reports cleared) or **Take down…** (off sale; a reason is required and the seller is told). Items outside their shop's approved kinds are badged. Backend: `item_flags`, `marketplace_items.reviewed_at`, notification type `item_flagged`. Tested live (report, duplicate refused, looks fine; take-down note required; test data removed). Not built yet, ready to add when needed: heading floors, probation, automatic warning signs, expiring concessions. |
| 2.180 | 2026-12-17 | §Marketplace **Take-downs stick; requests first** (owner found both with a "Vegetable burger" in a digital shop): (1) Admin's **Take down** used to only switch the item off, and the seller switched it straight back on. It now puts an **Admin hold** (`admin_hold`, `admin_hold_note`): the seller cannot set it on sale or sold out, nor copy it — their item row shows "Taken off sale by VGC Admin: … Only VGC Admin can put it back." — and Admin's New & reported items has a **Taken down** tab with **Put back on sale** (the seller is told). The burger (item 124), which the seller had relisted, was taken down again under a hold. (2) Admin → Shops opens on **Waiting for you** — shops to approve and shops asking to sell another kind (e.g. Digital Gaming Keystore asks to add physical goods: "Want to sell food too") — with All shops a tab away. |
| 2.181 | 2026-12-17 | §Marketplace **Ratings and report counts, worked out by the system** (owner): (1) **Item ratings** — only the buyer of a **completed (settled)** order of a member-listed item may rate it, **once**, 1–5 stars and an optional comment, within **30 days** of settling ("Rate what you bought" on the order page; the seller cannot rate their own). Items show ★ average (count) on the page and cards, with a folded **Ratings** list. (2) **Shop rating** = every rating of its items together (not an average of item averages), shown once there are **3 or more** ratings ("New" before that). (3) **Report count** = items of the shop VGC Admin **took down after a report**, counted once per item, over the last **12 months**; cleared reports never count, and **Put back** removes the item from the count. Shown to buyers only when 1 or more ("1 item taken down after reports"), always to the owner (Manage shop) and to Admin (shop card; All shops sortable by Newest / Lowest rated / Most taken down). Backend: `item_ratings` (one per order), running totals `rating_sum/rating_count` on items and shops, `order_rating_state`, `shop_strikes`, `POST marketplace/orders/{id}/rate`, `GET marketplace/items/{id}/ratings`; order, shop and shop-list reads carry them. Tested live (refusals for out-of-window, out-of-range and second ratings; a forced test rating moved the totals and was undone). Today: Digital Gaming Keystore shows 1 taken down (the burger); no ratings exist yet. |
| 2.182 | 2026-12-17 | §Marketplace **Keep it, at a split that reflects it** (owner): for a shop owner who insists on selling something outside what the shop is meant for, VGC Admin can now, from New & reported items: **Keep at its own split…** — the item stays (or, if taken down, goes back) on sale with a shop share for **that item alone** (`marketplace_items.admin_pct`; the seller is told and sees "Your share on this item: X% — set by VGC Admin"); it wins over the shop's and the kind's split, survives later shop-wide split changes and carries over to copies of the item; its reports are cleared (it is not counted as taken down). Or **Change the whole shop's split…** — every item of the shop moves to the new share (items with their own split keep it). Tested live on one item (70/30, then reverted exactly). |
| 2.183 | 2026-12-18 | §Marketplace **Sell page "Yours", richer** (owner): the plain list is replaced by three parts. **Needs you** — bold action cards with live counts that light up in colour when something waits: *Orders to fulfil* (one-time orders still to confirm, prepare or deliver), *Requests to accept* (buyers asking to subscribe or sign up for pay per use), and *Proposals sent back* (only when there are some); calm grey "all caught up" otherwise. **Your shops & businesses** — a card per shop with its banner, logo, status (Open / Waiting for approval / Not approved / Suspended), name, kind · way to pay · approved kinds, rating (or "No ratings yet"), your share %, items on sale, items taken down after reports, and a waiting request to sell another kind. **Single items** — My proposals. `GET marketplace/shops/me` now carries item count, strikes and pending kind requests per shop. |
| 2.184 | 2026-12-18 | §Education **Free seats of cancelled sessions close** (owner: Sneha's 3 free bookings with Vishal stuck "pending"): when a session is cancelled — by the teacher, by Admin, or automatically because it was never started — `session_cancel` refunded each seat and closed its order only when there was money to refund, so a **free** seat's order stayed "awaiting delivery" forever. It now closes such an order as **cancelled**. Data: Sneha's orders 101 (Class 9 Social Studies, session 38), 128 (World of Warcraft, session 43, not held) and 129 (wow, session 44, not held) closed as cancelled; no other stuck orders on any cancelled session; no money involved. |
| 2.185 | 2026-12-18 | §Marketplace **Move a single item into your shop** (owner): on Manage listing of an item a member listed on its own, **Move this item into one of your shops →** lists their shops — open ones that are paid the same way and approved for the item's kind can be picked; others are shown greyed with why ("it is a subscription shop", "not approved for digital goods", "not open yet"). The member picks a section (optional) and moves it: it joins the shop (managed there from then on), its photo becomes the shop photo, and **its split stays exactly as approved** — kept for this item (`admin_pct`, `split_origin = "proposal"`) so later shop-wide split changes do not touch it; the shop item row says "Your share on this item: X% — kept from its own approval". Refused if the item is held by Admin or has a change waiting for Admin. Backend `POST marketplace/items/{id}/move-to-shop`; tested live (wrong way to pay and wrong kind refused; a move kept 95/5; reverted). |
| 2.186 | 2026-12-18 | §Marketplace **Deleting items** (owner asked how): a single listing is deleted from Manage listing → **Delete listing**; shop items now have a **Delete** (bin) button on their row in Manage shop, with an in-place "Delete …? Delete / Keep". Rules (backend, both): refused while any order is still open — now including the preparing and dispatched phases; **refused for an item VGC Admin has taken down** (it and its reports stay, still counting against the shop); an item with no orders, reports or ratings is removed entirely, otherwise it is hidden and kept so buyers' order history and the shop's record stay intact; it leaves every cart. Also: Admin's **Looks fine** no longer lifts a take-down hold — only **Put back** or **Keep at its own split** does. Incident: while testing, the "Vegetable burger" (item 124) was soft-deleted — its hold had already been lifted by an earlier "Looks fine" — and was restored at once (off sale, not deleted, exactly as before). |
| 2.187 | 2026-12-18 | §Marketplace **Deleted items leave the shop** (owner: the "Vegetable burger" would not go away): an item with orders, reports or ratings is deleted by hiding it (kept as a record), but the shop page and Manage shop still listed hidden items, so it looked undeleted. `GET marketplace/shops/{id}` now leaves out deleted items. The burger is gone from Digital Gaming Keystore; its report still counts against the shop. |
| 2.188 | 2026-12-18 | §Marketplace **Close or delete a shop** (owner): Manage shop → **Close or delete**. **Close for now** (optional note for buyers, e.g. "Closed for Diwali, back on 5 Nov"): the shop leaves the market and every item goes off sale — each item's own state is remembered (`pre_close_status`); orders already placed and running subscriptions, plans and agreements carry on; while closed, items cannot be put back on sale. **Reopen** any time without approval (from Manage shop or the Sell page card, which shows "Closed"): items return exactly as they were (Admin-held or deleted ones stay as they are). **Delete**: for good, only when no order is open and no subscription, pay-per-use plan or agreement is running (it says what is still going); items without history are removed, others hidden and kept as records; the shop is kept as a record (status `deleted`) and leaves the owner's list. A shop waiting for approval is **withdrawn** the same way. A shop VGC Admin suspended cannot be closed or deleted by its owner. Buyers opening a closed shop see "Closed for now — …". Tested on a throwaway shop (close/reopen restored on-sale and off items correctly; delete removed history-less items; wiped). |
| 2.189 | 2026-12-18 | §Marketplace **Pay per use: pay as you go** (owner, from Vishal's "Computer access" with Wolfpack): the advance deposit is now **optional**. With none — or one too small to cover a single unit, like Vishal's 0.1 tk — the plan is **pay as you go**: the seller logs each session (e.g. 2 hours → 8 tk bill, then 5 hours → 20 tk), the buyer pays each bill; there is no deposit limit, but while a bill is **more than 3 days unpaid** no more uses can be logged ("Waiting for the buyer to pay an overdue bill") until it is paid; disputes go to Admin as before. With a deposit, it works as before (credit limit; overdue bills taken from it). Safety: taking a bill from a deposit now refuses if the deposit cannot cover it. The shop item editor no longer shows **In stock** for pay-per-use, subscription or agreement items, nor **Delivered within** for pay per use; deposit fields say "optional — leave empty for pay as you go" (shop editor and proposal form). Buyer's sign-up panel and the plan page explain pay as you go. Vishal's plan with Wolfpack is now pay as you go (its 0.1 tk stays held and returns at the end). Tested on a throwaway plan between test members (logged 8 + 20 with no deposit; blocked once overdue; nothing taken from the empty deposit; wiped). |
| 2.190 | 2026-12-18 | §Marketplace **Pay per use: buyer questions, session details, usage log** (owner, from Vishal's "Computer access"). (1) **The seller's questions are asked at sign-up**: the buyer-information fields a seller sets on an item now appear ("The seller asks") on the pay-per-use, subscription and agreement sign-up boxes, with required ones enforced; the answers are kept on the plan / subscription / agreement (keyed by question) and shown to both sides on its page. (2) **Each session has details**: date, **From** and **To** times (for hour or minute units the amount is worked out from the times; past midnight works), **Which one** (a station such as "Computer 1" — the seller's earlier stations on that item are offered as one-tap chips), **Used by** (empty = the buyer) and a note. The buyer can tap **"Yes, that was me"** on any session; paying a bill themselves also counts as confirming (a bill taken from the deposit does not). Confirmation moves no money. (3) **Usage log**: each plan page shows a day-by-day table (date, time, which one, used by, units, bill, status, confirmed) by month with totals (sessions, units, billed, paid/unpaid, confirmed count) for both sides; the seller also gets a **combined log per item across all buyers** (filter by buyer and month, links to each plan) from the plan page, the item's row in Manage shop and the single-listing manage page. Log Sheets stay separate (signed records); this log is the pay-per-use record. Tested on a throwaway plan (seller logs with times/station, bad time refused, buyer confirm, seller can't confirm, stations and combined log read; wiped). |
| 2.191 | 2026-12-18 | §Marketplace **Pay per use: the seller's session form** (owner: "a framework that caters to many things — a car per km, petrol per litre…"). Each pay-per-use item now has a **session form** the seller designs, replacing the fixed Which one / Used by fields of 2.190: (1) **How the amount is measured** — *Time* (From and To; hours, or minutes for minute units, worked out, past midnight too), *Meter reading* (start and end reading; the difference is billed — odometer km, pump litres, kWh) or *Amount* (entered directly — kg, prints, loads). The server works the billed amount out itself. (2) **The seller's own columns**, up to 8, each with a name, a type (text, number, choice from a list, date, time, photo) and *must fill* or optional; required columns and choice lists are enforced when logging; text columns offer earlier answers as one-tap chips; photos upload from the phone. (3) **Starting points**: Computer / room / court, Vehicle by km, Fuel by litre, By weight, By count — each fills the form and the unit, then everything is editable. (4) **Locked at the first sign-up**: once a buyer signs up, the measure and every existing column are fixed; the seller can only add new optional columns (enforced by the server). The form is set on the proposal form (pay step), in the shop item editor, and on a single listing's manage page; the buyer sees "Each session records: …" on the item before signing up. "Log a use", the bill rows, the plan's usage log and the seller's combined log all follow the item's form (meter rows show start → end; photo columns link to the photo). Items without a form log just an amount. Vishal's "Computer access" moved to the Time form with *Which one* and *Used by* (locked, since Wolfpack had signed up). Short units (km, kg, kWh) are no longer written "kms". Tested on a throwaway car-by-km item between test members: form edits before sign-up, lock after it (removing / renaming / changing the measure / new required column all refused; new optional column allowed), meter session 12,450 → 12,530.5 = 80.5 km billed 805, missing required column / choice not on the list / end below start refused, unknown columns dropped, time 23:00 → 01:30 = 2.5 h; all wiped. |
| 2.192 | 2026-12-18 | §Marketplace **Proposal form: going back** (owner: "no back / previous option"). The form had a Back button only at the very bottom of each step, under the photo and fields, so it was easy to miss on a phone; the arrow at the top left left the form altogether. Now: (1) **Back and Next stay pinned** at the bottom of the screen on every step; (2) a **step bar** under "Step N of M" names every step (Way to pay, What it is, Name, Photo, Stock, Price, Questions, Review…) — tap any step already reached to jump straight to it, backwards or forwards again (the current one scrolls into view); nothing is lost, and Review still checks every step before sending; (3) the **top-left arrow** goes to the previous step while the form is open (and leaves the form only from the first step). |
| 2.193 | 2026-12-18 | §Marketplace **Packs of uses: no hidden stock, no delivery date** (owner, from Vishal's "Petrol"). Two leftovers of the one-time item form: (1) the shop item editor sent a hidden stock of 10 for usage-shop items (since 2.189 hid the field), so a pack could only be sold 10 times; (2) packs kept a "delivered within N days" promise — shown on the item page and forcing the seller to promise a delivery date when confirming each order, though a pack is used over weeks (it never limited disputes: pack buyers can dispute any time while it is active). Now: a pack has an optional **Packs you can sell** — empty means **no stock limit** (stored as 1,000,000 and shown as "no stock limit"; the item page shows no stock count); pay per use, subscriptions and agreements never have a stock limit; none of the four has a delivery time (stored 0 — no "Delivery" row on the item page); confirming a pack order needs only the note — it starts the pack, and the seller records each use on the order. Applied in the shop item editor, the proposal form (pack: "How many packs?" with no delivery step), and on the server (shop items add/edit, proposals, Admin approval of a proposal with no stock stated). Vishal's Petrol (#131, no orders yet) set to **4 uses per pack** as its description says (was 3), no stock limit, no delivery days. Pack meaning confirmed: one purchase = the pack's uses (quantity 2 = 8); the seller taps Record 1 per use; after the last use the buyer's 3-day window runs, then the money is released. |
| 2.194 | 2026-12-18 | §Marketplace **The rulebook of item kinds** (owner: "robust enough that it gives no misleading information, without checking case by case"; from Wolfpack's Petrol order #130 showing "Expected by 18 Dec 8:21 am" — the confirmation time 2.193 sent as the promise). Each screen used to decide for itself what to show per kind (24 such checks on the order page alone). Now one rulebook lists, for every kind — product, service job, lifetime access, rental, period pass, session ticket, pack of uses, pay per use, subscription, agreement — whether it is ordered or signed up to, its stock (a count / an optional limit / none), whether it has delivery days, what the seller states on confirming (a promise date / a validity window / nothing — it just starts), the name of that date (Expected by, Work done by, Access given by, Handed over by, Session on), whether it has prepare→dispatch phases, a uses counter, a validity window or a return date, and one line on what happens after confirming. The order page (promise card, uses / pass / rental cards, confirm box, record-use buttons, timeline wording, deadline notice), the item page (delivery and stock lines), the shop item list and the proposal form's supply step read from it; an unknown kind is treated as a product. A test fails if any kind a seller can pick lacks a complete, consistent entry, and checks that no kind's order page can show a promise or delivery date the kind doesn't have. The server follows it too: a pack's confirmation stores no promise date; packs, passes and session tickets get no delivery deadline on new orders and no delivery days on new proposals. Order #130's stored promise date cleared (nothing else on it changed). Passes and session tickets no longer ask for delivery days on the proposal form. |
| 2.195 | 2026-12-18 | §Marketplace **Use log for packs and session tickets** (owner: "no record of when and by whom a use was used — problems if there are disputes"). "Record 1" used only to lower the count. Now each recorded use is its own entry (new table `order_uses`): use number, when it happened (defaults to now; earlier times allowed, the future refused), who recorded it, the seller's own columns and a note. **The seller designs the columns** for a pack with the same designer as pay per use, without the measure (one use is one use) — e.g. vehicle no., litres, station, pump-meter photo — on the proposal form, the shop item editor and a single listing's manage page; required columns and choice lists are enforced by the server; it is fixed once the first buyer orders (only new optional columns after). **Recording** (seller, on the order): when, the columns (earlier answers as chips), a note, and 1 or all remaining — several at once still make one entry per use; finishing the pack asks once more. **The order page** shows the use log to buyer, seller and VGC Admin (in a dispute): "Use 2 · 18 Dec 5:43 am · Vehicle no.: … · Litres: 28 · recorded by …". The buyer taps **Yes, that was me** per use (✓ Confirmed), or **Something wrong with this use?**, which opens Involve VGC Admin with that use named. A use counts as soon as it is recorded (owner-approved: the buyer's confirmation or dispute is the check). Uses recorded before the log began show as "N uses were recorded before the use log began". Also fixed: packs and session tickets bought **through the cart** got 0 uses (only Buy now set them), so no use could ever be recorded on them; the cart now sets uses = uses per pack × quantity. Tested on a throwaway pack order between test members (missing required column, choice not on the list and future time refused; unknown columns dropped; numbering 1–4; only the buyer can confirm; the last use completes the pack and starts the 3-day window); all wiped. Petrol #131 has no columns yet and stays open for Vishal to design (Wolfpack's #130 has no uses recorded). |
| 2.196 | 2026-12-18 | §Marketplace **Subscriptions: any cycle, by time or by sessions; seller's start rule** (owner: "let the seller decide how he gets paid … after every session, every hour …; the buyer can decide when it starts"). (1) **How often**: the seller picks *By time* — every N days, weeks, months or years (e.g. every 3 days, 2 weeks, quarterly, yearly) — or *By sessions or hours* — every N sessions/hours/classes/visits (any word), a **block paid ahead**: the subscriber pays the block at sign-up; the seller records each session (same use log as packs, 2.195: when, the seller's own columns, note; the subscriber confirms each, "Yes, that was me"); when the block is used up the next block falls due at once (paid by the subscriber, or from the deposit the next day; recording waits until it is paid). Paying after *each* session or hour is pointed to Pay per use ("each use is billed after it happens"). Stored in the existing period field as codes ("2w", "15d", "3m", "1y", "8u:session"); old week / 15 days / month subscriptions run exactly as before. Month cycles keep the start day (a 31st becomes the month's last day). Stopping a block subscription ends it after the paid block (an unpaid, unused next block is dropped); the seller's notice is one more block. (2) **When it starts**, by the seller's rule: the subscriber picks the date — optionally only within N days, on chosen weekdays, or on a given day of the month (checked on the server too); a **fixed date** (a batch — sign-ups after it has passed are refused with "ask the seller about the next one"); or **the day the seller accepts** (the first period is dated then). Set in the proposal form ("How they pay, and when it starts") and the shop item editor; shown on the item page, the subscribe box (with the date limits), the subscription page ("Block 2 · 2 of 8 used", sessions log, Record a session for the seller) and My agreements. Tested: period dates for 1m (31 Jan → 28 Feb), 3m, 2w, fortnight, 1y (29 Feb), month; start rules (weekday, within-days, fixed future/past, accept); a throwaway "every 3 sessions" subscription between test members — required column enforced, block 1 used up → block 2 due, recording refused until paid, subscriber confirm, stop drops the unpaid block; all wiped. |
| 2.197 | 2026-12-18 | §Marketplace **Subscriptions: the advance deposit is optional** (owner: "can be 0"). The seller may leave it empty (proposal form, shop item editor; the server accepts 0 on new listings, edits and proposals — editing a proposal or shop item to 0 now sticks; pay-per-use proposal edits likewise). Without a deposit, a payment still unpaid the day after it falls due **pauses** the subscription until the subscriber pays (it already worked this way when a deposit ran short); with one, it is taken from the deposit as before. The subscribe box says "No deposit" and "Unpaid the day after it falls due, the subscription pauses until you pay", and charges only the first payment; the subscription page shows "Deposit held: None — a late payment pauses it until paid" and due/overdue lines and pause notices (in the app and in notifications) no longer mention a deposit that doesn't exist. |
| 2.198 | 2026-12-18 | §Marketplace **Start handshake (start code)** (owner: "an OTP-like mechanism between buyer and seller that marks the start … more trust, fewer disputes"; not for one-time orders). For subscriptions, pay-per-use plans, service agreements and packs of uses, once the seller has accepted (a pack: once its order is confirmed) the buyer's page shows a **4-digit start code** (valid 24 h, "New code" any time, only the buyer sees it). The seller enters it on their page → "Started 18 Dec 4:10 pm — confirmed by both"; 5 wrong tries lock entry for 15 minutes. Online / not meeting: the buyer can tap **"It has started"** themselves. Can't get the code: the seller can **start without it** — the buyer is notified and has **3 days** to say "It didn't start" (with a note), which goes to **VGC Admin**, who decides on the item's page ("It has started" / "It hasn't", with a note to both); unchallenged, it counts as started after the 3 days and shows "started by the seller"; entering the buyer's code meanwhile makes it "confirmed by both". **What waits for the start** (server-enforced): a subscription's first payment is not released to the seller; pay per use — no uses can be logged; a pack — no use can be recorded; a service agreement — no payment can be made. **Optional per-use code**: the seller can tick "Ask the buyer's code for each use" (packs, pay per use, session subscriptions — in the proposal form, shop item editor and a single listing's manage page); each recorded use then needs the buyer's current use code (shown on their page, changes after every use) and counts as confirmed by the buyer. Nothing running was affected (no active plans, subscriptions or service agreements; Wolfpack's Petrol #130 had already settled). Also fixed: the subscription "confirm a session" endpoint from 2.196 had not been deployed (folder pushes skip new files) — now live. Tested on throwaway pay-per-use plans between test members: blocked before start; wrong code refused; right code → started; per-use code required, accepted once, refused when reused; seller-start → not started during the 3 days; buyer objection; only VGC Admin can decide; Admin "not started" resets it; all wiped. |
| 2.199 | 2026-12-18 | §Marketplace **"Where and how" for services; warnings in the listing form** (owner, from Wolfpack's note on Vishal's "Std 5th": "Is it online or offline … where is the link or address?"; a pre-purchase chat was considered and **rejected by the owner**). (1) Service listings (in person or online live; a service shop's items) now carry **Where and how it happens**: *In person* — the area or address (required) — or *Online* — the platform (required) and when the link is shared (when I accept / before each session / in the order note) — plus optional timings. Asked in the proposal form (Name and describe step), the shop item editor and, for single service listings, Manage listing; required by the server for new service items and proposals (`where_how_clean`); shown on the item page ("Where & when") and in the subscribe, pay-per-use and agreement boxes. Existing items without it keep working; their seller is asked for it on the next edit. (2) **Warnings** (allowed, but probably not meant) in the subscription part of both forms: a batch start date of today ("from tomorrow nobody can sign up") or already passed; daily (or every 2–3 days) billing with the monthly total ("Subscribers pay 5 every day — about 150 a month. Is that what you mean?"). The shop editor no longer saves "Ask the buyer's code for each use" on a time-based subscription (it has no effect there). |
| 2.200 | 2026-12-18 | §Marketplace **How to join; one code instead of two** (owner, from Wolfpack's "Std 6th" subscription: the seller had nowhere to give the class link; the buyer gave a start code and then a different use code for class 1). (1) **How to join**: every subscription, pay-per-use plan, service agreement and pack order has a private box the seller fills with the link, address or instructions; only that buyer and the seller see it; the seller can change it any time (e.g. a new link before each class) and the buyer is notified; a link shows an "Open the link" button. For online listings, until it is filled the seller sees "Share the class link with the buyer" (highlighted) and the buyer "Waiting for the seller to share the link". Stored on the start record (`start_marks.join_info`). (2) **One code**: when the seller asks for the buyer's code at each use, that code is also the start code — the buyer sees one code ("read it to the seller at the start and at each use; it changes after every use"); recording the first use with it starts it (or the seller can enter it under Start); recording is no longer blocked before the start in that case. Without per-use codes, the separate start code is unchanged. Server: the use-code check runs before the start gate and marks the start on the first correct use. Tested on throwaway pay-per-use plans: the buyer's start code equals the use code; logging without a code refused; with it, logged, confirmed by the buyer and started; the start via "Confirm the start" accepts the use code; only the seller can set How to join; wiped. Vishal's "Std 5th" / "Std 6th" still need Online + platform added and a later start date (both batches started 18 Dec). |
| 2.201 | 2026-12-18 | §Marketplace **Group subscriptions: sessions run once for everyone** (owner: "100 students → 100 codes and the same teacher/topic typed 100 times would be chaotic"). A subscription is now *One-to-one* (as before) or *A group (batch)* — chosen in the proposal form and the shop item editor. For a group the seller **schedules a session once** (when, how to join for everyone, their own columns — teacher, topic, homework — and a note; every enrolled student is notified) from Sessions (Manage shop item row, a single listing's manage page, or the subscription page). The session shows **one 4-digit session code**; each student enters it on their subscription page to check in (open 15 minutes before to 3 hours after the start); the seller sees the register live ("3 of 5 present") and can mark a student present by hand (e.g. watching the stream but forgot the code), **excuse** a student with a reason (told in advance — ill, a wedding), or undo. **Charging (owner's rules)**: finishing a session charges **every enrolled student one session, present or not, except those excused**; a student whose block is unpaid isn't charged ("payment due"); a **cancelled** session charges nobody and everyone is told with the seller's reason; time-based subscriptions only record attendance. A session left open finishes by itself 6 hours after its start. Students see the next session (details, Open the link, check-in), the ones after, and their record per past session (Attended / Missed — charged / Excused — not charged / Cancelled). In a group the first session held is the start (no start codes); the per-use code option doesn't apply. **Money waits for delivery (new subscriptions)**: a block is paid to the seller only once it is used up, a time period only once it has ended — each then gets the buyer's 3-day window. **Seller ends now**: "End now and refund what wasn't delivered" returns the undelivered part of the current payment (unused sessions' share, or the days not yet reached; all of it if not started), drops unpaid periods, and pays the seller the delivered part after 3 days. Tested on a throwaway "every 3 classes" group with three subscriptions: missing required column refused; wrong code and out-of-window check-in refused; check-in, excuse; finish charged the checked-in one (2 of 3 left), not the excused one, and noted "payment due" for the unpaid one; cancel charged nobody; End now refunded 4 of 6 for two undelivered classes and left 2 to the seller after 3 days; wiped (test refund reversed). |
| 2.202 | 2026-12-18 | §6.0 **The four ways to sell — founding rule** (owner, a design discussion; document only, nothing built). One principle: the money is secured before anything is handed over. Sorting test: owned at the end → One-time; either side can walk away any day → Subscription (the seller comes on schedule) or Pay per use (the buyer comes when they want); bound by a signed paper for a term → Agreement (held items and contracted services such as an AMC). Pay per use = bill or hold first, use, settle. Subscription = with a deposit (billed after delivery, paid from the deposit if unpaid) or without (pay first); zero deposit allowed; a deposit must cover one cycle; covered / not-covered before each delivery. Agreement = deposit required, billing by time only, a missed payment ends it after a grace period (daily none, weekly 1 day, fortnightly 2, monthly 7), the seller takes only what is owed plus damage. §6.0.6 lists where the app still differs. |
| 2.203 | 2026-12-18 | §6.0.6 **The four ways to sell, built** (owner: "start building … finish this completely"). Pay per use is money first: a use is logged only while the money held covers a unit, the buyer's code shows only when covered, an overrun is paid before the next use, pay-as-you-go removed. A subscription with a deposit of at least one cycle is billed after delivery (deposit only at sign-up; unpaid bill taken from the deposit a day later; pauses "Not covered" when the deposit can't cover unpaid bills plus the next period, resumes that day once paid); a deposit between 0 and one cycle is refused. Agreements and property leases need a deposit, paid by the tenant after acceptance and held by VGC before the signed paper can start it; daily payments allowed; grace day 0 / week 1 / fortnight 2 / month 7 with one warning; a payment missed past grace ends it, owed payments are taken from the deposit, later ones dropped; the owner has 7 days to claim damage or release, the tenant accepts or disputes in 3 days, VGC Admin decides disputes, the rest returns. Service agreements start only on a signed upload (policy-document shortcut removed). Covered / Not covered banner on plans and subscriptions. Tested on throwaway plans, subscriptions and an agreement between test members 34 and 35 (refusals, overrun, close blocked, billing after delivery, deposit draw, pause and resume, End now billing 1 of 4 sessions, deposit gate, grace warning, missed-payment end, capped claim, dispute, Admin decision); test money reversed to 0, data and test functions removed. |
| 2.204 | 2026-12-18 | §6.0 **Worked examples in the listing forms** (owner: "clear guidance in the form of examples or remarks so that it will be super easy for members to fill fields"). Under every money field — a subscription's deposit, an agreement's deposit, the money a pay-per-use buyer adds at sign-up — a "How it works" box works the rule out with the seller's own price and deposit as they type (sample numbers until the price is set), in the Sell form and the shop item editor, and again on the price step. E.g. 70 a week with a 70 deposit: "The buyer pays only the 70 deposit to start … It covers one week at a time … A deposit of 140 avoids that wait." The price step now also refuses a subscription deposit below one cycle's price (before, it was refused only on sending). |
| 2.205 | 2026-12-19 | §Marketplace **Proposal form: Back and Next no longer pinned** (owner: the buttons floating over the form while scrolling are "very annoying"). Back and Next sit at the end of each step and scroll with the form. Replaces point (1) of 2.192; the step bar and the top-left arrow still go back from anywhere in a step. |
| 2.206 | 2026-12-19 | §Marketplace **Item page: price, facts and quantity in one card** (owner: the unit price / reaches you as / how you pay / type / stock table was "not very attractive"; make it "meaningful and pleasant to read"). The label-and-value table is replaced by one card: the price in large type with what it pays for; then one line per fact, each leading with the answer and explaining it below ("Within 3 days — From the day you order", "30 days of access — The seller confirms the exact dates", the address with its timings); then quantity with the stock beside it ("12 available", "Only N left" at 3 or fewer, "Sold out" with no quantity buttons). A service that states where it happens does not repeat "In person" / "Online" as a separate line. A price of 0 reads "Free". The same style shows the terms of subscriptions, agreements and pay per use, and appears in the Sell form's preview. Prices, rules and buying are unchanged. |
| 2.207 | 2026-12-19 | §Marketplace **Sell form: examples follow the whole path chosen** (owner: as the form goes deeper the five examples per tile "get misaligned" and stop serving their purpose). Examples were looked up by one step alone, so One-time → Services → Online live still offered "AC service" as a service job. Now each of the form's 28 paths (way to pay, then what it is, how it is delivered, how it is paid) has five examples written for it, and every tile higher up draws up to six from the paths below it, so an example that leads a member to a tile is still shown on the next step. The sample name, short summary and tags in the empty boxes follow the path too. Tile definitions no longer carry examples of their own. The Sell page tiles and the open-a-shop page use the same examples. Replaces the per-step example lists of 2.165. Source: `exampleTree.ts`, which also decides the delivery and payment choices the form offers; its tests refuse a path without examples, an example used twice, or one that disappears on the next step. |
| 2.208 | 2026-12-19 | §3.8/§4/§6 **Marketplace prices and payments in points** (owner: "Every marketplace will display its price only in points… Buyer will have to pay using their points wallet only… the received points will be getting converted back into tokens… they will split as per the agreed percentage"). Sellers still price, and are paid, in tokens; a buyer sees and pays points only: **points = tokens × the live PTS rate, rounded to whole points** (at least 1). **On payment** the points go from the buyer's points wallet into the PTS Point Pool, and the same value in tokens comes out of the PTS Token Pool; what the pool lacks comes from VGC Admin's token wallet, which may go below zero. Those tokens are then held and split exactly as before. **A purchase carries no PTS tax** — the 2.5% applies only to a member's own conversions — and is not a conversion: it does not reset the rate's High → Low slide (2.127). **The price moves for buyers**: shown as today's price and fixed when they pay; if it has risen since the page opened, the payment stops and shows the new price. Subscriptions, usage bills and service agreements charge each payment at that day's rate; deposits are held in tokens, with the rate they were paid at. **Short of points**: the buyer sees how many more they need, with Earn points and Convert tokens (amount worked out, tax included). **Refunds return the points paid**, at the rate paid; anything paid in tokens before this date refunds in tokens. **Still in tokens**: property rentals, agreement fees, blog-rights sales, and the platform's own fees. Sellers, teachers and VGC Admin see tokens; the Sell form shows the seller's price and what a buyer pays in points today. Stored: orders.pts_rate and points_paid; pts_rate on sub_periods, usage_entries and lease_rents; deposit_rate on subscriptions, usage_plans and leases. **Open, owner to decide**: (a) an item with a VGC share under 2.5% lets two members turn points into tokens without the 2.5% tax by a fake sale; (b) converting tokens after a quiet spell gives the slid rate, and the conversion itself puts the price back to High. Not yet tested with a real purchase. |
| 2.209 | 2026-12-19 | §3.4/§3.6 **INR for tokens only against an invoice** (owner: "they need to tag the item, then the app will generate an invoice after they tag the item, and against invoice INR will be released"). The typed amount is gone: Surrender tokens lists the member's **completed sales not yet paid out**; they tag one or more, and the app makes a numbered invoice (VGC/year/request number) with the seller, each item, its buyer, date, tokens and INR at the surrender rate. The invoice is kept as issued, never rebuilt, and can be printed or saved as a PDF. Tokens are held as before (2.48, 2.105); VGC Admin sees the invoice with the request and pays as before. **A sale is paid out once**; a rejected or cancelled request returns the tokens and frees its sales to be tagged again. **What counts**: any token payment for something sold on the app — marketplace orders, subscriptions, pay per use, agreements and rent, courses, classes, tests, blog tickets and blog-rights sales, and a pioneer's share of season tickets — at the seller's own share, once settled. **What doesn't**: bought or converted tokens, deposit claims for damage, and contracts (paid in points). Tokens that did not come from a sale can be spent, not cashed out. **Spent tokens**: the invoice covers only what the member still holds, oldest sale first. **Older sales** count, less what the member had already cashed out (taken from the oldest sales first). Requests made before this date have no invoice and finish under the old rule. The invoice is VGC's own template until the owner's CA has reviewed it; it does not call itself a tax invoice. Stored: surrender_lines (one row per sale tagged), invoice_no and invoice on token_surrenders; new `GET me/sales`, and `create` takes the tagged sales instead of an amount. Not yet tested with a real request. |
| 2.210 | 2026-12-19 | §3.4/§6 **VGC buys from the seller and sells to the buyer: bills, invoices and the seller MOU** (owner: "Sellers will give their bill or invoice to vgc and not to actual buyer"; "for every sale through vgc, seller need to give a bill then only he gets his order is marked as complete"). **Seller MOU**: ten short clauses, agreed to once per version, with the words kept as agreed; an under-18 member also confirms that a parent or guardian agrees. Without it a member cannot propose an item, open a shop or add to it, accept an order, subscription, pay-per-use plan or service agreement, submit a delivery, or ask for INR. Listings already up stay up. VGC Admin sells as VGC and needs none. **Seller's bill**: a delivery is not accepted without a bill made out to VGC — the app makes it in the seller's name, or the seller uploads their own (photo or PDF, with an optional number). Sales that complete by themselves (tickets, classes, packs, subscription, usage and agreement payments) get an app-made bill, as the MOU allows. Every bill is listed under Sell → My bills. **Buyer's invoice**: VGC's own, for each paid order and each subscription, usage or service agreement payment, less anything refunded; shown in points (tokens for purchases before 2.208), with no INR value. **INR request** (amends 2.209): the paper is now a **Payment request** listing the bills, so a sale is not billed twice; requests made earlier keep the heading Invoice. "Sold to" reads "Delivered to". **Not covered**: rent on a shop or home is between owner and tenant, so it has no bill or invoice, though its tokens can still be surrendered for INR; blog-rights sales have a seller's bill but no buyer's invoice yet. The wording of the MOU and papers is VGC's own draft until the owner's lawyer and CA have reviewed it; none calls itself a tax invoice. Stored: seller_mous; item_title and seller_bill_* on orders. New: `GET/POST marketplace/seller-mou`, `GET marketplace/bills`, `GET marketplace/papers/{kind}/{id}`. Bill and order invoice checked on a real order; not yet tested by a real seller agreeing and delivering, nor with a real subscription, usage or agreement payment. |
| 2.211 | 2026-12-19 | §3.3/§3.4 **Buying tokens: what they are for, and a bill from VGC** (owner: like a games arcade, where money at the counter buys coins for the machines, "what VGC is actually selling the tokens for is for the community"). **Terms**: seven short clauses, agreed to once per version before the payment page, with the words kept as agreed — tokens are for use on VGC only; not a deposit or an investment and earn no interest; bought tokens can't be turned back into INR; pay for your own account only. If a payment was a mistake or the tokens can't be given, and VGC Admin is told before they reach the wallet, VGC Admin returns the money by hand. An under-18 member also confirms that a parent or guardian agrees. Without it a Token Purchase declaration is refused; donations, grants, sponsorships and investments are unaffected. **Bill**: every verified token purchase, past ones included, has a numbered bill from VGC (VGC/T/year/declaration number) with the ₹ paid, tokens given, price per token and UPI reference, opened from My declarations or by VGC Admin. The price (₹10 a token) and VGC Admin's check are unchanged. **Rent** (amends 2.209 and 2.210): tokens received as rent on a shop or home can be spent on VGC but not surrendered for INR, since no sale goes through VGC there — until a lawyer has looked. Service agreements still count as sales. **Known and left as is**: tokens share one wallet, so a seller who spends the tokens from a sale and later buys more can still claim INR for that sale, once. The terms are VGC's own draft until the owner's lawyer and CA have reviewed them, and whether GST falls when tokens are sold or spent is a question for the CA. Stored: token_terms. New: `GET/POST token-terms/mine`, `GET declarations/{id}/bill`. Bills checked on two real purchases; not yet tested by a member agreeing and buying, nor with a real rent payment. Also fixed, both from 2.210: VGC's invoice for a pay-per-use or service agreement payment failed to open, and the order page's lookup of the seller's bill. |
| 2.212 | 2026-12-19 | §3.4/§6 **Rentals the way Turo does it: an owner is a seller like any other** (owner: "run shops and homes the way Turo does … why we dont do what turo does?"; amends 2.143–2.146, 2.209–2.211). The special rule for rent is gone, since the same shop could already be sold as a marketplace agreement. **Rent is a sale**: each rent paid gives the owner a bill to VGC and the tenant VGC's invoice (VGC/A, "Rent, month n"), and the tokens can be surrendered for INR like any other sale. The tenant still pays rent in VGC Tokens, not points. **Seller MOU**, version 2: now covers shops and homes — rent is paid through VGC and billed to it, while owner and tenant sign their own rent agreement and stay responsible for the place and for that agreement. Everyone agrees again. An owner needs it to list a property, to draft a lease as its owner, and to accept a request. **Signing** is always arranged by the two sides; the option to have VGC Admin arrange it for a quoted fee (2.143, 2.144) is no longer offered. They are told to write in the agreement that rent and deposit are paid through VGC. **Photos of the place**: owner and tenant each add photos at move-in (from when both accept until it ends) and move-out (from when it is active until the deposit is settled), up to 60 each, showing who added them and when; they can't be removed, and VGC Admin looks at them when a deposit claim is disputed. VGC Admin approves nothing, and is needed only for such a dispute. VGC's share of rent is unchanged (minimum set by VGC Admin, 0% to start). A version with VGC as authorised property manager was considered the same day and not released. **Open**: whether owners and sellers can both be paid INR this way is a question for the owner's lawyer. Stored: leases.movein_photos, leases.moveout_photos. New: `POST leases/{id}/condition-photos`. Live, but not yet tested with a real rental: the rent bill and invoice, the photos, and INR for rent. |
| 2.213 | 2026-12-20 | §20 (new) **Payments made directly between members, starting with the student fee book** (owner: "I am good to continue. You can start"; then "you can add a separate section"). A new section for features where the money goes straight from one person to the other and VGC only keeps the record. **Nothing earlier is removed or changed**; §§1–19 still describe the rest of the platform. First feature, live: a teacher keeps a fee book for each batch; the app bills each student every month, reminds the parent, and gives a receipt once the teacher says the money has reached them. The parent pays the teacher's own UPI ID, or cash. No VGC Tokens, VGC Points or VGC Admin wallet is involved, so the PTS rate is untouched. A parent with a VGC account agrees first; a child's record is only a name, batch and fees. |
| 2.214 | 2026-12-20 | §13.2 **Investment closed to members** (owner: investment from members is "not needed now", then "You can hide"). Taking money from members for a fixed return is not something an individual may offer in India: the Banning of Unregulated Deposit Schemes Act 2019 bans asking for such money as well as accepting it. So the option is gone from the app: no Invest shortcut on the Wallet, no Investment among the purposes of a payment to VGC, no invitation on the Financial screen, and the old "new investment" link opens Financial. The server refuses a new investment and an Investment payment declaration with "VGC is not taking investments." A member who already has an investment still sees it on Financial, and VGC Admin's investment screens are unchanged. §13.2 and §4.7 stay written down for the record; they are not on offer. |
| 2.215 | 2026-12-20 | §20.7 (new) **The smaller VGC, for now** (owner: "remove all the objectionable things for now till we figure out and redesign things", then "Yes, build the smaller app now"). When sign-in opens, members get five tabs: **Home, Fees, Classes, Library and Profile**, plus Groups. Lessons and blogs are **free**. Everything that uses tokens, points, cash-out or money held by VGC is **closed, on the server as well as on screen**. Member sign-in itself is still closed until the owner says so. Nothing is removed from this document or from the data: the other sections describe parts that are closed for now, not dropped. |
| 2.216 | 2026-12-20 | §20.8 (new) **Paying a class fee online, in practice only** (owner: "Yes, build the Pay button in practice mode"). VGC Admin can try the whole payment on Cashfree's test server with a made-up fee: press Pay, pay on Cashfree's page, come back, see a practice receipt. No real money moves, no member sees it and no real fee changes. Real online payment is **not** decided: 20.1 to 20.7 stand, and parents still pay the teacher directly. |
| 2.217 | 2026-12-20 | §21 (new) **Version 1 in rupees: the first part** (owner: "INR everywhere"; "Yes, start building the first part"). The main VGC as a rupee business: prices in ₹, VGC's share 10% of a sale and 5% of rent, VGC holds no deposits, the seller bills the buyer and VGC bills the seller only for its share, blogs publish at once, tests give marks. Tokens, points and the parts built on them, contracts, gaming, donations, grants, investment and loans are hidden, not removed. Built and tested on its own branch, behind a switch that is off. **Not live**: members and VGC Admin still see the smaller VGC (20.7). Payments are the second part and wait for the payment company. Everything before this section stays as the record of how VGC worked until then. |
| 2.218 | 2026-12-21 | §21.10 (new) **Delivery within 30 days, in version 1** (owner: "Yes, add the 30-day delivery limit"). The payment company holds a seller's part for 45 days at most, so nothing may take more than 30 days from payment to delivery. Built behind the version 1 switch; **not live**. Version 2 keeps its 90 days. |
| 2.219 | 2026-12-21 | §21.11 (new) **One month at a time, in version 1** (owner: "Yes, sell them one month at a time"). Passes, packs of uses and subscriptions run for a month at most and start within 7 days of paying. Long courses were already sold session by session (2.93, 2.99); a session or a test can now be paid for from 30 days before. Built behind the version 1 switch; **not live**. Version 2 is unchanged. |
| 2.220 | 2026-12-21 | §21.12 (new) **Unused uses, in version 1** (owner: "Yes, seller keeps it, tell the buyer before paying"). When a pack or a block ends with uses left, the seller is paid in full. The buyer is told on every page where they can pay. Built behind the version 1 switch; **not live**. Version 2 is unchanged. |
| 2.221 | 2026-12-21 | §21.13 (new) **The last token wording in version 1**, found when the owner asked for a check: links shared outside the app, notices that gave a price in points, test marks on a member's page, and the app's install description. Built behind the version 1 switch; **not live**. |
| 2.222 | 2026-12-21 | §21.14 (new) **The public website of version 1, and sign-in by invitation** (owner: the pages the payment company reviews should describe what VGC actually is). Seven pages rewritten for the rupee marketplace; one invited reviewer can sign in while everyone else stays out. Built; **not live**. |
| 2.223 | 2026-12-21 | §21.15 (new) **Version 1 goes live, and anyone may look without signing in** (owner: “anyone on internet should be able to see our site. Login is not mandatory”; gaming and test entries hidden “for now”). Sign-in stays closed; nothing can be bought yet. |
| 2.224 | 2026-12-21 | §21.16 (new) **Sign-in and joining open to everyone** (owner: “Yes, open sign-in and joining for everyone”). Buying still waits for the payment company. |
| 2.225 | 2026-12-21 | §21.17 (new) **Visitors browse first** (owner: “even visitors can browse through the main content without worrying much about the login screen… a separate login or sign up button, like standard websites”). baroda.app opens on Browse; Log in and Sign up buttons in the top bar; app links open the visitor page. |
| 2.226 | 2026-12-24 | §21.18 (new) **VGC takes 16% of everything it helps a seller sell or rent out** (owner: “everything, regardless of rent, anything. If VGC helps the seller, VGC takes 16%”). Replaces the 10% and 5% of 21.4. Published the same day. |
| 2.227 | 2026-12-24 | §21.19 (new) **Suggested shares: 8.5% of what is lent out and given back, 16% of the rest, and each can be changed** (owner: “it's a suggested rate… but they can be changed”). Refines 21.18. Published the same day. |
| 2.228 | 2026-12-24 | §21.20 (new) **Points as a rupee discount, half and half** (owner: “Now you can proceed with this half and half. We'll have to see how it works”). VGC Admin's three wallets, the discount rule, the refuelling, and 2.6% as VGC's lowest share. Published the same day with points discounts switched off. |
| 2.229 | 2026-12-24 | §21.21 (new) **A private site, built block by block** (owner: “I would like to make this block by block”; “For others, the site remains frozen as it is right now”). baroda.app stays as it is; new.baroda.app is only for the people the owner names. Block 1 is live there: signing in, a home page with three rooms, and the profile. |
| 2.230 | 2026-12-24 | §21.22 (new) **Block 2: the fixed rules and communities** (owner: “build Block 2 with ₹40 shown as fair pay… for understanding only, not for committing”; Vishal is Admin of the Baroda community, Sneha may join it or start her own). Live on the private site only. |
| 2.231 | 2026-12-25 | §21.23 (new) **The fixed rules in full: points per hour and the common pool** (owner: the rules page did not stress a member’s points per hour, “the main thing that can close/sleep their account”, and did not explain the common pool enough). Same locked rules, shown in full. Private site only. |
| 2.232 | 2026-12-25 | §21.24 (new) **Why points matter and what they can do** (owner: the rules say how points move “to some extent” but not their “importance and potential”). Private site only. |
| 2.233 | 2026-12-25 | §21.25 (new) **Rules page: member things first, Admin things last** (owner: hours given back are taken off the hours since joining; what the Admin’s pool may be spent on; points work only in their own community and linked ones; a member picks the reviewing community; order of the page). Private site only. |
| 2.234 | 2026-12-25 | §21.26 (new) **The word “rate”, and clearer rules** (owner: name the points per hour, with “personal, community or contract as prefix”; say how a contract credits time to the giver; “reset”; the wallet goes from 12,000 to 0; reviewing is work too; the standard table; the pool is one community’s own; two types of deposit; the Admin decides what is for the common good). Joining two communities for good: raised by the owner, not decided. Private site only. |
| 2.235 | 2026-12-25 | §21.27 (new) **Communities stay independent; links are for the members** (owner: “both communities can still remain separate and independent”; the community that reviewed the work gets the 30%; a community with “bogus work reviewed” loses its credibility and “other communities will simply walk away from them”). Settles the point left open in §21.26. Private site only. |
| 2.236 | 2026-12-25 | §21.28 (new) **The rules people want to read; contracts already started still finish** (owner: “let contracts already started finish”; “can you modernize it? Like give it a charm… people are willing to read it”, as the wallet screen does). Private site only. |
| 2.237 | 2026-12-26 | §21.29 (new) **Block 3: the Admin’s two points pools, the ₹ discount pool and the ledger** (owner: “admin of a community just needs to specify inr in inr discount pool”; “admin cannot take it out… it’s like an assurance from the USB admin”; “Yes, build Block 3 this way on new.baroda.app”). Fair pay and tax are no longer asked for. Private site only. |
| 2.238 | 2026-12-26 | §21.30 (new) **A community’s name is unique and fixed for ever; the Admin adds rupees and offers contracts** (owner: “Ensure that Community name should be unique. And should not be changeable”; “there should be a button to top up inr”; “Admin can issue his need as giver for a contract”). 40 rules. Private site only. |
| 2.239 | 2026-12-26 | §21.31 (new) **The original VGC contract is back, inside a community** (owner: “In original VGC that we had… it had good flow as well as rich element… So that can be reinstated”; “admin can list a contract but can fulfill it on his own too. As it is admin whose credibility is at stake”; “time should be universal”). What the Admin’s pool pays is open to every member. 41 rules. Private site only. |
| 2.240 | 2026-12-26 | §21.32 (new) **Contracts by fixed rules, without the Admin; points sent between members** (owner: “admin has no role. Instead, it is all system driven. and there will be straightforward rules so that both parties knows”; “a contract can have multiple takers… it is upto giver to decide”; “bring in point transfer between members of same community”). The points wait in escrow from the moment a taker is chosen; both agree, or the agreed day and three days decide. 49 rules in six parts. Replaces the Admin’s decision and the 5% of 21.31. Private site only. |
| 2.241 | 2026-12-26 | §21.33 (new) **The agreed day is the only reference in a contract; the Admin takes one as a person** (owner: “Admin can take contract, but not as admin, but as the individual”; “the 3 days will start only on the agreed date between two parties, not from the mark of like I just completed it”). Work handed in early or late no longer moves the three days. Replaces the row on late work in 21.32. Private site only. |
| 2.242 | 2026-12-26 | §21.34 (new) **The work is handed in by the agreed day; more time only when the taker asks and the giver agrees** (owner: “taker needs to submit for review by the date specified by him. Or he can request more time from that giver to which giver may agree or not agree. 3 days is if giver is not responding even after work is submitted for review by or before that submit by date”). 50 rules in six parts. Replaces handing in up to three days late in 21.33. Private site only. |
| 2.243 | 2026-12-26 | §21.35 (new) **The average rate of a community stands beside its number of members** (owner: “number in the community can be fictitious, many dummy accounts can fill up the space… the community should show number of members as well as average”). Whoever leaves and comes back keeps the day they first joined. Private site only. |
| 2.244 | 2026-12-26 | §21.36 (new) **A member submits work for review, and the standard table fills itself** (owner: “Once a member has joined a community, he should be able to submit his work for review… that should start a flow of events like standard table and so on”). Any work, no fixed list; the Admin chooses the committee; the committee agrees on the time; the system gives the points, writes the ledger row and the line of the standard table. 52 rules on the page. Private site only. |
| 2.245 | 2026-12-26 | §21.37 (new) **A space where members submit their work, and VGC INR where one work has many lives** (owner: “we need to have a space where members can submit for review… member should be able to choose which community should review it… blogs can… be visible in library… a keychain that can become an item on marketplace… a recipe that can become taught in a session… These things can have a price for them”). A work belongs to its maker. One community at a time reviews it; it can move, be sent back, or be taken out by giving the points back. In VGC INR it can be read, sold, taught or anything else, each with a price in rupees. Settled: a work waits until the whole committee agrees; no time limit. 53 rules on the page. Private site only; nothing can be bought yet. |
| 2.246 | 2026-12-26 | §21.37 **Review is optional** (owner: “Keep it like that, review should be optional”). A work can be in VGC INR with a price without any community having reviewed it. Confirms the reading of 2.245; nothing changes on the site. |
| 2.247 | 2026-12-26 | §21.38 (new) **Work is made in VGC INR, in the form of its sector; another community’s form fills itself in** (owner: “the scope of work that can be reviewed is so vast, it has to sit in vgc inr layer only… specialized fields for each sector like blog, class and so on” and “it should fill itself in, member answers only what’s missing”). Decided, not built yet. |
| 2.248 | 2026-12-27 | §21.39 (new) **Every community has its own VGC INR; everyone can buy at the full price, only members use points** (owner: “I think even the bottom layer should be linked to that community as inr discount through points are to be paid by admin of the community” and “outsiders can also make a purchase at full price. It’s like shopping on a market place without a discount code”). The link is live on the private site. Buying and the discount itself are not built yet. |
| 2.249 | 2026-12-27 | §21.40 (new) **The ₹ discount pool is each Admin’s own responsibility; one item can be listed in several communities** (owner: “how much amount to be kept in… INR discount pool should be sole responsibility of the admin of that community based on his personal intention”, “admin can keep it like 60-40, maybe 90-10, whatever” and “a seller, can list his item in different communities”). Listing in several communities is live on the private site. The Admin’s split is decided, not built. |
| 2.250 | 2026-12-27 | §21.41 (new) **Who gives the money back, the seller’s share, each community’s own questions, and money is private** (owner: “he has to give a consent that if there is a defect… who is going to pay?”, “the seller will need to specify these things in order to get approval from the admin”, “any currency thing is supposed to be very private”). A community’s VGC INR opens only after its Admin has chosen who pays a refund, and everyone can read it. The seller proposes a share; the Admin agrees, asks for another or says no; only the two of them see it. The list of what went in and out of the ₹ pool is for its Admin alone. Live on the private site. Nothing can be bought yet. |
| 2.251 | 2026-12-27 | §21.42 (new) **The Admin never pays, the seller always answers, and a community starts with a marketplace or with points only** (owner: “Admin never pays. That's the first thing. It's a law. Whoever is seller, he needs to honor”; “do they want a marketplace in their community… if they say no… anything that deals with… any currency, they just don't exist”). Replaces the four refund choices, their promise texts and the 7 days of §21.41. The Admin's own questions stay and are asked when the community starts. No approval is needed. Delivery is the seller's job; how it is marked is decided for the buying block. Live on the private site. |
| 2.252 | 2026-12-27 | §21.43 (new) **The members decide about rupees, the seller gives back the whole price, and everything can be for nothing, points, rupees or both** (owner: “if 75% of members agree to it, then only the community can switch… Admin alone cannot decide”; “Buyer paid 500 to a seller… he has to pay 500… penalty”; “should always have a choice… is it points, is it rupee, or it is both”). Replaces the sentence of §21.42 that an Admin can open a marketplace in a points-only community by putting rupees in the pool. Live on the private site. Nothing can be bought yet. |
| 2.253 | 2026-12-27 | §21.44 (new) **Who can join a community** (owner: “he can choose whether his community is on that list… is it private community, or it's an open community… Is there any number in his mind… These options are like editable”). On the list or not, open or private, no limit or at most so many people; chosen at the start, changeable at any time. The Admin's own questions to sellers (§21.41) are now explained on the page with three examples. Live on the private site. |
| 2.254 | 2026-12-27 | §21.45 (new) **Where people talk: four tabs** (owner: “4 tabs are there in this new communication… message from admin… general chat… your groups… public groups… like the initially what we had”). Brings the groups of §7 back inside communities, with the Admin's messages and a general chat for each community. Live on the private site. |
| 2.255 | 2026-12-27 | §21.46 (new) **The vote opens the marketplace by itself, or the Admin closes it for good** (owner: “when 75% of total members in that community have agreed for the switch, then the switch automatically happens… it is not like time bounded. It just remains open… close that switch option for good”). Replaces, of §21.43: the Admin opens the marketplace after the vote; only those who were members when it was asked can vote; a vote ends when 75% can’t be reached; the Admin can ask again. Also confirmed: what is inside a private community is only for its members (§21.44). Live on the private site. |
| 2.256 | 2026-12-27 | §21.47 (new) **Every chat has all options of the original groups, and the groups of baroda.app are here** (owner: “In group chat, the features cannot be limited only to 2… use that thing as a datum”; “you can fill groups and private groups with that data”). Adds to §21.45: GIF, video, link, file, comments, tags and Co-Admins; 9 groups with all that was said in them were copied. Live on the private site. |
| 2.257 | 2026-12-27 | §21.48 (new) **5% of the members can hide a message** (owner: “when 5% of the population of that community reports a post, it goes hidden, which can be brought back only by admin”). One new fixed rule, so the rules page has 55. Live on the private site. |
| 2.258 | 2026-12-27 | §21.49 (new) **The writer is told when a message is hidden** (owner: “the writer should know that his post was flagged and is not visible to others. Otherwise, he will keep posting such things”). Adds to §21.48. Live on the private site. |
| 2.259 | 2026-12-27 | §21.50 (new) **When the Admin goes silent, the members choose an Admin** (owner: submitted work without an answer for 30 days opens a vote of 7 days; each member can “either nominate himself for the vote … or cast his vote to a member who is willing”; “anyone who is having the highest vote by default becomes the admin”; the last Admin “has to contest election to reinstate his power”; “these are the things that rules should tell a member when he is starting his community … Even members should be aware of this”). Adds to §21.22, §21.36 and §21.45. Three fixed rules more, 58 now. Live on the private site. |
| 2.260 | 2026-12-27 | §21.51 (new) **Log sheets come back, as the Admin’s own item in VGC INR, with free widgets** (owner: “Wigets are free for sure. But log sheet who actually feed the data in a widget is not free … logsheet is a sellable item that belongs to admin of the community as his personal item. It is a feature that is listed in third layer”; “there can be multiple log sheets that members will need to purchase”; the data “can be seen on widgets by the member who purchased it or by the members who are filling that data sheet”; “you can use that one [the original] and upgrade it as per what I just said”). Brings back 2.139 and 2.141 with all their options. Live on the private site. |
| 2.261 | 2026-12-27 | §21.52 (new) **The Library and the blogs of the original VGC come back** (owner: “bring them here, but don’t publish them. Let the owners eventually decide”; “the review committee will give points to the blog”; “he can specify both, how many points he wants or how many rupees”; “likes and dislikes both give 10 points … admin of the community can change it … put it as 0”). 186 blogs of baroda.app are copied, private to their owners. Library with shelves, volumes, comments, saving, reports, reading for points, selling a blog itself. Old prices in tokens are suggested in rupees. Also: the four readings of 21.51 are **confirmed by the owner** (“All four are fine”): only members can get a log sheet; after an election the new Admin sells them; a widget can be put on the Home of people one added; open sheets are closed before leaving. |
| 2.262 | 2026-12-27 | §21.52 **Five readings of the Library confirmed by the owner** (“All five are fine”): (1) the one who owns a blog gets 5 points for a like and 2 for a dislike, and all points for votes come out of the Admin’s pool; (2) when 5% of the members report a blog it is hidden, and the owner is told why, never who; (3) whoever buys a blog itself owns it, but can’t get review points for it; (4) once someone has paid to read a blog, its words can’t be changed; (5) points earned on baroda.app stay there, and so do the 48 blogs that their writers had given up. The other readings in 21.52 stay open. |
| 2.263 | 2026-12-27 | §21.53 (new) **The Academy: the education part of the original VGC comes back under a wider name** (owner: “name it something more appropriate. Classes sound like it is for kids only whereas in this framework even professional seminars can also be accommodated. So use wide range of vocabulary”). Whoever offers something says what it is, from seminar, workshop and masterclass to class, tuition and coaching, or uses their own word; the pages then speak of a speaker, a trainer, a teacher or a coach. A **programme** is a window without a price; its **sessions** have a day, seats and a price of nothing, points, rupees or both. Points for a seat are held and go to the host 2 days after the session; if it doesn’t take place, all of them go back by themselves. **Tests** have the nine kinds of questions of the original; the maker can put up points, and people win what they score. The Admin of a community only says whether a programme or test may stand there. The old courses and tests were copied privately to their makers; nothing was published. |
| 2.264 | 2026-12-28 | §21.54 (new) **The marketplace of the original VGC comes back, linked to communities** (owner: “bring it back. The entire framework, you can build it back. But only difference would be it will be linked to the community, and the seller needs to specify INR”). One thing or a whole shop; paid once, by subscription, by agreement or by use; things, digital and services, each with its examples. The price is nothing, points, rupees or both; points work as a discount on a price in rupees. A problem is settled by the seller from their own pocket. Neither VGC nor the Admin judges: fixed days, known in advance and the same for everyone, take the place of the decisions VGC Admin made in the original. The Admin of a community has a record of what each thing took from the discount pool. Rupees are practice until payments open; points are real. |
| 2.265 | 2026-12-28 | §21.55 (new) **Where the money goes when points are used** (owner’s example: a thing for ₹400, 2,000 points, ₹2 off). The buyer pays ₹398; the payment service splits it between the seller and the Admin. The 2,000 points and the ₹2 leave the wallet and the discount pool together and wait in escrow, so points for ₹1 stay the same. **The Admin releases the escrow**, depending on the kind of thing and as agreed with the seller: the points go to the common pool on behalf of the buyer, the ₹2 wholly to the seller. Changes 21.54 where it differs. |
| 2.266 | 2026-12-28 | §21.56 (new) **The Admin sends the discount, the seller confirms it** (owner: a release “can’t happen on its own as admin of the community actually need to sent money to the seller. If it is marked, that money never reaches the seller”). When an order is settled, so the buyer has what they paid for and has no problem with it, the Admin sends the rupees of the discount to the seller by UPI or in cash and says so. **Only when the seller says “I got it” is it released** and do the points go to the common pool. “It did not arrive” gives it back to the Admin. After 7 days the Admin is reminded and the seller sees that it is late; nothing is ever marked as paid by itself. Several discounts of one seller go in one payment. Replaces the Release button of 2.265. |
| 2.267 | 2026-12-28 | §21.57 (new) **When the Admin or the seller doesn’t answer about a discount** (owner). A discount that waits to be sent starts the same clock of 30 days as a work without an answer (21.50). After the Admin says “I have sent it”, the seller has 24 hours to say that it came; after that it counts as received. The seller can raise an issue with the Admin at any time, without a limit. Adds to 21.50 and replaces two points of 21.56. **Decided, not built yet:** the owner wants to talk about the look of the pages first. |
| 2.268 | 2026-12-28 | §21.57 (added to) **A new Admin takes over what the last one left open** (owner: “even you need to bear the liabilities of the community … it is now you who needs to address”). Whoever becomes the Admin of an established community has its privileges and also its liabilities: discounts that sellers are still owed, the discount pool, and everything unanswered. They have the full 30 days to sort it out. Closes the open point of 21.57 and adds to 21.50. Decided, not built yet. |
| 2.269 | 2026-12-28 | §21.58 (new) **One person can be the Admin of several communities** (owner: “A member can have multiple communities … Right now, a member is restricted only to start only one community. This should not be the case”). Someone who already runs a community can also stand when another one chooses its Admin. Changes one point of 21.50. Live on the private site. |
| 2.270 | 2026-12-28 | §21.59 (new) **How the site should feel** (owner’s philosophy): Home shows only what a member already takes part in; everything they could do is in Explore; Chat stands alone; whoever is in several communities can change between them in Explore and in Chat; a simple member is guided step by step, a maker sees the whole picture with examples. **In discussion, not built.** |
| 2.271 | 2026-12-28 | §21.60 (new) **The pages as the owner sees them** (he approved seven sketches: “it’s looks better let’s see it in use”). Four tabs in his order: Home, Chat, Explore, Profile. Home shows only what someone already does; Explore has the rest as a few big doors, one community at a time; Chat opens at once; an invitation asks one question; makers see the whole path with an example. Changes “In discussion, not built” in 2.270 and 21.59. **Live on the private site.** |
| 2.272 | 2026-12-28 | §21.61 (new) **The way in from a link or a QR code** (the owner: “the new visitor should go to the landing page that the owner of the community should have created”). The Admin makes a landing page with the rich editor. Anyone can open it. A new person makes an account there and joins with it; someone with an account signs in, comes back to the same page and is asked to join. QR code to save, and a preview in WhatsApp. New people wait for the owner’s word. Live on the private site. |
| 2.273 | 2026-12-28 | §21.62 (new) **Deleting a community, and deleting a group** (the owner: “if … the admin is alone in his community, he should be able to, just delete the community”; and: “For groups that you copied from Baroda.app, vishal is not able to delete his own group”). An Admin who is alone deletes the community at once, as in 7.5; not while something with another person is unfinished. The button to delete a group is easy to find now, says “Delete”, and a deleted group is really erased (7.5). Live on the private site. |
| 2.274 | 2026-12-28 | §21.63 (new) **The two rules of 21.57 are built** (the owner: “Yes, build these two rules now”). A discount that the Admin doesn’t send for 30 days counts as silence. After “I have sent it” the seller has 24 hours, then it counts as received. The seller can write to the Admin about it at any time. A new Admin takes over what is still open, has the full 30 days for it, and sees the sums before standing. Live on the private site. |
| 2.275 | 2026-12-28 | §21.64 (new) **What people come for: two kinds of community, and what Explore shows first** (the owner: “INR driven communities can also fit in”; and: “Yes, Admin chooses at the start and can change it later”). In discussion; the choice of the Admin is decided, nothing is built yet. |
| 2.276 | 2026-12-28 | §21.65 (new) **Explore with the real things, in the order of what people come for** (the owner: “Yes, build Explore this way on new.baroda.app”). One question for the Admin, two orders of Explore, the card of one’s points with its line, a review on the page of what was made, and no open form for “any work” any more. Live on the private site. |
| 2.277 | 2026-12-28 | §21.66 (new) **Log sheets: each one sees only their own line** (the owner: “Yes, build the third choice for log sheets”). A parent sees only their own child’s days, the one whose sheet it is sees everyone’s. Live on the private site. |
| 2.278 | 2026-12-28 | §21.67 (new) **Log sheets: mark who was there** (the owner, asked whether Vishal should be able to mark who was there: “Yes.”). The one whose log sheet it is taps the names, as in the class register of the original (2.110), and each parent sees it on their Home. Live on the private site. |
| 2.279 | 2026-12-28 | §21.68 (new) **The door is open: new members, one press to confirm, and a parent’s yes under 18** (the owner: “I think you can now let new members log in”). Everyone with a confirmed email address comes in. Someone under 18 comes in when a parent or guardian says yes, as in the original (2.1.2). The groups copied from baroda.app are only for their own people from now on. Live on the private site. |
| 2.280 | 2026-12-30 | §21.69 (new) **The original VGC, kept alive at old.baroda.app** (the owner: “Yes, build the original at old.baroda.app this way”). The VGC of 2026-12-20 with tokens and points, on the same server under its own names (`old_…`), with its own copy of all members, wallets and records as of 2026-12-30. Only VGC Admin and Vishal can sign in; nobody joins and no emails go to members. Nothing done there touches baroda.app or new.baroda.app. |
| 2.281 | 2026-12-30 | §21.70 (new) **Home is the community one is in; Explore is only for finding others; writing comes first** (the owner: “that link gives the person experience that what we have for old.baroda.app. Like, because he is a user, he is not an explorer at the moment”). Home shows the parts of the community as large tiles, as in the original. Explore shows only other communities. A blog goes straight to the Library; a review is optional. Every member of a listed community can share its link and QR code. Live on the private site. |
| 2.282 | 2026-12-30 | §21.71 (new) **The Admin designs the community: which parts it has, and who may do what** (the owner: “all this customizable… so that he can design his community appropriately for his intended members”). Library, Contracts, Marketplace, Academy and Log sheets can each be switched on or off; for each deed the Admin says everyone, only the Admin, or chosen people. Live on the private site. |
| 2.283 | 2026-12-30 | §21.72 (new) **Questions to sellers: not asked at the start, and each can be removed** (the owner: “I found a bit confusing about the 5 questions… there is no way for doing any changes or removing”). Live on the private site. |
| 2.284 | 2026-12-30 | §21.73 (new) **A percentage of what the Admin earns goes into the discount pool, if they want** (the owner: “from that net profit, how much he wants to, give it or contribute to the INR discount pool. So that is also customizable and optional”). Live on the private site; it moves something only once real payments run. |
| 2.285 | 2026-12-30 | §21.74 (new), a note in §21.73 **The Admin has an INR wallet** (the owner: “there should be an inr wallet that shows his earnings. You know share of revenue he is getting. It will be easy for him to compare and verify it with his bank statement”). Live on the private site; practice sales until real payments run. |
| 2.286 | 2026-12-30 | §21.75 (new), a note in §21.74 **Sellers have the INR wallet too, and the expense log of §10 is back** (the owner, asked whether sellers should get the wallet: “Yes that would be great. Also give expense log too”). All options of §10.2 to §10.5; the public ledger of outflows (§10.7) does not come back. New: whether an expense was for one’s work here, so that the wallet shows what is left. Live on the private site. |
| 2.287 | 2026-12-30 | §21.76 (new) **The expense log is only a record** (the owner: “the expense is more like a record… It just track expense. It doesn’t do any deduction or anything”; his mother could not write hers down in the original, because her INR wallet was empty). No balance is asked, nothing is refused for want of money. Date and time; category, subcategory, remark. Whoever has an INR wallet may choose, for each expense, to have it taken off there; at first it is just an entry. The overview shows the subcategories. Changes parts of §21.75. Live on the private site. |
| 2.288 | 2026-12-30 | §21.77 (new) **The VGC in communities stands at baroda.app** (the owner: “flip the addresses of Baroda.app and new.baroda.app so that people can now start using it officially. Then we will integrate cashfree too after this flip… nature of business is still a marketplace”). The rupee version made for Cashfree is at new.baroda.app. New: public pages for visitors with the open communities on the front page, own Terms, Privacy, Refunds and Prices, and a deletion of an account that covers the communities and the expense log. |
| 2.289 | 2026-12-30 | §21.78 (new) **The public pages after the owner’s look, and whose part the payment company’s fee comes from.** The front page is a letter (the owner: “it should be a letter that welcomes people to use this platform”). The communities have a page of their own. WhatsApp comes first on Contact. Prices: taxes, a clearer list, what points take off, who pays for what. The fee comes out of the Admin’s part, which closes the open point of §21.55 and §21.74 *(reading)*. |
| 2.290 | 2026-12-30 | §21.79 (new) **Three types of communities, and a clock for each community.** The owner: “there can be 3 types of communities”: points only, rupees only, or both. In a community with rupees only there are no points at all and no six-month clock, so a parent who only pays for a tuition stays for as long as they like. Where there are points, the clock counts for each community by itself, and whoever runs out of time loses only the place there, never the VGC account. What is missing can come later with 75% of the members. The type takes the place of the question “What do people come here for?” (§21.65). |
| 2.291 | 2026-12-30 | §21.80 (new) **The common pool, for use.** The owner: “it’s a modified PTS… only in points, which it shows depositor. How much points they deposited and how much they will get in hand, if they withdraw it right now.” Members store points under their own code, see each day what they would get, and take them out whenever they like. Or they use points up, with the Admin’s yes, and hours come back: 24 hours for 12,000 points. A graph shows what 100 stored points were worth. A fulfilled contract gives its giver hours back too. Whoever runs out of time but has points stored is asleep instead of out. |
| 2.292 | 2026-12-31 | §21.81 (new) **One flow after a blog, a place of one’s own, and the link of a thing.** The owner tried the site without any community: a blog leads nowhere, its four uses are separate paths, Profile has too many tiles. “These 4 things should be a single flow and not seperate paths.” Now one page asks where a blog may go, with four switches. Every member over 18 is “by default admin of his own unlisted community”, so nothing they make ends in nothing. What stands somewhere has a link that opens without an account. Profile shows four things with their numbers; Home without a community shows what one made. |
| 2.293 | 2026-12-31 | §21.82 (new) **Young members in your care.** The owner: “use a better vocabulary instead of your children where existing members act as parent or guardian for helping members below 18 to get registered.” The page and its row on Profile are now called “Young members in your care”; the adult is always “parent or guardian”. Only words changed, no rule. |
| 2.294 | 2026-12-31 | §21.83 (new) **The seller sets how long a delivery takes.** The owner: “There is a 30 days cap … every single time it is not possible to meet this strict 30 days thing”; the seller “should fill in … maximum number of days a product may take to be delivered once an order is placed … instead of the strict 30 days policy.” In the communities the number is now the seller’s own, 1 to 365, and the buyer sees the last day before ordering. Replaces the 30 days of 21.54. Open: how a thing that takes longer than 30 days is paid in real rupees, because the payment company holds a payment for 45 days at most (21.10). |
| 2.295 | 2026-12-31 | §21.84 (new) **Two prices: an advance with the order, the rest when it is ready.** The owner: “Meena needs to specify how much is the down payment she wants for the job to start, because without money, it is she who is vulnerable … we need to protect our creators … she should be able to put two prices. So buyer pays once when he is placing the order, and second when the product is ready.” The seller chooses it for each thing; in rupees it is always so when a delivery takes longer than 30 days. This answers the question left open in 21.83. |
| 2.296 | 2026-12-31 | §21.85 (new) **The buyer can pay everything with the order.** The owner: “Even buyer can have a choice to pay everything upfront itself.” For something in two parts the buyer chooses while ordering: in two parts, or everything now. They stay two payments, so paying early costs the buyer nothing: if they stop after the seller’s yes and before it is sent, only the advance stays, and the rest comes back. |
| 2.297 | 2026-12-31 | §21.86 (new) **The seller splits the price in percent.** The owner: “the seller can split part one and part two in percentage of the original payment rather than in the numbers. Like what percentage out of the 100% needs upfront, and the remaining part goes in the second thing.” One price and one slider take the place of the two price fields of 21.84. |
| 2.298 | 2026-12-31 | §21.87 (new) **Who opens the link of a thing signs in first.** The owner: “to view the content of the link, a member must log in his account … if you want to see something, you must log in. Then only you can see the content … However, if you are a community and the link is being shared as a community, at that time you can see, because the landing page should always be visible.” Before signing in: only what it is, its title and its maker’s name. This changes 21.81, points 19 and 23, and for a place of one’s own 21.61. |
| 2.299 | 2026-12-31 | §21.88 (new) **Three parts of a payment, by design.** The owner: “any payment that goes through cash free, that payment will be splitted in three parts … One goes to the VGC, that is the registered entity. The second goes to the admin of the community. And the third goes to the seller … at the moment, VGC is not charging anything.” Written down for the building of real payments; nothing changes for members now. |
| 2.300 | 2026-12-31 | §21.89 (new) **What stands in a community opens for everyone.** The owner: “If that thing belongs to a community, the page should be openable, like the content of the page can be viewed … But if that page belongs only to the individual and it is not linked to any community in VGC, then what you have said is fine.” This narrows 21.87, points 1 to 3 and 5, to things that stand only in a place of one’s own. |
| 2.301 | 2026-12-31 | §21.90 (new) **Sign out is on Profile again, and there is no Settings page.** The owner: “Sign out button should be on profile page as it was and not part of setting page. Also setting page is actually doing nothing other than change password as edit profile is already accessible from profile page itself.” This changes 21.81, point 27. |
| 2.302 | 2026-12-31 | §21.91 (new) **The page of a link draws a description as its maker designed it.** The owner opened the link of his bicycle: “it was very unpleasant as the page is full of some unrendered thing.” The full description was printed as code. |
| 2.303 | 2026-12-31 | §21.92 (new) **Buying straight from a link, without joining.** Signed in, the owner had to look at the thing, go to the seller’s place, join it, and only then found how to buy: “This is not a good experience.” Now the link opens the page of the thing with “How many?” and “Buy it”. Replaces the second half of point 22 of 21.81. |
| 2.304 | 2026-12-31 | §21.93 (new) **Unpublish, and send it back to your blogs.** A writer could not take a blog back: the way was called “Take it off” and stood under the comments, and a page in the Academy made from a blog could only be thrown away. Now “Unpublish” stands where the writer looks, and such a page goes back to Your blogs. |
| 2.305 | 2026-12-31 | §21.94 (new) **Home for a member without a community, and the same way in every feature.** Someone who had just signed up, with no community and no link to one, saw almost nothing on Home. Now everything they can do stands there on big coloured tiles: Blogs, Marketplace, Sessions, Test papers, Expense tracker. Inside each: make it, say what you want in return, choose where it goes (people with the link, a community of one’s own, or one that is there). |
| 2.306 | 2026-12-31 | §21.95 (new) **Articles, Live Sessions, Tests & Quizzes: three features, each complete in itself.** The Academy is no longer one page for sessions and tests together. Each has its own tile and its own page with four parts: find, one’s own, saved, and what one bought, booked or took. The Admin has one switch for sessions and one for tests. The Marketplace is not changed. |
| 2.307 | 2026-12-31 | §21.96 (new) **The Marketplace and Contracts, each in four parts.** Buyers and sellers no longer meet on the same page: Browse, Your items, Sales, Purchases. Contracts: Find work, You hire, Applied, Your work. The two people of a contract are now called the client (earlier: giver) and the contractor (earlier: taker). No rule changes. |
| 2.308 | 2026-12-31 | §21.97 (new) **A button for money: Wallet. And what someone alone has, and has not.** A fifth button on the bar at the bottom: points, INR wallet and expense log, each only for whoever has it. Points, discounts by points, contracts, the common chat, log sheets and widgets exist only in communities; someone alone has links that stand by themselves, private groups, and the expense log. Changes 21.81, point “own place”: it has no points any more. |
| 2.309 | 2027-01-01 | §21.98 (new) **Everyone can sell on their own, each thing with its own link.** Also a member or the Admin of a community, because a young community has few buyers. On one's own, a thing is found only with its link, and the link leads to nothing else of its seller. In a community it stands on the Marketplace for every member. One thing can do both. A shop is possible on one's own too. Answers the open question of 21.97. |
| 2.310 | 2027-01-01 | §21.99 (new) **Edit, draft and delete; an own place that can be deleted; fixed rules that fit the type.** What someone sells carries Edit, Unpublish and Delete on top of its page; what is off sale is a draft, kept with everything in it. An own place is deleted with two taps, without typing its name. The fixed rules shown are those of the type of community: points only 68, rupees only 19 (no word about points), both 70. |
| 2.311 | 2027-01-01 | §21.100 (new) **Colour tiles on the page of a community; questions to sellers only where there are sellers.** The Admin’s settings, until now plain rows between coloured cards, are tiles like those of Home; the first one shows which parts are on. While only the Admin can sell on the Marketplace, “Questions to sellers” is not shown and nobody is asked anything; questions that stand wait and come back. |
| 2.312 | 2027-01-01 | §21.101 (new) **Explore keeps what one can do on one’s own.** The tiles of Home (articles, Marketplace, live sessions, tests, expense log) give way to the community once someone joins one; from then on they stand in Explore, above the other communities. What is begun there starts with “On my own, with a link”, also where the community lets its member do nothing. |
| 2.313 | 2027-01-01 | §21.102 (new) **Subscriptions for a family, and the days to join.** What begins on one fixed day says on every page when one can join, and “Subscribe” appears only on those days. One member can take the same subscription again for someone else, with a name that only buyer and seller see. The link of a shop shows “₹250 every month”, and a service is headed “Service”. |
| 2.314 | 2027-01-01 | §21.103 (new) **Batches, signing up long before the start, and several ways to pay in one item.** A batch has its days, its hours and its places. People sign up and pay the first period at any time before the fixed start; the next payments fall in the 7 days before each new period. One item can be paid by the month or for 3 months, 6 months or a year, at once or in parts. Each payment says for whom and for which time it is, with a remark of the buyer. The seller has one list of everyone: who it is, what was answered, who has paid. Replaces the 7-day joining window of §21.102. |
| 2.315 | 2027-01-01 | §21.104 (new) **The page of a session, and what one gets after paying.** Sessions on named days are booked and paid one by one. The link to join opens only for who has paid. Every session keeps its notes, links, questions and answers on VGC. Who was there is marked once, by name, by the number on a pass or by a number shown in the session, and goes into a log sheet by itself. Articles and tests are shared with everyone who paid. |
| 2.316 | 2027-01-01 | §21.105 (new) **The page of a shop: what it is about stands above what it sells.** First the tile with the name, the short summary, the place and the hours, then “About this shop”, which opens and closes with a tap, then the things or services. |
| 2.317 | 2027-01-01 | §21.106 (new) **The link of a shop: “About” opens and closes there too.** On the page that opens with the link, the long description is closed until someone taps it, as inside the shop. This replaces point 4 of §21.105. |
| 2.318 | 2027-01-01 | §21.107 (new) **Pictures keep their shape.** On the page of a thing, on the page of its link and on the landing page of a community, a picture is shown whole, in the shape it was made in: 1:1, 16:9 or another. The banner of a shop is always 3:1, a logo always 1:1. Lists show squares. |
| 2.319 | 2027-01-01 | §21.108 (new) **The page of an item: first what it is, then the button to pay.** Picture, name, short summary, price, “Everything about it” (opens with a tap), the details, and only then “Subscribe”, “Buy it” or the choice of sessions. Replaces point 8 of §21.92 and point 3 of §21.106. |
| 2.320 | 2027-01-01 | §21.109 (new) **“Good to know” stands right under the button to pay**, above the tiles of the shop, the seller and the community. Replaces point 3 of §21.108. |
| 2.321 | 2027-01-01 | §21.110 (new) **The seller stands above “You get it from …”** on the page of an item. Replaces point 1 of §21.109. |
| 2.322 | 2027-01-01 | §21.111 (new) **What is good to know stands only on the page of the order, before one pays; “Who does what?” and “What if something is wrong?” are two buttons side by side and open over the page.** Replaces §21.109 and point 1 of §21.110. |
| 2.323 | 2027-01-01 | §21.112 (new) **What needs an answer on the page of the order has a bright frame until it is answered**, “Who is it for?” first; the button to pay goes back to what is missing. |
| 2.324 | 2027-01-01 | §21.113 (new) **Everything that opens and closes has the same round violet arrow**: it moves a few times when it comes into view, and turns when it is tapped. |
| 2.325 | 2027-01-01 | §21.114 (new) **The button that leads to an order or pays is bright green with a round arrow that moves**, one on each page; on the order page it moves only once everything is answered. |
| 2.326 | 2027-01-01 | §21.115 (new) **A log sheet can be bought in rupees**, as practice until real payments start; the way to it stands on Home and in the Marketplace, and the sale in the Admin’s INR wallet. |
| 2.327 | 2027-01-01 | §21.116 (new) **Articles, seats in live sessions and tests can be paid in rupees**, as practice until real payments start, by everyone who can see them; the sale stands in the INR wallet of the seller and of the Admin. |
| 2.328 | 2027-01-01 | §21.117 (new) **An article made only of HTML is an article**: a block of HTML, a picture, a video, a table or a button alone fills the field, on the page and on the server; typed code is kept without “Apply”; the words inside count for the first lines and the reading time; HTML without a background of its own is shown in light words |
| 2.329 | 2027-01-02 | §21.118 (new) **Marks or points, chosen for each question**: a right answer always counts as marks; where there are points, its maker chooses for each question whether it also gives as many points; in a rupees-only community, and on one’s own, only marks are spoken of; the review for points is not offered there any more; a paper written in the wrong account of the same person was handed over once |
| 2.330 | 2027-01-02 | §21.119 (new) **A log sheet can be deleted** by the one who got it, open or closed; only what others signed in it themselves keeps it; the form for a new sheet shows the table with a made-up row, and says what a sheet without columns can’t do and that study material belongs in an article |
| 2.331 | 2027-01-02 | §21.120 (new) **Columns are easy to add, and charts can be chosen**: ready columns to tap, the example “My work” for what one has prepared, up to 10 columns, how long in one tap, “Begin with my last row”; widgets as a pie, columns or bars |
| 2.332 | 2027-01-02 | §21.121 (new) **A log sheet can be changed after it was made, and a widget can be made one’s own**: Edit, Close it and Delete stand in the open sheet; name, about, columns and last day can be changed; a widget has its own name, colours, size and more kinds of charts. Changes points 4 of 21.120 and the days and columns of 21.51 |
| 2.333 | 2027-01-02 | §21.122 (new) **A column has a format: a unit, a total or a range, and a widget uses both**: time spent, stars, a time of day and columns that work themselves out; a total for each standard and board; the widget “How far” with a square for each chapter |
| 2.334 | 2027-01-02 | §21.123 (new) **One Save, at the very end, when a log sheet is edited**: it counts for the whole page, also for who writes in it, who is on it and who sees it, which used to be saved with every tap. |
| 2.335 | 2027-01-02 | §21.124 (new) **Who writes in a log sheet: the same four choices when it is made and when it is edited**, so that “Only me” for one’s own record can also be chosen later; a sheet that waits for people says so and has a button that leads to that choice. |
| 2.336 | 2027-01-02 | §21.125 (new) **A box that has to be ticked can’t be missed any more**: a yellow frame with the words “Tick this box”, a large empty box that glows, right above the button; whoever goes on without it is taken straight to it, and the sentence names the box. The same box everywhere something has to be confirmed. |
| 2.337 | 2027-01-02 | §21.126 (new) **A chart that says how many of all are done**: the form for a widget asks “How many are there in all?” itself; a pie shows what is done and what is still to do (1 of 13, 12 left); a yes counts chapters, never standards; a pie that only counts rows offers “Show how many are done”. |
| 2.131 | 2026-10-21 | §10 **Contracts: took vs agreed** (owner): the budget and proposal are what the work should take (hours, 2.129); at completion the Taker also says **how long it actually took** (hours and minutes, required). The Giver, the Taker's own record and VGC Admin's dispute view show "It actually took 3 h 30 min · agreed as 2 h of work (24,000 pts)". For the record only — the agreed points don't change. Stored on contract_completion_submissions.hours_spent. |
| 2.130 | 2026-10-21 | §8 **Hours a blog took, and should take** (owner): people differ in speed, so sending a blog for review asks two questions, each in hours and minutes: **1. How long did it take you?** and **2. What do you think it should take?** (the fair time for the work, whoever does it). VGC Admin's review shows both with their points (1 hour = 12,000) and a **Use** for each; the fair time is the one to judge by; the points awarded stay Admin's decision. Stored as blogs.hours_spent and blogs.hours_fair. |
| 2.129 | 2026-10-21 | §2/§10 **Contracts in hours** (owner): 12,000 points is one man-hour, but contracts ask simply for **hours of work** — no people or team breakdown (owner: too complicated before a contract starts). The Giver's budget and a Taker's proposal are set **By hours** (default; halves allowed) or **By points**, each showing the other; lists and the review show hours first. Escrow and payout stay in points (hours × 12,000). The effort label also shows on wallets, passbook credits, tests, the Exam Hall, events and points-priced listings; token prices are left alone. |
| 2.128 | 2026-10-21 | §2 **Points measure effort** (owner; a fixed rule of the platform, not a setting): **1 hour of work = 12,000 VGC Points** (200 a minute). Contract budgets, proposals and VGC Admin's blog awards can be set by time (hours and minutes); wherever an amount of points is entered it shows the effort first ("= 2 h 30 min of effort") and the token value at today's PTS rate second, which moves. Contract lists and pages show each amount with its effort. Phase 1; the "≈ time" label spreads to wallets, tests, events, courses and the marketplace next. |
| 2.127 | 2026-10-20 | §4.0 **The rate slides** (owner; supersedes the θ idle drift and 2.114's "higher of the two"): the pool ratio and VGC Admin's manual rate are **High** and **Low**. After any PTS conversion the rate is High; while nobody converts it slides in a straight line to Low over 30 days ((High − Low) ÷ 30 a day) and rests at Low after that; the next conversion puts it back at High. Both ends are live (the pool ratio moves with the pools). With no manual rate the rate is the pool ratio. Every use of the rate follows it (both directions, candidacy deposit). Admin › PTS shows High, Low, how far along and points per day; members see the one rate and its trend. |
| 2.126 | 2026-10-18 | §12 **Test drafts** (owner): a test is written first — title, instructions, questions with points, pictures and model answers — and saved as a draft at any step; a draft holds no points, is seen by its teacher alone (not in the Exam Hall, subject pages, profiles, search, sessions or start), shows on the Teaching Tests tab as Draft, and can be reopened or deleted. Publishing chooses where it sits, when it opens and its model answers come out, time, seats and price, and holds the escrow points then. No VGC Admin review of tests (owner). |
| 2.125 | 2026-10-18 | §12 **Blog drafts** (owner): Write/Edit is title and content only, saved as a draft; Publish or Send for review opens a step for the Library shelf, sector, tags and free or reader ticket with its price — required shelf, and a price for a ticket. Also from Add a session. |
| 2.124 | 2026-10-18 | §11 **Events Hall** (owner): events get their own space, as tests have the Exam Hall — a Discover tile; Discover lists Open now (closing soonest first), Upcoming, Being judged, Hall of champions (each finished event's top three by points won) and Finished; My events keeps every event the member entered (entries, points won or awaiting check, not accepted); search by event, game, season or pioneer. |
| 2.123 | 2026-10-18 | §11 **Live leaderboard** (owner: an event's result is a live scorecard the pioneer updates often): the scorecard moves from the Updates tab to the top of the event page — podium, the viewer's own standing, ties share a place, "updated N min ago", LIVE, refreshed every minute; the pioneer's **Update** is one list of each entrant's ranking number (Columns opens the full editor). Once results are out it becomes **Final standings** with each member's points paid, and the scorecard can no longer change. |
| 2.122 | 2026-10-18 | §11.15 **Confirmed payouts** (owner): every Pay and formula check first shows the exact payout the server computes (rule × ticket multiplier) — "Pay 560 pts to Sonal — by formula on …? This is final." — and pays only on Yes. |
| 2.121 | 2026-10-18 | §11.15 **Each event's own lifecycle** (owner): events have their own open/close dates inside the season (pioneer or VGC Admin sets them; the opening date only before it opens; existing events use the season's dates) and run Upcoming → Open → Judging → Results out. Results come out when the pioneer publishes them, when every entry is paid, checked or rejected, or when the season is settled; then payouts are final and each event records what it paid of its cap and the unspent rest released to the game wallet (each event's cap is its reserve). **Results deadline**: results_days (default 7, 1–30) after closing; past it the pioneer loses payout rights and VGC Admin is alerted and finishes the event. Entries per member stay unlimited. Notifications: event opens and closing within a day (season ticket holders and entrants), entry checked with 0 points, results out (entrants); new entry, time to judge, results due within a day, deadline missed (pioneer; the last also to VGC Admin). |
| 2.120 | 2026-10-18 | §11 **Events safety** : the legacy results, distribution-records, proof and proof-decide endpoints are switched off (payouts only through the declared rules); a formula entry is marked checked only after its payout succeeds; awards act on the season's current status; the entries list's admin check matches the rest. |
| 2.119 | 2026-10-18 | §12 **Search when attaching** (owner): Add a session's Tests and reading step has one search box over the teacher's tests and blogs (title, subject, tag or shelf); what is already attached is listed on top (tap to take it out). |
| 2.74 | 2026-10-04 | §12 Education phase 3 (owner): every session has a **Class** area for its teacher, VGC Admin and students with a seat (others are invited to get a seat): **Updates** — a **pinned note** the teacher keeps current (agenda, homework, what to bring) above the teacher's **posts** (homework, notes, recording links; students are notified of each); **Questions** — students ask, the teacher answers for the whole class (both sides notified; the tab shows the teacher how many are unanswered); **Materials** — up to 20 links (slides, readings, recordings). Also: 20 **starter topics** were added to the catalog (owner list: Spoken English, Hindi, Gujarati, Excel, Programming basics, Using VGC, Personal finance, Selling online, Tote bag sewing, Drawing, Guitar, Singing, World of Warcraft, Esports basics, School maths, Science, Yoga, Home workouts, Cooking, Public speaking). |
| 2.73 | 2026-10-04 | §12 Education phase 2 (owner): a **Topics catalog** — what members learn (Spoken English, Excel, Guitar…), each in a category (Languages, Technology, Business & Finance, Arts & Crafts, Music, Gaming, Academics, Health & Fitness, Life skills, Other) — under which **any number of teachers run courses at once**; no election or selection. The Education page searches, filters by category and sorts topics (popular · A–Z · newest), shows **Your topics** (followed, or ones you learn or teach) and your enrolments, with **Teach a course** and the teacher's dashboard on top. A **topic page** lists its courses — open ones first by next session, then finished — with teacher, rating, price, seats left, sessions and how they are held, plus Follow and "Teach <topic>". Stored topic figures (followers, open courses, teachers, learners, activity) refresh lazily. **Proposing a course is step by step:** Topic (pick, or suggest a new one with its category) → About (name, picture, rich description) → Sessions (when, online / in person / both with link or venue, optional single-session ticket) → Price & seats (shows each session's value and the teacher's 90%) → Review; kept on the device as it is typed. **VGC Admin still reviews every course**; when listing it Admin confirms or changes its topic, and a suggested topic is created then. Course pages link to their topic and show the description formatted. |
| 2.72 | 2026-10-04 | §12 Education phase 1 (owner). **Sessions** are held **online, in person or both**, each with its meeting link and/or venue (required to match); the meeting link is shown to a student only when they **Join** (which also marks them present). **Check-in** follows §12.6: in person the **teacher scans the student's QR** → Checked-in → verified; online the student joins → Verified; "both" allows both. **Session tickets:** besides the course pass, a teacher may price a **ticket for a single session**; it is listed with the course (same seats and split), admits to that session only, and comes off sale when the session starts. **One seat per member** per pass or ticket; no sales once nothing is left to attend. **Teacher payout is automatic, per session:** 2 days after a session ends, each course pass releases price ÷ sessions (counted when the course was listed) and each ticket for that session its whole price, split teacher / VGC Admin (90/10) — skipped while that student's order is disputed and paid once it is resolved; the course's manual payout request and Admin's course payout are retired. **Refunds on cancellation** are price ÷ sessions per pass (fixed, so they can never exceed the price) or the whole ticket, from the order's escrow. Courses come off sale and complete by themselves. **Ratings carry no points** any more (the 2,400 / 1,200 points for giving stars are removed) — rewards will come from performance (tests, phase 4). Fixed: in-person QR check-in never worked; refunds could exceed the price; the teacher's payout figure ignored refunds; finished courses stayed on sale; buying more than one seat was not handled. |
| 2.71 | 2026-10-04 | Contracts (owner): a member may **apply again** to a listed contract as a **fresh start** once their latest application on it is **settled** (work done and paid) or **withdrawn** — a new interest, proposal, chat, escrow and rating; the earlier one stays in their history. Not while one is still in progress, and **not after the Giver rejected them or they defaulted** on it. The one-application-per-member database rule became an ordinary index (no data changed). The Giver sees each applicant's **track record on that contract** — "Completed this contract N times before · ★ x.x from you". |
| 2.70 | 2026-10-04 | §11.6/§11.7 **elections run themselves** (owner rules). A game with **no season running** (and no next pioneer decided) is in **selection**: candidacies open any time, VGC Admin selects, no election, no deposit. With a season running (end **E**) it is in **election**: **candidacies until E − 15 days** (funding held at filing; election deposit 10 tokens) and edits close with them; a proposed season starts **on or after E** (the candidate still picks the dates, 2–4 months); **campaign E − 15 → E − 3 days** — candidates and their full proposals (season, dates, funding, budget, events and reward rules) are shown, before that only to themselves and VGC Admin; at **E − 3 days** proposals VGC Admin has not confirmed are dropped and refunded (funding and deposit), the confirmed ones go on the ballot and **voting opens for 24 hours**; at **E − 2 days** the votes are **counted automatically** — a single leader with votes wins, their season is created and funded, everyone else is refunded; **no candidates, no votes or a tie → VGC Admin decides** (chooses from the ballot, or selects once someone files after E); deposits back at 3+ votes. Vote counts stay hidden until the count; **who has / hasn't voted is visible only to the election's candidates and VGC Admin**; voting rights unchanged (past participants free, others the voting ticket). **Handover:** the outgoing pioneer settles until E; once the next pioneer is decided they can no longer withdraw leftovers, and once the next season exists no more awards come from the old one — **everything left in the game wallet passes to the new pioneer** (Treasurer top-ups still return to the Treasurer first; each Secure season now releases only its own escrow at settlement). The steps run whenever gaming screens are read (no scheduler on this plan). App: an **Election** section on each game page (phase, dates, timeline, Stand as pioneer, candidates with their proposals, voting, result, voters tab for candidates); the candidacy form shows the filing deadline and earliest start; VGC Admin's Elections tab lists elections with ticket price, count-now and decide; manual election creation is retired. Fixed: the election page never showed candidates or let anyone vote; the automatic close was dead code; the game banner showed "Election open" for any upcoming election. |
| 2.69 | 2026-10-04 | Pioneer candidacy form (owner): **step by step**, like proposing an item — Game (picked from tiles) → Name & dates → Story (picture and description) → Funding (Independent or Secure explained on two tiles) → Events (one fold per event, each showing what it still needs or its budget, plus add/remove) → Passes & your share (Independent only) → Committee (optional) → Review (summary, what filing holds, "Change" links to any step). Next names the first missing thing on that step; the review checks every step before filing. Saving a draft and the on-device backup work as before; editing an existing proposal skips the game step. Rules and validation are unchanged. |
| 2.68 | 2026-10-04 | Premium Home (owner): Home opens with a **member card** — the member's photo (to Profile), name and VGC ID on a deep violet card with a slow sheen, their interest as a pill (to change it), and live **Tokens / Points / INR** balances that count up and open the Wallet. The interest's places become **accent tiles** in the Wallet's style (the first full width), and the sections cascade in. Gaming keeps Live event updates below. |
| 2.67 | 2026-10-04 | Event page (owner): the pioneer's rich content — **About this event** and **Rules** — is folded by default to a short preview with "Read more", and each section opens and closes from its header, like the item page's Full details. How rewards are decided stays open. |
| 2.66 | 2026-10-04 | Home and Discover (owner): **Home, Gaming** shows **Live event updates** — a sideways row of tiles, one per open event of a live season (image, name, season · game, the latest post's first lines, when its Updates last changed — post, pinned note or scorecard — and whether a scorecard is kept), most recently updated first; a tile opens the event on its Updates tab. **Discover** puts **Search** on top, then Blogs, Groups, Contracts and Marketplace, followed by **Live gaming seasons** tiles (image, name, game, end date; soonest-ending first) with an "All" link. On a game page, each related group shows its **icon** like the Groups page (the group's logo, or the game's when it has none). |
| 2.65 | 2026-10-04 | §11 committee (owner): the **Treasurer can pay part of the season funding** as well as top up during the season. Once they have accepted, and while the proposal's funding is held (from filing until the pioneer is decided), the Treasurer pays any amount up to the pioneer's remaining part, in the funding's currency (Independent: points; Secure: tokens): it goes Treasurer → pioneer, so the held total does not change and the pioneer gets that much back. Amounts only add up; a Treasurer who has paid cannot decline, and the pioneer cannot remove or replace them. If the proposal's funding is returned (another pioneer chosen, withdrawn, declined, or re-priced by a budget/model edit) **each gets their own part back**. Once the season is funded the part is recorded on the season: a Secure Treasurer's stake tokens are returned to them at settlement; an Independent Treasurer's points come back first from what is left in the game wallet, together with their top-ups (the pioneer's leftover withdrawal stops short of it). |
| 2.64 | 2026-10-04 | §11 **season committee** (owner): the candidacy may name an optional **Manager** and **Treasurer** (other members, one role each, any number of seasons), each with a **share (%) of the pioneer's season earnings** — the Independent ticket-revenue share and the Secure 26% reward — set at proposal; the two shares may total at most 100%. Each invitee is notified and **accepts or declines** (Committee invitations on the Pioneer Candidacy page); VGC Admin can confirm only once everyone named has accepted, and the committee locks at confirmation. Roles: the **pioneer** writes the rules, pays and rejects entries and keeps the pinned note; the **Manager** answers members' questions in a new public **Questions** tab on every event (members ask; the Manager, pioneer or VGC Admin answer; both sides are notified), posts Updates and keeps the scorecard; the **Treasurer** can **top up** the game wallet from their own points whenever the season is funded and not settled — the confirmed budget and event caps do not change, top-ups are outside the 80% test and the opening pool, they show in the Ledger, and at settlement whatever is left goes **back to the Treasurer first** (up to what they added; an Independent pioneer's leftover withdrawal stops short of it); the rest follows the existing rules and the pioneer's earnings are split by the agreed shares. The season page lists the committee with names and photos. The old "Join Committee" button and the unused season_committee record are retired (the table and its endpoint stay in place, unused). |
| 2.63 | 2026-10-04 | §11.15 principle (owner): **the pioneer decides who is paid** — which entry gets a placement, prize, participation or formula payout, and which is rejected (with a reason the member sees); **the system decides how much**, from the rule the pioneer chose under the confirmed terms (fixed placement/prize/participation points, or the formula on the checked entry, × the ticket multiplier, within the cap). No typed amounts, and placements are not derived from the scorecard. Already how 2.42/2.61/2.62 work; recorded as the rule future changes must keep. |
| 2.62 | 2026-10-04 | §11.15 (owner): the season's pioneer or VGC Admin can **reject an entry** whose proof does not back its claim — for any way of paying, not only the formula — with a **reason the member sees** (and is notified of); only an entry not yet checked and with nothing paid on it, and a rejected entry can no longer be awarded. Members get **Your entries** on the event page: each entry's answers and screenshots with its state — Awaiting check, Paid N pts, Checked · 0 VGC points, or Not accepted with the reason. Running seasons keep their confirmed terms (Gold Rush and Richie Rich need no screenshots); the 2.61 rules apply from the next candidacy. |
| 2.61 | 2026-10-04 | §11.15 rewards (owner): **proof is a screenshot on the claim** — the candidacy chooses per event (on by default) whether entries need **1–4 proof screenshots**; the member attaches them with the entry form (the server refuses an entry without one when required) and the reviewer sees them beside the claimed values. **Proof-of-work tasks are retired** as a way of paying; the ways are placements, participation, prizes and the formula. The **formula becomes IF rules**, the pioneer's nested IF built from dropdowns: each rule has one or more conditions joined by AND (text/dropdown fields: is · is not, case-insensitive; number fields: = ≠ > ≥ < ≤), and pays fixed points + Σ points-per-unit × number field; rules are tried in order and the first match pays, else the **otherwise** result (all an older formula has); then the maximum per participant. The candidacy form has a **Try it** box that shows what sample values pay and which rule matched; VGC Admin's confirmation validates every rule; the formula is locked with the rest at confirmation. Reviewing: the pioneer or VGC Admin checks the entry against its screenshots, corrects any value the formula reads (numbers and texts), and the server computes the points (function formula_points) and applies the ticket multiplier. **0 points is a valid result** (e.g. a reward credited outside VGC, such as game time): the entry is recorded as checked and nothing is paid. |
| 2.60 | 2026-10-04 | Event **live scorecard** (owner): the top of every event's Updates tab is a scorecard the season's pioneer (or VGC Admin) keeps by hand — their own columns (up to 8, number or text, e.g. Gold deposited, Runs, Team), a "rank by" column with highest- or lowest-first, and rows (up to 500). **Everyone who entered the event is listed automatically** and shows "Awaiting score" until the pioneer fills in their row; the pioneer can also add rows for teams or anyone else. Ranked rows are numbered; the card shows when it was last updated. Below it come the pinned note and the posts feed. The scorecard is display only — it pays nothing; points still come only from the event's reward rules. |
| 2.59 | 2026-10-04 | Season and event pages (owner): the **season description stays locked** once funded (it states the terms members bought into; changing news goes in each event's pinned note). The **event description is rich content** — written with the rich editor in the candidacy form (required, like the rules) and shown formatted on the event page and in Admin's candidacy review; older plain-text descriptions still show as text. **After a season ends**, members see two tabs on each event — **Results** (the public Awarded list, read-only; no tickets, form or proofs) and Updates. The pioneer and VGC Admin keep Entries & rewards. |
| 2.58 | 2026-10-04 | Season and event pages (owner): the season Overview's ticket section shows **season passes only** ("Season passes") — event tickets appear on their own event pages. The event header shows **both statuses** ("Event open", "Season active") and links back to the season ("Part of <season> ›"). Without a ticket — or before the event opens — the **entry form is shown greyed and locked** under the reason, so members see what they will be asked; a closed event shows only its message. The Updates tab gains a **pinned note**: one rich-content block the season's pioneer or VGC Admin keeps current all season (edit any time, empty clears it), shown above the posts feed with its last-updated time; the feed of posts with likes, dislikes and comments stays. |
| 2.57 | 2026-10-04 | Seasons page (owner): **search** (season name, description, game, pioneer and event names), **sort** (Newest · Oldest · Biggest budget · Ending soonest) and a **filter sheet** — status (Live · Upcoming · Ended; VGC Admin also Waiting for funding), funding model (Independent · Secure) and year — all answered by the server, 20 seasons at a time, more loading on scroll. Each season stores its game name, pioneer name, start year and search text (refreshed lazily, at most 30 minutes old). Cards show the game (on the all-games list), pioneer, dates and points budget. A game page opens its seasons at `/gaming/seasons?game=<id>` (the link survives a reload) and the title becomes "<Game> Seasons"; Home's Active Seasons still opens it with Live preselected. |
| 2.56 | 2026-10-04 | Community Games phase 2 (owner): the server keeps each game's **stored catalogue figures** — followers, groups, seasons, season on, activity score, a search text (name, genre, platforms, aliases) and initial letter — refreshed when a game is followed or edited by Admin and otherwise at most every 30 minutes (25 games per page view). The games list is **searched, filtered (several genres/platforms at once — any match), sorted and paged on the server**, and returns which letters have games. The page loads up to **200 games at once** and works on the device as in 2.55; with **more than 200** it switches by itself to server mode — each search, filter, sort or A–Z letter asks the server, 40 games at a time, more loading as the member scrolls (plus a Load more button); the browse rows are three small server requests shown only while not searching. The A–Z strip in server mode filters to that letter (shown as a pill) instead of jumping. |
| 2.55 | 2026-10-04 | Community Games, built for a long catalogue (owner, phase 1): games carry a **genre**, **platforms** and hidden **search aliases** (the proposer may give genre/platforms when listing; Admin sets all three at review or later). Members can **follow** a game. The page has **search** (name, genre, platforms, aliases), a **Your games** row (followed, or in one of its groups, its pioneer, or an entrant in its seasons), browse rows once there are 6+ games (**Seasons on now**, **New on VGC**, **Most active** — followers + 3×groups + 5×seasons), and one compact **All games** list with sort (A–Z · Most active · Newest), a filter sheet (genre, platform, season on) and an **A–Z jump strip** from 30 games. Phase 2 (when there are hundreds of games): server-side search and paging. |
| 2.45 | 2026-09-28 | §4.0 added, §4.1–§4.5, §4.8, §4.9 superseded (owner design; **live 2026-09-29**): the PTS exchange rate becomes a **pool ratio** — 1 token = PTS Point Pool ÷ PTS Token Pool, with idle drift in favour of points. Two new Admin-held pools: the **PTS Token Pool** (counts its own tokens + INR PTS Pool ÷ 10 + all member tokens, escrow included) and the **PTS Point Pool** (counts its own points + all member points, escrow and game wallets included). A conversion trades at the pre-trade rate; 2.5% tax of the given currency goes to Admin's wallet of that currency on completion; the other 97.5% goes into that currency's PTS pool; the payout comes from the other PTS pool first — Tokens→Points shortfall is minted to the member plus 30% of the minted amount into the PTS Point Pool; Points→Tokens shortfall comes from Admin's token wallet, which may go negative (not counted in the rate). The new pools start empty at switch-over; earlier conversions and rate history are not recalculated. D, T_net, P_net and the per-source I_* figures leave the rate. See §4.0. |
| 2.44 | 2026-09-27 | §11.7 (owner): the candidacy form **autosaves** in the browser as the member types (restored on return, with a Discard option, only when newer and different — the rule that fixed blog drafts), and a proposal can be **saved as a draft** on the server before submitting: one private draft per member, anything may be blank, no money moves, invisible to VGC Admin and other members, continued or deleted at will. Submitting validates everything and holds the funding as usual, then removes the draft. |
| 2.43 | 2026-09-27 | §11.7 (owner): the candidacy's **season points budget is no longer typed** — it is the sum of the events' points budgets, computed by the form and shown after the events; VGC Admin's confirmation refuses a proposal whose stored budget differs from that sum. Community's main card is now **listing a new game**; standing as a pioneer starts from the game's page. |
| 2.42 | 2026-09-27 | §11.13/§11.15 (owner): **rewards are system-computed**, never typed. Two ways, both declared on the candidacy and locked at confirmation: a **rank/prize/participation table** (the reviewer assigns the position, the points come from the table) and a **formula** — points = Σ weight × a number field of the entry form, with an optional maximum per participant; the pioneer or VGC Admin verifies (or corrects) each number and the system computes and pays, once per entry; the verified numbers are recorded. **Season passes:** up to 4 per season (e.g. Platinum/Gold/Silver/Bronze), each admitting to the events the pioneer ticks; each event may add up to 4 tickets of its own. Entering an event needs a pass that covers it or one of its tickets. Every pass/ticket carries a **points multiplier** (1–5): every award its holder receives in a covered event — placement, participation, prize, proof of work or formula — is multiplied by the best multiplier they hold, within the event's budget; awards record base points and the multiplier. Independent: the pioneer prices passes and tickets; Secure: VGC Admin does. **Every candidacy field is required** (the pioneer is the season's acting admin): season description and image, each event's description, rules, image, entry form, points budget and at least one reward rule, and at least one fully described season pass. Supersedes the single season ticket of 2.29, which still works for seasons already set up. |
| 2.41 | 2026-09-27 | §11 (owner): **VGC Admin sees everything season-related.** The seasons list includes seasons waiting for funding for VGC Admin; the season page gives VGC Admin the same pending-funding card and fallback funding action as the pioneer; the event page keeps **Entries & rewards** (tickets and sales, every entry, pending and reviewed proofs, awards) for VGC Admin and that season's pioneer even after the season ends — members then see Updates only; VGC Admin and the pioneer are not offered the entry form. Pioneer controls now follow the season's own pioneer, not the global pioneer flag. Gaming Admin → Seasons links to each season. Withdrawing leftover points stays with the pioneer (it pays the caller's wallet). |
| 2.40 | 2026-09-27 | §11.5/§11.7 rewritten in phases (owner). **Phase 1, game listing:** any member pays **50 VGC Tokens, non-refundable**, straight to VGC Admin, to put a game forward; it waits for VGC Admin's review, which lists it as a community game with the official logo and description, or rejects it with a reason (fee kept). Candidacies no longer create games. **Phase 2, candidacy:** open to any member for a listed game. The season funding is **paid at filing** and held in escrow (Independent: the points budget; Secure: tokens worth 2× the budget at the live rate, 2.5% tax included); editing the budget or funding model re-prices the escrow. A game's **first season** is VGC Admin's selection (no deposit); **every later season** is an election, and its candidates pay the 10-token deposit (back at 3+ votes). A candidate may withdraw while the proposal is editable, and VGC Admin may decline it; either way all funding and any deposit come back (supersedes 2.39's fee rule; a legacy new-game fee stays with Admin). One live proposal per member per game. Admin's confirmation still locks the terms; reopening no longer refunds the funding. Elections cannot be opened for a game with no season. **Chat** between the candidate and VGC Admin never closes — it stays open with the pioneer for the whole season. |
| 2.39 | 2026-09-27 | §11.7.1 (owner): a candidate can **withdraw** their season idea any time it is still editable — before VGC Admin confirms it and before voting opens. The 10-token deposit is returned from the VGC Admin wallet; the 50-token new-game fee stays with VGC Admin, and the proposed (never listed) game is removed so its name frees up. A withdrawn idea leaves the candidates list and the member may file a new one. |
| 2.38 | 2026-09-27 | §11.14 (owner): **game page** — the game's groups are ordinary groups tagged with the game (public or private as created), listed on the game page and on the Groups page with the game's name; the separate game-group system is retired. The open-election banner now works (it read a field that was never returned). **Event page** has two tabs: *Participate* (tickets, the entry form built from the fields the pioneer defined — fillable only with a ticket for the event, required fields enforced — and the rewards/proof-of-work panel) and *Updates* (rich-content posts by the season's pioneer or VGC Admin with likes/dislikes and comments, no points); an ended season shows Updates only. **Pioneer candidates** has two tabs: candidates (member, season, funding model, budget, events, dates, votes, status) and voters (every eligible voter of the game's latest election and whether they have voted, never for whom). **Voting (§11.6.3 revised):** members who entered an event (entry or proof of work) of the game's previous or ongoing season vote free; anyone else needs the election's voting ticket, priced in VGC Tokens by VGC Admin — setting the price creates the ticket (one per member, 100% to VGC Admin, delisted at close). The old price action wrote to a non-existent field and never set a price. |
| 2.37 | 2026-09-27 | §11.7/§11.13 (owner): **candidates' funding is held in escrow from VGC Admin's confirmation** — Independent: the points budget; Secure: tokens worth 2× the budget at that moment's rate, tax included (confirmation is refused if the candidate cannot cover it). Held in the VGC Admin wallet, counted as the candidate's in the PTS formula. The moment a game's pioneer is decided (selection, election close or tie-break) the winner's escrow **funds the season at once** — it locks and lists with no further step — and **every other candidate's escrow is refunded**; decline and reopen refund too. This supersedes 'never at candidacy' (§11.13.1), the winner's 12-hour funding window and the runner-up cascade (§11.7.2), which no longer arise. Fixed at the same time: a tie-broken election never created its season; election close treated every tie as won by 'candidate 0' (an omitted number is 0, not null); deposit refunds on close and decline paid out fees that had never been paid. |
| 2.36 | 2026-09-27 | §11.13.1 (owner): Independent ticket revenue defaults to **90% pioneer / 10% VGC Admin** — the pioneer may still propose a different split, which VGC Admin confirms after the proposal chat. The leftover-points withdrawal is built: after the season ends and before it is settled, the pioneer may withdraw **any amount up to the game wallet's full balance**, including points inherited from earlier seasons (owner decision); after settlement whatever remains stays in the game's pool. |
| 2.35 | 2026-09-27 | §11.13.2/§11.15 built (owner decisions): every event on a candidacy states a **points budget (cap)** and at least one way to win points — placements, a flat participation reward, named prizes, and (alongside them) **proof-of-work tasks** paid a fixed amount per approved proof (description and/or up to 4 photos, reviewed by the pioneer or VGC Admin, like a marketplace listing but in points). The events' caps together may not exceed the season budget (checked at confirmation). Points leave the game wallet only through these rules, each award ledgered. The season snapshots the game wallet when it opens; the **80% test is against that opening balance** (inherited pool included); the Secure reward is **26% of the points actually distributed**, paid from the escrow, and the rest of the escrow — all of it when the test fails — goes to the game's pool. The candidacy form shows the real Secure deposit (2× budget at the live rate, tax included). The pioneer's free-typed distribution log and the retired deposit action are gone. |
| 2.34 | 2026-09-27 | §3.4.1 extended (owner): **tokens paid into escrow are counted as the paying member's** in the PTS formula until the transaction settles, so paying never moves the rate. Marketplace and course orders were the gap — their held tokens were counted as nobody's; they now count as the buyer's until the order is settled, cancelled or refunded (points-priced orders likewise on the points side). Once the time runs out the escrow must be credited per the split: period-pass expiry and post-delivery auto-settlement now run for **all** orders whenever the rate or an order list is read, not only when one order is opened — tuition passes #10–#12 (Usha → Vishal, expired 19 Sep, windows closed 22 Sep) had never settled for that reason and settled 27 Sep at 76 / 4 tokens each. Course session-cancellation refunds are recorded against the order, and a teacher payout pays only on tokens still held, then settles the orders. |
| 2.33 | 2026-09-26 | §3.4.1 added (owner): **tokens and points are never destroyed once minted** — every debit lands in some wallet. Token Surrender now moves the surrendered tokens to the VGC Admin token wallet (supersedes 2.32's "removed from circulation"; under the current §4.1 formula each surrendered token raises `D` by ₹10). Pioneer candidacy fees/deposits and the Secure funding stake are now **held in the VGC Admin token wallet** as escrow (counted as the member's in the PTS formula while undecided, including during an election) instead of being credited to nobody; a forfeited election deposit simply stays with Admin. The admin wallet-adjustment tool now ledgers every change, moves a negative token/points adjustment to VGC Admin, and refuses to reduce Admin's own tokens or points. |
| 2.32 | 2026-09-26 | §3.7.1 extended (owner): **token surrender margin**. A token is minted at the purchase rate (`inr_per_token`, ₹10) and bought back at the surrender rate (₹8.5). On surrender completion the PTS Pool is debited the **full purchase value**, tokens × purchase rate (₹10/token): the member's payout (₹8.5/token, PTS Pool first, Spendable on shortfall as before) plus the spread (₹1.5/token), which **moves to the Spendable Pool** so it can fund expenses. Surrendered tokens are removed from circulation, not credited to VGC Admin, so a surrender exactly reverses its token's purchase and leaves the rate's `D` unchanged; the pools stay equal to real cash. The spread follows the configured rates, and only what the PTS Pool still holds after the payout can move. |
| 2.31 | 2026-09-25 | §11.13.4 added (owner): **season participation tickets**. One mandatory season ticket admits to every event; each event may add up to 4 event-only tickets. Independent: the pioneer proposes them and their % share of ticket revenue on the candidacy; Secure: VGC Admin sets them and keeps 100%. New gate **Admin confirms** after the proposal chat — locks every candidacy field, tickets and share included; funding is refused until confirmed (visible → decided → confirmed → funded → listed). At funding the system creates the tickets as marketplace listings (RG-ticket pattern: 1 per member, settled at purchase, no cart, no member edits). Listings are on sale only from season start to season end, and seasons now start and end automatically (lazy). Event entry requires the season ticket or one of that event's tickets. Every sale credits the VGC Admin token wallet at once (Admin-side in PTS); Independent revenue is escrow until **Admin marks the season settled**, which pays the pioneer's share and returns the Secure stake. The 26% reward and game point pool at settlement remain to be built. Also fixed: the Secure stake was subtracted from the Admin side of the PTS formula although it was never credited there. |
| 2.30 | 2026-09-22 | Season economics rewritten from owner design. §11.7: **visible → decided → funded → listed** — the candidacy idea is public before money moves; selection path adds a `pending_funding` season state; election timeline fixed (candidacies ≥15 days before season end, election 3 days before, 24h voting, winner funds within 12h; new season lists only when funded AND the old season ended; winner-default handling left open). §11.13: both models fund a per-game **Game Points Wallet** (pioneer-operated while live, frozen otherwise, member-side in PTS). Independent: full budget pioneer→game wallet at settlement; pioneer proposes the participation ticket, revenue escrowed and split per settlement-phase terms; leftovers withdrawable after end. Secure: stake = 2×budget at the live PTS rate gross of 2.5% tax, fully escrowed and fully returned at settlement; 2×budget points credited to the game wallet with half sub-escrowed; 80%-of-budget datum; reward = **26% of actual distribution** from escrow; remainder + undistributed → the game's point pool for the next pioneer; Admin proposes the ticket, 100% Admin revenue. Old §11.7/§11.13 mechanism (invitation letters, deposit marketplace items, 50/50 points split, 26% committee split) retired. §11.15 added: **declared-rules/enforced-ledger** distribution framework (per-event caps + placement/participation/judged components locked at settlement; server-validated awards; deadline-enforced timeliness; self-computing 80% test). §11.7.3: season start/end carry date **and time**. §11.7.1: the 50-token fee credits Admin only at selection (escrowed until then; decline refunds). |
| 2.29 | 2026-09-21 | §8.7 extended (owner): the RG **purchaser guarantee is status-proof** — a ticket bought while the blog was live grants read access through every later state (abandonment, takedown, author archive). Implementation gap closed same day: the read endpoint had no `archived` handling despite the archive endpoint's comment promising it, so archiving an RG blog silently cut ticket-holders off. Also same day: seven latent `contains` operator sites (invalid at runtime, "Invalid op: contains") replaced with the proven `\|in:` filter across blog abandon, blog tag filter, search filters, and proposal-decision grandfathering — caught by the first-ever RG-blog abandonment with a sold ticket. |
| 2.28 | 2026-09-21 | §3.7 replaced with **§3.7.1 PTS Pool / Spendable Pool split rules** (owner design): the Admin INR Receipt Ledger is retired in favour of two segregated Admin wallets — **PTS Pool** (backs the exchange rate) and **Spendable Pool** (discretionary operating cash) — credited by a fixed split at verification: Donation 50/50, Grant 70/30, Investment 10/90, Token Purchase 100/0 to PTS Pool. Sponsorship is escrowed per-sponsorship (unchanged trigger, §13.4) and resolved at settlement: fulfilment expenses and any sponsor refund are deducted from that sponsorship's own escrow while active; a positive remainder goes 100% to the PTS Pool, a negative remainder is drawn from the Spendable Pool and auto-logged as a Platform Outflow. Ordinary Platform Outflow entries (personal, and every Admin category outside the three below) debit the Spendable Pool only and are refused outright if it can't cover them — **these can no longer move the exchange rate**. Three obligation categories keep a one-way, last-resort valve to the other pool, **final and unreconciled by design** (owner ruling, 2026-09-21 — a valve draw is paid and settled there and then, never repaid): Investment Payout installments debit the Spendable Pool first, PTS Pool on shortfall; Token Surrender payouts debit the PTS Pool first, Spendable Pool on shortfall. **Loan Disbursement gets no valve at all** (owner ruling, 2026-09-21): it is funded from the Spendable Pool only, and a request the Spendable Pool cannot cover is simply refused — the member is not granted the amount. This retires the 2025-09-18 PTS-floor/D-projection guard on loan approval (§9.4.1): a loan that never touches the PTS Pool cannot floor the rate, so the guard has nothing left to guard against. §4.1's `D` is no longer a five-table live aggregate; it is now `PTS_Pool_Balance − 10·T_net`, with `PTS_Pool_Balance` a transactionally-mutated wallet balance (new `wallets.type` values `inr_pts_pool` / `inr_spendable_pool`) whose integrity is checked by summing its own ledger rows rather than trusted blind — the same discipline that retired `reserve_inr` on 2026-08-12. Root incident: an admin expense typo (₹10,000 for an intended ₹1,000) floored the live rate same-day with no warning, exposing that ordinary discretionary spending had never been separated from exchange-rate backing. See §3.7.1, §4.1, §4.11, §10.7, §13.4. |
| 2.27 | 2026-09-19 | §9 loan request reworked (owner), retiring 2.9's 12-month minimum term: the member either picks a **calendar date within one year** (the interest-free window ends on that date) or selects **"more than a year"**, which requires ticking an explicit agreement that 10% p.a. accrues on anything outstanding after the interest-free year (`interest_agreed_at` recorded). Interest-free window unchanged: min(approval + 1 year, chosen date), frozen at approval. Also 2026-09-19: contract points fields show a live token-equivalent hint; My Blogs paginates past 20; passbook blog-title join gated to blog-typed entries. |
| 2.26 | 2026-09-18 | §8 review queue: the **Extra Review Ticket** is real — 1 VGC Token buys one extra in-review slot beyond the base limit (token credited to VGC Admin at purchase, passbook entries both sides); the ticket is **consumed the moment a submission uses the extra slot** (no refunds — withdrawing later frees the slot, not the ticket). The limit error offers one-tap buy-and-resubmit. **Withdraw Submission** corrected: it returned the blog to nothing less than abandonment; it now returns an in-review blog to **draft**, freeing the slot with nothing lost. |
| 2.25 | 2026-09-18 | §9.4.1 extended (owner): loan approval checks the **PTS rate**, not just the Admin INR balance — refused while the rate is floored, and refused when the disbursement (a full-weight Platform Outflow) would push D ≤ 0 and floor it. Enforced server-side; the approve button disables with the reason shown. The wallet can afford what the exchange rate cannot. |
| 2.24 | 2026-09-18 | §17 investment-payout weight corrected (owner): investment inflows count 0.1 into D (90% is a liability, not backing), but paybacks left through I_expense at full weight — subtracting ~90% that D never held, so a completed investment netted large phantom damage (a ₹10,900 investment: +1,090 in, −11,772 out). Investment-payout expenses (auto-written, `specific_category = "Investment Payout"`) are now excluded from I_expense and counted at **0.2 × payout**, which approximates the exact reversal (0.1·principal + interest) for both the 10% Growth and 8% Income products within ~2%. Lifetime effect of a completed investment on D is now ≈ −interest-paid, as it should be. Same day: token-surrender completion auto-writes its Platform Outflow (the last manual payout type), and at owner request the platform's financial state was reset to a true zero — all wallets, ledgers, declarations, orders and conversions cleared; content (blogs, listings, groups, accounts, contracts) retained. |
| 2.23 | 2026-09-12 | Close-out of the marketplace cycle, from live testing with the first real vendor. §6.3: proposal **decisions are surfaced** — accept/request-changes/reject each posts an admin message into the proposal chat and notifies the proposer (previously silent), and a sent-back proposal (changes requested **or rejected**) follows the blog-review pattern: editable, and saving **resubmits** it into the admin queue with an admin notification; the Marketplace gains a "My proposals" entry (the list was buried under the propose form). §6.8.1: a **period pass's validity window is stated by the seller at confirmation** (valid-from/valid-until, e.g. "1st to 30th September") — the earlier per-unit×quantity formula stamped a 4-subject September order "Active until 8 Jan"; the listing's pass-days field is advertisement only. Admin dispute handling: the disputed-order card is the full cockpit (buyer's reason, POD evidence, promise fields, both chats) and the **resolution form is inline on the card** — no order-ID entry. Fixes: item_type made optional (its required-check blocked every standard proposal after the dropdown's retirement); the own-item purchase guard resolves the real vendor. |
| 2.22 | 2026-09-11 | §6.8.1: the **delivery-medium axis** (Digital Good / Physical Good / In-Person / Online Live / Remote Deliverable / Platform-Hosted) joins the nature taxonomy — declared at proposal, copied to the listing, shown at checkout ("Reaches you as…") and steering order-screen wording ("Mark sent to buyer" for digital, meeting-link prompt for online live). The propose form's legacy free-text Item Type dropdown is retired; nature and medium are chosen from definition cards. |
| 2.21 | 2026-09-11 | §6.8.1 gains the **item-nature taxonomy**: Product, Service Job, Period Pass, Session Ticket, Use Pack, Lifetime Access, Rental — declared at proposal with per-nature config (pass validity days, uses per unit, rental days), shown at checkout. Period passes activate at confirmation and settle automatically after expiry + response window (lazy, on read); use packs are drawn down one vendor-recorded use at a time, the last use starting the response window through an automatic POD; ongoing natures are disputable at any time while active and lose free self-cancel at activation. Rentals stamp a return-due date at delivery. Courses and RG blog tickets are the pre-existing Session Ticket and Lifetime Access implementations, unchanged. |
| 2.20 | 2026-09-11 | §6.8.1 extended with the **delivery commitment**: the proposer states a binding delivery period (1–90 days) at proposal, admin-approved and changed only via an edit request; each order stamps its deadline (placed + period), the confirm-time promise may not exceed it, and the buyer sees it at checkout and on the order. **VGC Admin can be involved only at whichever comes first** — the commitment running out before delivery, or delivery being confirmed (then within the buyer-response window, now **3 days**, after which the order auto-settles; the buyer can expedite by marking settled). The declined-cancellation shortcut to Admin is removed. Admin resolutions gain **resume_order** (both parties agree to wait; the buyer may re-raise) and partial splits now charge the admin fee **only on delivered-order disputes** — a late-undelivered split carries no fee. The **vendor may cancel unilaterally any time before delivery is confirmed**: full escrow to the buyer, nothing to the vendor, open pre-delivery disputes auto-resolve in the buyer's favour. Escrow continues to release only at settlement. |
| 2.19 | 2026-09-11 | §6.8.1 rewritten around the **four vendor phases**: acknowledge (with a one-time dispatch promise — note + expected delivery date/time, frozen at confirmation), prepare, dispatch, deliver (proof of delivery now carries up to 4 photos, and the submitted proof is finally visible to buyer, vendor and Admin on the order). Cancellation is graduated: free buyer self-cancel until preparation starts (it previously closed at confirmation), a vendor-decided request **with a vendor-chosen refund amount** during preparation (the remainder settles through the revenue split), and no cancellation after dispatch. Also this cycle: buyer-info schema cap 8 → 16 with multi-checkbox and display-only section/image field types; the own-item purchase guard matches the real vendor (Admin could not buy member listings); investment payouts and sponsorship refunds auto-write their Platform Outflow expense (mirroring 2.9's loan rule; refunds became reporting-only in §17); PTS conversion refused for the Admin account; contract chat gained the in-thread negotiation timeline; settled work stays in As Taker; the Giver can delist a listed contract. |
| 2.18 | 2026-09-10 | §13.4 rewritten from the proportional-refund model to the implemented lifecycle: verifying a Sponsorship declaration auto-creates an **active** sponsorship whose INR is escrowed — credited to the Admin INR Wallet but excluded from the PTS formula until settlement (§17 I_net_sponsor already counted only `completed`). A private sponsor ↔ VGC Admin chat replaces the conditions-met percentage as the medium of the deal; the sponsor holds **no cancel, refund or dispute lever** (the 7-day dispute window is removed — VGC Admin is sole decision-maker). At settlement the Admin records any amount returned to the sponsor's UPI (sent from the Admin's own UPI outside the platform; the Admin INR Wallet is debited to keep mirroring real cash) and the remainder starts counting in the exchange rate. The chat then locks read-only, and each side may rate the other **once, finally** (1–5 stars + optional response), publicly on member profiles. |
| 2.17 | 2026-09-10 | 2.16's price-impact cap **removed** same day by owner decision — live use felt over-restricted (on a shallow D almost every conversion exceeded 2% impact). The round-trip exploit it addressed (spot execution harvesting self-created rate movement, net of the 4.94% round-trip tax) is therefore **open again and consciously accepted for now**; a different mitigation is to be designed. |
| 2.16 | 2026-09-10 | §4.3 gains the **2% price-impact cap**, closing the round-trip exploit the owner demonstrated by simulation: conversions executed at spot while moving the rate ±50%, so a tokens→points→tokens cycle could harvest far more than the 4.94% round-trip tax and compound member balances indefinitely. Capping each conversion's simulated rate impact at 2% guarantees every cycle nets a loss of at least ~1%, defeating individual and collusive round-tripping alike. |
| 2.15 | 2026-09-10 | §4.3–4.4.1 revised (owner rule): **PTS conversions are never suspended**. Points→Tokens debits the full payout from the Admin Token Wallet, which alone may go negative and only via conversions (the overdraft records Tokens issued beyond reserve; negative balances are clamped out of T_admin). When D ≤ 0 or P_net ≤ 0 the floor rate (§4.9) governs instead of a suspension — the drain direction self-throttles at the floor while Tokens→Points restores backing. The 2.14 backing-projection refusal is removed; a minimum-payout check (≥ 0.01) replaces mid-transaction failures for dust conversions. |
| 2.14 | 2026-09-09 | §4.3 gains the backing projection: a Points→Tokens conversion is refused (at quote and convert) when its simulated after-effect would push D ≤ 0, so a single conversion can no longer drive the platform's token backing negative and suspend conversions for everyone — which had just happened live with D at −0.42. |
| 2.13 | 2026-09-09 | §4.3–4.4.1 revised same day, superseding 2.12(a): after the first live conversion moved the Admin INR Wallet, the owner ruled that **conversions never touch INR**. Both directions now follow one symmetric rule — recirculate the Admin wallet of the destination currency first, **mint the shortfall** (Points mints carry the 30% constitutional Admin share and a minting-log entry; Token mints carry neither), and credit the member's **full gross to the Admin wallet of the source currency** (previously the 97.5% net of a Points→Tokens conversion was destroyed and only the tax credited). The ₹10-peg INR top-up from 2.12 is removed. |
| 2.12 | 2026-09-09 | §4.3–4.4 revised and §4.4.1 added, from live formula testing: (a) for Points→Tokens the Admin reserve is Tokens **plus INR at the ₹10 peg**, topped up inside the conversion transaction; (b) for Tokens→Points the Admin Points Wallet is **recirculated first and any shortfall is minted as a constitutional provision** with a 30% Admin share on the minted portion only — this direction never blocks on reserve; (c) the member's full token gross now lands in the Admin Token Wallet (the 97.5% net was previously destroyed); (d) conversion minimum 0.01. Implementation fixes recorded for history: quote/convert had used r_published (₹/Point) where Points-per-Token was required (~57,000× mispayment, caught before any conversion had ever run); the drift clock divided milliseconds by 60, reaching the 30-day cap in 43 minutes; the dashboard labelled the rate "tokens per point". |
| 2.11 | 2026-09-05 | §6.8 revised and §6.8.1–6.8.2 added: a placed order now waits for the Proposing Member's **confirmation** before fulfilment begins (course/blog tickets exempt — they grant access at purchase). The buyer's free self-cancel exists only before confirmation; after it, cancellation is a **request** the Proposing Member accepts (escrow refunded, passbook credited) or declines (buyer notified and may ask VGC Admin to intervene). A declined request opens the dispute path even before dispatch, and marketplace disputes now carry the same admin-mediated two-thread chat as contract disputes (§14.11 pattern). Every marketplace escrow movement (hold, refund, settle, admin share) now writes a passbook entry — cancel refunds previously moved tokens invisibly. VGC Admin's order view now shows the buyer-information fields the Proposing Member defined and the answers the buyer gave. |
| 2.10 | 2026-09-05 | §6.3.1 revised and §6.3.3 added: after listing, the proposing member edits stock, the photo and buyer-field *required* flags directly; title, description, details, price and buyer-field structure change only through an Edit Request that VGC Admin approves or rejects (one pending per listing). Listing deletion defined: seller or proposing member, only with no open orders, never for blog RG tickets; a listing with settled history is deactivated rather than erased so order records stay intact. §6.7/§6.8 made real in implementation: the fulfilling member is notified of each new order and receives the buyer's checkout details (previously both notification and details reached nobody, and sales appeared under VGC Admin). §8.7 amended: members who purchased a Revenue Generator ticket keep read-only access to the blog after abandonment and it stays in their favourites; the ticket-holder refund open item is closed accordingly. |
| 2.8 | 2026-08-23 | §6.3.1–6.3.2 added: the member proposal carries stock (stated by the proposer, who can keep updating it after listing while every other field is fixed), a rich-text Details field, and no sector; all fields are editable until Admin decides the proposal; each proposal has a private proposer ↔ VGC Admin chat thread (Contract Application Chat pattern) where the revenue share — standard 95/5 — is negotiated before listing. |

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) document describes the complete functional and non-functional requirements for the VGC Reinventing digital ecosystem. It serves as the primary reference for design, development, testing and deployment of the platform using XANO as the backend and WeWeb as the frontend.

### 1.2 Project Overview

VGC Reinventing is a comprehensive digital ecosystem that integrates gaming, education, financial services and other sectors under one unified platform. The ecosystem operates on a unique tri-currency economy comprising INR (Indian Rupees), VGC Tokens and VGC Points. Every registered member receives a unique ID and has access to all three wallets, a marketplace, sector-specific features and a community-driven governance model.

### 1.3 Scope

The platform covers the following major functional areas:

- Member registration, login and unique ID management (with guardian-approval flow for under-18 members)
- Three-wallet economy: INR Receipt Ledger, VGC Token Wallet, VGC Points Wallet
- VGC Marketplace with 8-level category hierarchy and same-vendor cart checkout
- Gaming Sector: Community Games, Pioneers, Seasons, Events, Elections (universal paid voting)
- Education Sector: Teachers, Students, QR check-in with Teacher manual verification, post-session ratings and testimonies
- Financial Sector: Donations, Grants, Sponsorships, Investments
- Point Token Scheme: Dynamic currency conversion
- VGC Points economy: Minting, transferring, activity rewards, monthly minting budget
- Admin panel for complete ecosystem governance
- Groups: Community spaces for members to create, join and interact
- Blog: Member content publishing with VGC Admin review, VGC Points rewards and optional Revenue Generator monetisation
- Loan to Members: INR loan facility repaid in VGC Tokens, interest-free for the first year
- Expense Tracker: Personal expense ledger for members; official INR outflow ledger for VGC Admin with public Platform Outflow visibility
- Contract: Member-to-member work agreements in VGC Points. A Giver advertises a Contract Opportunity, Candidates apply, and the Giver invites the ones they want to submit a Detailed Proposal. Every accepted proposal creates an independent escrowed contract between that Giver and that Taker.

### 1.4 Technology Stack

| Layer | Tool / Platform | Purpose |
| --- | --- | --- |
| Frontend | WeWeb | Visual page builder for all member-facing screens |
| Backend & Database | XANO | API, business logic, database and workflow automation. Computes the Point Token Scheme rate live from platform state (see §4). |
| File Storage | XANO File Storage / Cloudinary | Uploaded images, PDFs, videos, documents |
| Notifications | XANO Email | In-app and email notifications to members. Email is the sole OTP delivery channel at launch. |
| QR Code Generation | WeWeb (client-side JS library) | QR codes for session attendance are generated in the member's browser using a JavaScript QR library embedded in WeWeb. XANO stores the encrypted token data; WeWeb renders it as a QR image. No external API or paid service required. |

#### 1.4.1 Platform Design Philosophy — Free Plan First

The VGC ecosystem is designed to operate on free-tier plans of XANO and WeWeb wherever possible. The following design choices reflect this constraint:

| Function | Approach | Rationale |
| --- | --- | --- |
| Payment collection | Manual UPI payment → Declaration Form → VGC Admin manual verification | Eliminates need for a payment gateway |
| INR outflow recording | Admin Expense Tracker — manual Platform Outflow entries by VGC Admin | Replaces automated bank reconciliation |
| OTP delivery | Email OTP via XANO's built-in email function | XANO free plan includes email sending. SMS OTP is not implemented at launch. |
| Session attendance | QR check-in (client-side generation) + Teacher manual verification from dashboard | QR generation is free (client-side JS). Manual verification replaces timed OTP entirely. |
| Mobile verification | Mobile number collected as contact information only. Not OTP-verified at launch. | SMS gateway requires a paid plan. |
| Time-based processing (window expiry, auto-settlement, season archival, election close, liability accrual, audit sweeps) | **Lazy evaluation on read.** No XANO scheduled tasks (a paid feature). Each time-dependent state is computed on demand when the relevant endpoint is called — e.g. a points-transfer window is marked expired the moment `/pending` or `/accept` reads it past `window_ends_at`; an order auto-settles when read 7 days past proof of delivery; investment liability `L_invest` is computed as `min(1.1·X, (1.1·X / 365) · days_elapsed)` at request time rather than accrued nightly. Where a true wall-clock trigger is unavoidable (e.g. dispatching due-payout notifications when no member is online), a **free external cron** (e.g. cron-job.org or GitHub Actions) calls a protected admin endpoint on a schedule. | XANO free plan excludes scheduled/background tasks. Lazy evaluation makes the platform fully time-correct without them; external cron covers the few push-only cases. |
| In-app notifications | **Client polling** of the notifications endpoint on an interval. | XANO Realtime (WebSockets) is a paid feature. Polling delivers the same in-app alerts on the free plan. |
| Email volume (OTP + notifications) | XANO built-in email for low volume; **external provider (e.g. Resend/Brevo free tier) via External API Request** if XANO free email caps are reached. Emails are sent **inline at the triggering event** (no queue/dispatcher task). | XANO free email has volume caps; inline send avoids needing a scheduled dispatcher. |
| Media storage (images, video, large files) | **Cloudinary (free tier)** for video and large media; XANO file storage for small images and PDFs. | XANO free storage is limited; Cloudinary offloads heavy media. |

SMS-based OTP and payment gateway integration are future enhancements for when the platform moves to a paid plan.

**Architectural rule (Free-plan first):** No feature in this SRS depends on a XANO scheduled/background task. Every time-dependent behaviour is specified to be achievable by lazy evaluation on read, with an optional external cron acting only as a convenience trigger for push-only notifications. When the platform moves to a paid plan, the same logic can be promoted to native scheduled tasks with no change to the data model or API contracts.

---

## 2. Member Management

**Intent —** Every transaction, contribution and reward in the ecosystem is tied to a real, verifiable person. A clean registration and unique Member ID system is the foundation on which every other feature depends.

### 2.1 Registration

Any individual aged 18 or above can register directly. Members below 18 may register subject to the guardian-approval process in §2.1.2. Upon successful registration the system assigns a unique Member ID and automatically creates three wallets.

#### 2.1.1 Registration Fields

| Field | Type | Mandatory |
| --- | --- | --- |
| Full Name | Text | Yes |
| Email Address | Email | Yes |
| Mobile Number | Number | Recommended |
| Password | Password | Yes |
| Date of Birth | Date | Yes |
| City | Text | Yes |
| State | Text | Yes |
| Country | Text | Yes |

Note on Mobile Number: Providing a mobile number at registration is strongly recommended but not mandatory. Members who skip it may still register and browse, but wallet activity (token purchases, point transfers, marketplace purchases, contract escrow) requires a mobile number to be on file as a contact point. Members can add their mobile number from their profile settings at any time.

#### 2.1.2 Minor Registration (Under 18)

If the Date of Birth indicates the applicant is under 18, the following additional process applies:

| Step | Detail |
| --- | --- |
| 1. Registration paused | Form cannot be submitted until a Parent/Guardian Member ID is provided. |
| 2. Guardian Member ID | Applicant must enter the Member ID of a parent or guardian who is already a registered VGC member with a verified email address. Email verification is the only requirement; mobile number on file is not required for the guardian to be eligible. |
| 3. Approval notification | System sends a notification to the guardian's registered email requesting approval. The notification shows the minor's submitted Name, DOB and Email. |
| 4. Guardian reviews | Guardian logs in and views the pending approval request. |
| 5a. Approved | Guardian approves. Minor's registration completes. Member ID is assigned. Guardian's Member ID is permanently linked to the minor's account as Approving Guardian. |
| 5b. Rejected or no response in 7 days | Registration request expires and all entered data is discarded. Minor may re-apply with a different guardian's Member ID. |

Notes: A guardian may approve multiple minor registrations. The guardian assumes responsibility for the minor's platform activity by approving. VGC Admin may review and override any minor registration at sole discretion. When the member reaches the age of 18, the guardian link is not removed from the system — it remains as a permanent historical record of the original registration. From that point onwards the link has no operational effect; the member acts fully independently. No action is required from either party.

### 2.2 Unique Member ID

Every registered member receives a system-generated unique Member ID. This ID is permanent, non-transferable and used across all ecosystem activities including wallet identification, marketplace orders, election voting, season participation and transaction ledgers.

### 2.3 Member Roles

A single member can hold multiple roles simultaneously across different sectors, subject to the restrictions listed below.

| Role | Description | Restriction |
| --- | --- | --- |
| General Member | Default role upon registration | None |
| Pioneer | Leads a game season | Only one active pioneership at a time |
| Manager | Manages participant queries in a season | Can be same person as Pioneer |
| Treasurer | Manages VGC Points funding in a season | Can be same person as Pioneer |
| Teacher | Member who proposes and conducts courses on the marketplace | Can simultaneously be a Student |
| Student | Learner who purchases course tickets | Can simultaneously be a Teacher |
| VGC Admin | Ecosystem administrator | Single super-admin role |

Note: Marketplace item proposal is available to any member by default and is not a distinguishing role. See §6.3.

**Pioneer holding all three committee roles:** If a Pioneer simultaneously holds the Manager and Treasurer roles, VGC Admin assumes passive oversight for that season. Participant complaints addressed to the Manager are automatically CC'd to VGC Admin. VGC Admin may intervene if a pattern of unresolved complaints is detected.

### 2.4 Account Verification and Anti-Fraud Measures

| Mechanism | Detail |
| --- | --- |
| Email Verification | OTP sent to registered email at sign-up. Email must be verified before login is enabled. |
| Mobile Number | Collected as contact information. Not OTP-verified at launch (SMS gateway unavailable on free plan). VGC Admin may contact members via registered mobile for account matters. |
| Device Fingerprinting | Platform records device identifiers and IP addresses. Multiple accounts from the same device or IP are flagged for VGC Admin review. |
| Rate Limiting | Enforced on registration (max 3 per device per 24 hours), OTP requests (max 5 per email per hour), transfers, voting, contract applications and rating submissions. |
| Single Account Per Person | One account per individual. Members found operating multiple accounts may have all linked accounts suspended at VGC Admin's discretion. |

**Member capability by verification state:**

| Verification State | Can Login | Can Browse | Can Post / Blog / Group | Wallet Activity |
| --- | --- | --- | --- | --- |
| Email unverified | No | No | No | No |
| Email verified, mobile not yet provided | Yes | Yes | Yes | No |
| Email verified, mobile number on file | Yes | Yes | Yes | Yes |

Wallet activity (token purchases, point transfers, marketplace purchases, contract escrow) requires at minimum a mobile number to be on file as contact information.

### 2.5 Account Closure

A member may request to close their account at any time.

| Aspect | Detail |
| --- | --- |
| Request | Member submits an Account Closure Request from their profile page. Before confirming, the system shows a summary of outstanding items: active Taker contracts, active loans, group admin status, Revenue Generator blogs. |
| 30-day grace period | Account marked as Pending Closure for 30 days. Member may cancel and resume normal use. Wallet balances frozen; no new transactions, contracts or marketplace activity. |
| VGC Token Wallet | Remaining tokens are transferred directly to VGC Admin's VGC Token Wallet at end of grace period. Tokens are not surrendered for INR — they are an asset that becomes VGC Admin's property. |
| VGC Points Wallet | Remaining points transferred directly to VGC Admin's VGC Points Wallet. |
| INR Receipt Ledger | Preserved as settled historical record. |
| Active loans | Outstanding balance must be settled before closure finalises. If unresolved, referred to VGC Admin who may write off, restructure, or extend grace period. |
| Active contracts (as Giver) | Member must cancel all Giver contracts. VGC Administrated escrow returned per normal cancellation rules (5% listing fee non-refundable). |
| Active contracts (as Taker) | Member cannot unilaterally exit as Taker. VGC Admin force-closes the contract. Giver is notified. Escrowed budget returned per normal cancellation rules. Closing member bears no financial penalty for this admin-mediated exit, but closure is recorded in profile history. |
| Active marketplace orders | As buyer: existing orders in escrow continue normally through the grace period. If settled before closure finalises, escrowed tokens flow per the normal split rules. If the order results in an auto-refund (Proposing Member fails to submit proof within 30 days), the refunded tokens return to the closing member's frozen wallet and are subsequently transferred to VGC Admin on finalisation. As Proposing Member / Vendor: the closing member may still fulfil pending orders and submit proof of delivery during the 30-day grace period. On finalisation, any escrowed tokens for orders where the closing member is the Proposing Member and proof was not submitted are refunded to the respective buyers. Any remaining escrow balance attributable to the closing member's unfulfilled orders reverts to VGC Admin. |
| Group ownership | Admin status must be transferred to another member or group is deleted on finalisation. |
| Blog ownership | Published blogs marked Abandoned. Author identity anonymised; content remains under VGC Admin control. |
| Revenue Generator blogs | All associated marketplace tickets remain active. Revenue from ticket sales from this point onwards goes entirely to VGC Admin's VGC Token Wallet. |
| All other assets | All remaining assets (marketplace proposals, active listings, etc.) become VGC Admin's property. |
| Final state | After 30 days the account is permanently archived. Profile inaccessible. Anonymised transaction ledger entries retained for audit and regulatory compliance. |

### 2.6 Interest Sector and the Home Screen

**Intent —** The platform spans gaming, education, farming and a common core of
wallet, marketplace, contracts and social features. A member who joined to teach
a course should not have to navigate past game seasons and elections to reach
their classes. The Interest Sector is how the home screen knows which half of
the platform to put in front of them.

#### 2.6.1 Choosing a Sector

Every member holds exactly one Interest Sector, stored on their profile:

| Sector | Status |
| --- | --- |
| Gaming | Live |
| Education | Live |
| Farming | Selectable now; features in development (§2.6.4) |

The field is nullable and has **no default**. "Not yet chosen" is a real state,
and it is what triggers the interest picker on first sign-in. Defaulting the
field would answer the question on the member's behalf, and they would never be
asked.

The choice is changeable at any time from Profile → Your interest. It is not a
one-time onboarding decision and carries no cooling-off period, cost or approval.

#### 2.6.2 Home Screen Composition

The home screen is the landing surface for a signed-in member and is composed of
two tiers:

| Tier | Contents |
| --- | --- |
| Core — shown to every member | Wallet, Market, Contracts, Groups, Blog, Points Transfer, Loans, Expenses, Search, Profile |
| Sector — shown only for the member's chosen sector | **Gaming:** Community (games, pioneers, elections), Seasons and their Events, Pioneer Candidacy. **Education:** Courses, Learning and Sessions, Course Proposal, Teacher Dashboard. **Farming:** none yet — see §2.6.4. |

Events, Elections and Sessions have no index screen of their own: an Event is
reached through its Season, an Election through its Game, and a Session through
its Course. The home screen therefore surfaces the parent and names what it
contains, rather than linking to a screen that does not exist.

#### 2.6.3 Filter, Not Access Control

**The Interest Sector governs presentation only.** This is a functional
requirement, not an implementation note:

- No endpoint reads the field to decide whether a member may act.
- Every route outside the chosen sector resolves normally when reached by deep
  link, search, notification or a shared URL.
- A member whose sector is Gaming may enrol in a course, teach one, and be paid
  for it. A member whose sector is Education may stand as a Pioneer.
- Changing sector never revokes anything. Existing enrolments, candidacies,
  contracts and group memberships are untouched; only what the home screen lists
  changes.

Any future requirement to *restrict* a feature by sector must be specified
separately and enforced server-side. It cannot be inherited from this field,
which the frontend treats as advisory throughout.

#### 2.6.4 Farming

Farming is selectable before its features exist. A member who chooses it gets
the full core platform plus a card naming what is planned — crop and livestock
groups, produce listings on the marketplace, and seasonal contracts for labour
and equipment.

This is deliberate: the alternative is to hide the option until the features
ship, which leaves the platform unable to tell how many members are waiting for
them. The card states plainly that the section is not built yet, so the empty
sector reads as a roadmap rather than as a defect.

#### 2.6.5 Relationship to the Content Sector Tag

The Interest Sector describes a **person**. The `sector` tag on blog posts,
marketplace listings, contracts and sponsorships describes a **piece of
content**, and carries two additional values — Financial and General — that no
member can hold as an interest.

The two vocabularies overlap but are not interchangeable, and neither is derived
from the other: a blog post's sector is chosen by its author per post, and is
not defaulted from the author's interest.

---

## 3. Wallet System

**Intent —** The tri-currency model separates three distinct kinds of value: real-world money (INR), platform-earned reputation (VGC Points), and tradable utility (VGC Tokens). Each currency has its own rules for who can hold it, who can move it, and how it interacts with the others.

Every member has three wallets automatically created upon registration. All balances stored in XANO and updated in real time.

VGC Admin holds a parallel set of four wallets: **PTS Pool** and **Spendable Pool** (together replacing the single Admin INR Receipt Ledger, split per §3.7.1), Admin VGC Token Wallet, and Admin VGC Points Wallet. Admin wallets receive all platform-level inflows and are debited only via the rules defined in §3.7.1 and the Expense Tracker (§10).

> **Revised 2026-09-21.** Before this, VGC Admin held a single undifferentiated INR Receipt Ledger crediting 100% of every verified inflow, while the exchange-rate formula (§4.1) separately counted only a *weighted fraction* of the same inflow as backing — a mismatch invisible to the admin, who saw the full rupee amount sitting in one wallet with no indication how much of it was safe to spend. §3.7.1 makes the weight literal: money is split into the two wallets for real, at the moment it is verified, so the wallet balance an admin sees *is* what is safe to spend.

### 3.1 Wallet Overview

| Wallet | Currency | Transferable | Primary Use |
| --- | --- | --- | --- |
| INR Receipt Ledger | Indian Rupees (INR) | No (Admin managed) | **Member only.** Credits-only record of INR received from VGC Admin. The name "Receipt Ledger" reflects that this is a record of INR received, not a spendable balance. |
| PTS Pool (Admin only) | Indian Rupees (INR) | No | The INR half of the Point Token Scheme's backing (§4.1's `D`). Credited by the weighted share of every verified Donation, Grant, Investment and Token Purchase, and by the net of a settled Sponsorship (§3.7.1). Debited by Token Surrenders at the full purchase rate (₹10/token: the ₹8.5 payout plus the ₹1.5 spread moved to the Spendable Pool), and by Investment Payout shortfalls the Spendable Pool cannot cover. **Never touched by Loan Disbursement.** |
| Spendable Pool (Admin only) | Indian Rupees (INR) | No | VGC Admin's discretionary operating cash — the pool ordinary Platform Outflow entries, and Loan Disbursements, draw from. Credited by the complementary share of Donation/Grant/Investment, and by Sponsorship settlement shortfalls the escrow doesn't cover. Also credited, on each completed Token Surrender, with the buy/sell spread moved out of the PTS Pool: tokens × (purchase rate − surrender rate), ₹1.5/token at today's rates (owner rule 2026-09-26). Debited by ordinary expenses, Loan Disbursements, Investment Payout installments, and by Token Surrender shortfalls the PTS Pool cannot cover. |
| VGC Token Wallet | VGC Tokens | No (Non-transferable between members; flows to VGC Admin only via designated platform mechanisms) | VGC Marketplace purchases, loan repayments, Point Token Scheme conversions |
| VGC Points Wallet | VGC Points | Yes (Member to Member) | Rewards, payments, ecosystem activities |

### 3.2 Currency Exchange Rates

| Conversion | Direction | Rate | Notes |
| --- | --- | --- | --- |
| INR to VGC Token | Member buys tokens | ₹10 = 1 VGC Token | Configurable by VGC Admin with 30-day member notice |
| VGC Token to INR | Member surrenders tokens | 2 VGC Tokens = ₹17 | Configurable by VGC Admin with 30-day member notice |
| VGC Token to VGC Points | Point Token Scheme | Dynamic | Computed live by platform — see §4 |
| VGC Points to VGC Token | Point Token Scheme | Dynamic | Same live-computed rate applies |

**Rate update mechanism:** VGC Admin may revise the INR-to-Token buy rate and the Token-to-INR surrender rate from the Admin Panel. Any change takes effect 30 days after announcement. All members are notified via platform-wide notification on the day of announcement. Current rates and any announced future rates are displayed on the wallet page. Existing token balances are not retroactively revalued.

### 3.3 INR to VGC Token Purchase Flow

> **Amended by 2.211 (2026-12-19).** The member first agrees, once, to the terms for buying tokens. Once verified, the purchase has a bill from VGC. Bought tokens are for use on VGC and are not exchanged for INR.

Member makes INR payment via UPI to the single authorised VGC UPI ID or pays cash to VGC Admin. Member then fills the INR to VGC Declaration Form on the VGC website. VGC Admin verifies the declaration and upon verification the member's VGC Token Wallet is immediately credited with the equivalent tokens at the current buy rate.

### 3.4 VGC Token Surrender Flow

> **Amended by 2.209 and 2.210 (2026-12-19).** INR is paid only against the member's bills for sales made on the app, and only once they have agreed to the seller MOU. Tokens are held from the moment of the request (2.48), not debited on completion.

Member tags one or more completed sales that have not been paid out and gives their UPI ID. The app makes the invoice and holds the tokens. VGC Admin reviews the request with its invoice and sends the INR equivalent to the member's UPI ID at the current surrender rate. VGC Admin marks the request as Completed. Member's VGC Token Wallet is debited, the surrendered tokens are credited to the VGC Admin token wallet (§3.4.1), and Member's INR Receipt Ledger is credited. VGC Admin logs the outgoing INR payment as a Platform Outflow entry in the Expense Tracker.

#### 3.4.1 Conservation of Tokens and Points

> **Owner rule 2026-09-26 (SRS 2.33).** Once minted, a VGC Token or VGC Point is **never destroyed**. Every debit from a wallet is matched by a credit to another wallet, so the total supply only ever grows (by minting) and is never reduced.

| Flow | Where the tokens/points go |
| --- | --- |
| Token Surrender | Member → VGC Admin token wallet |
| PTS conversion (either direction) | Member's full gross → VGC Admin; payout from Admin's wallet (points minted only when Admin's points run short) |
| Pioneer candidacy fee / election deposit | Held in VGC Admin's token wallet as escrow; returned on decline or ≥3 votes, otherwise stays with Admin |
| Secure funding stake | Held in VGC Admin's token wallet as escrow; returned at season settlement |
| Marketplace / course order escrow | Held pending the order's outcome and **counted as the buyer's** in the PTS formula meanwhile (SRS 2.34); when the time runs out it is credited per the split to the seller and VGC Admin, or refunded to the buyer — never dropped |
| Admin wallet adjustment | A negative token/points adjustment moves to VGC Admin; Admin's own tokens/points cannot be reduced |

### 3.5 INR to VGC Declaration Form Fields

| Field | Type | Notes |
| --- | --- | --- |
| Full Name | Text | Payer's full name |
| Contact Number | Number | Phone number |
| Email Address | Email | For communication |
| Member ID | Text | If payer is a VGC member |
| Payment Type | Dropdown | Donation / Grant / Sponsorship / Investment / Token Purchase |
| Amount Paid (INR) | Number | Amount transferred |
| Payment Mode | Dropdown | UPI or Cash |
| UPI Transaction ID | Text | If paid via UPI |
| Date and Time of Payment | DateTime | When payment was made |
| Additional Details | Text | Reason / Conditions / Investment option |
| Supporting Document | File Upload | Screenshot of UPI payment or receipt |

### 3.6 VGC Token Surrender Request Form Fields

| Field | Type | Notes |
| --- | --- | --- |
| Member ID | Text | Unique VGC Member ID |
| Full Name | Text | Member's full name |
| Sales tagged | List | Completed sales not yet paid out; at least one (2.209). Rent on a shop or home counts as a sale (2.212) |
| VGC Tokens to Surrender | Number | Worked out from the sales tagged, up to the tokens still in the wallet |
| Equivalent INR | Number | Auto-calculated at current surrender rate |
| Member UPI ID | Text | Where INR will be sent |
| Remark | Text | Optional; printed on the invoice |
| Date of Request | Date | Auto-filled by system |
| Invoice | Document | Made by the app when the request is sent |

### 3.7 INR Receipt Ledger — Credit and Debit Rules

**The rules in this section govern the Member INR Receipt Ledger only.** The
equivalent Admin-side rules — now split between the PTS Pool and the
Spendable Pool — are in §3.7.1.

Member INR Receipt Ledger:

| Direction | Event | Detail |
| --- | --- | --- |
| Credit | Token Surrender settled | INR transferred to member's UPI ID. Member's ledger credited. |
| Credit | Investment payout | Admin makes investment return payment. Investor's ledger credited. |
| Credit | Sponsorship refund | Admin refunds sponsorship amount. Sponsor's ledger credited. |
| Credit | Loan disbursement | Admin approves loan and transfers INR. Member's ledger credited. |
| Debit | Not available | Member INR Receipt Ledger has no debit facility. |

**These four are the only ways a member's INR Receipt Ledger is ever credited.**
Money a member *sends* VGC — a donation, a grant, a sponsorship, an investment,
a token purchase — is VGC's, and is recorded on the Admin side (now split
across the PTS Pool and Spendable Pool, §3.7.1). Until 2026-08-12 the verify
endpoint credited the declaring member's own ledger for every type except
Token Purchase, so a member who donated ₹10,000 showed ₹10,000 received.

Correspondingly, the **Expense Tracker Platform Outflow entry remains the sole
debit mechanism on the Admin side** — the payout endpoints (surrender,
investment payout, sponsorship refund) credit the member and do *not* debit
Admin themselves, because `expenses_POST` already performs that debit and
doing both would take one payment off the books twice. Which pool a given
Platform Outflow entry debits is no longer a free choice — it is determined by
category, per §3.7.1.

### 3.7.1 PTS Pool and Spendable Pool — Split Rules

**Intent —** §4.1's exchange rate already treats a rupee differently depending
on where it came from (a haircut per income head). Before this section, that
haircut existed only inside the rate formula — the Admin's actual wallet still
received the full, undivided rupee, so nothing stopped that rupee being spent
whole even though only a fraction of it was ever meant to back the rate. This
section makes the haircut literal: the split happens once, for real, at the
moment the money is recognised, into two wallets (§3.1) that behave
differently from that point on.

**Inflow split — applied once, at verification (declarations) or at
settlement (sponsorship):**

| Income Head | → PTS Pool | → Spendable Pool | Trigger |
| --- | --- | --- | --- |
| Donation | 50% | 50% | Declaration verified |
| Grant | 70% | 30% | Declaration verified |
| Investment | 10% | 90% | Declaration verified |
| Token Purchase | 100% | 0% | Declaration verified |
| Sponsorship | Net remainder — see below | Only on a settlement shortfall | Sponsorship settled (§13.4), **not** at verification |

These percentages are the same weights §4.1 already uses for `I_donation`,
`I_grant`, `I_invest` and `I_token_purchase` — this section does not change
what counts as backing, only makes the split a real wallet movement instead of
a number recomputed inside the rate formula.

**Sponsorship — escrow, not a split.** Verifying a Sponsorship declaration
credits neither pool. The declared amount sits in a per-sponsorship escrow
figure (unchanged from §13.4's `active` status) until the sponsorship is
settled. While `active`, every fulfilment expense VGC Admin logs against the
sponsorship, and any amount refunded to the sponsor, is deducted from **that
sponsorship's own escrow figure** — not from either pool. At settlement:

> remainder = escrow − fulfilment expenses − refund

If `remainder ≥ 0`, the full remainder is credited **100% to the PTS Pool,
0% to the Spendable Pool** — matching Sponsorship's existing full weight in
§4.1. If `remainder < 0` (fulfilment plus refund exceeded what the sponsorship
brought in), the shortfall is debited from the **Spendable Pool** and the
system automatically writes the corresponding Platform Outflow expense entry
(no manual step, same pattern as §9.4.2's auto-written loan-disbursement
entry). Either way, nothing about this sponsorship touches the exchange rate
until settlement — closing the window the pre-2.28 model left open, where a
sponsorship counted at full value the moment it completed, before its
fulfilment cost was known.

**Outflow routing — which pool a Platform Outflow entry debits:**

| Category | Primary source | Fallback (last resort) |
| --- | --- | --- |
| Personal entries (all members) | N/A — never touches either Admin pool | — |
| Ordinary Admin Platform Outflow (every category not listed below) | Spendable Pool | **None.** Refused if the Spendable Pool balance is insufficient — see §10.7. This is the entire point: an ordinary expense can no longer move the exchange rate, because the money it would need to overdraw was never counted as backing in the first place. |
| Loan Disbursement (§9.4.2) | Spendable Pool | **None.** Refused if the Spendable Pool balance is insufficient — the member is not granted the amount (§9.4.1). Same posture as an ordinary expense: loans never touch the PTS Pool in either direction. |
| Token Surrender payout (§3.4) | PTS Pool | Spendable Pool |
| Investment Payout installment (§13.2.1) | Spendable Pool | PTS Pool |
| Sponsorship fulfilment expense / refund, while `active` | That sponsorship's own escrow (not a pool) | Not applicable — see settlement rule above |
| Sponsorship settlement shortfall | Spendable Pool (auto-written) | — |

**Every fallback listed above is final and unreconciled by design** (owner
ruling, 2026-09-21): a rupee that crosses from one pool to the other to cover
a shortfall is paid and settled at that moment. There is no IOU, no later
repayment, no reversing entry when the lending pool recovers. This keeps the
mechanism simple — every movement is an ordinary debit/credit pair, nothing
more — at the cost of a real, accepted risk: a pattern of Investment Payout
shortfalls draws down the PTS Pool over time, which is the same reserve that
backs the exchange rate. That risk is not a flaw in the mechanism; it is the
honest cost of guaranteeing an obligation is always payable, and it is a
reason to watch Spendable Pool discipline around investments actively rather
than something the ledger will catch on its own.

**Loan Disbursement is deliberately the one obligation category with no
valve at all** (owner ruling, 2026-09-21, resolving what was an open item
above). Every other obligation — Investment Payout, Token Surrender,
Sponsorship — traces back to a promise VGC already made to someone else, and
the valve exists so that promise is always kept. A loan is different: VGC
Admin is choosing, in the moment, to extend welfare assistance out of
discretionary funds. If the Spendable Pool can't cover it, the loan is not
made — it does not get a second, more privileged pool to draw from. This also
**retires the 2025-09-18 PTS-floor/D-projection guard** on loan approval: that
guard existed because disbursement used to be a full-weight draw on the PTS
Pool capable of flooring the rate; a loan that structurally cannot touch the
PTS Pool has nothing left for that guard to prevent.

### 3.8 Marketplace Escrow Wallet

To prevent marketplace token flows from distorting the Point Token Scheme rate, a dedicated Marketplace Escrow Wallet is maintained by the platform.

> **Amended by 2.208 (2026-12-19).** Buyers pay in VGC Points. Where the table below says tokens are debited from the buyer's VGC Token Wallet, the buyer's points go into the PTS Point Pool and the tokens held come from the PTS Token Pool, with VGC Admin's token wallet covering any shortfall. Refunds go back to the buyer as the points they paid. Settlement is unchanged.

| Rule | Detail |
| --- | --- |
| Applies to | All marketplace purchases of items proposed by a member (Proposing Member ≠ VGC Admin). |
| VGC Admin-owned items | Items listed directly by VGC Admin with no proposing member — tokens from purchases go directly to VGC Admin's VGC Token Wallet. |
| On purchase | When a buyer purchases a member-proposed item, the token amount is debited from the buyer's VGC Token Wallet and credited to the Marketplace Escrow Wallet — not to VGC Admin's wallet directly. |
| Escrow in PTS formula | Marketplace Escrow tokens are counted as part of T_admin in the Point Token Scheme formula. They represent tokens under Admin's control pending settlement. |
| On settlement | When VGC Admin manually marks an order as Settled, OR when the system auto-settles an order (7 days after proof of delivery with no dispute, per §6.8), the escrowed tokens for that order are automatically split per the agreed revenue sharing percentage. Proposing Member's share credited to their VGC Token Wallet. VGC Admin's share credited to VGC Admin's VGC Token Wallet. |
| On refund | Escrowed tokens are returned to the buyer's VGC Token Wallet in full. |

---

## 4. Point Token Scheme

**Intent —** Members need a controlled bridge between the soft economy (VGC Points, earned through participation) and the hard economy (VGC Tokens, used for purchases). The bridge is governed by a dynamic exchange rate computed from the platform's own real-time economic state. A flat 2.5% tax on every conversion sustains the platform.

### 4.0 PTS v2 — the Pool Ratio Rate (owner design, 2026-09-28; live 2026-09-29)

> Supersedes §4.1–§4.5, §4.8 and §4.9. Those sections are kept below as the record of the system in force until the switch-over on 2026-09-29.

**Pools.** VGC Admin holds four pools:

| Pool | Holds | Counted for the rate |
| --- | --- | --- |
| INR PTS Pool | INR | Backs tokens; contributes ÷ ₹10 to the PTS Token Pool |
| INR Spendable Pool | INR | Not part of the rate |
| **PTS Token Pool** | VGC Tokens | Its own tokens + (INR PTS Pool ÷ 10) + all tokens held by members |
| **PTS Point Pool** | VGC Points | Its own points + all points held by members |

"Held by members" includes everything that still counts as a member's (§2.34): tokens and points in unsettled marketplace orders, contract escrow and candidacy escrow. Game Points Wallets count as member wallets. VGC Admin's own token and points wallets are not part of either pool.

**Rate.**

  Points per token = (PTS Point Pool ÷ PTS Token Pool) ÷ (1 + θ · t_idle)

θ = 0.00005 per minute; t_idle is the minutes since the last conversion, capped at 43,200 (30 days), and resets on every conversion. Idle time therefore favours points: the longer nobody converts, the more each point is worth. Every conversion is priced at the rate **before** it.

**Tokens → Points** (member gives G tokens, rate R points per token):

| Leg | From | To |
| --- | --- | --- |
| Tax 2.5% · G | Member | VGC Admin token wallet (leaves the pool) |
| 97.5% · G | Member | PTS Token Pool |
| Payout 97.5% · G · R points | PTS Point Pool, as far as it holds | Member |
| Shortfall | Minted | Member |
| Pool share: 30% of the minted shortfall | Minted | PTS Point Pool |

**Points → Tokens** (member gives G points):

| Leg | From | To |
| --- | --- | --- |
| Tax 2.5% · G | Member | VGC Admin points wallet (leaves the pool) |
| 97.5% · G | Member | PTS Point Pool |
| Payout 97.5% · G ÷ R tokens | PTS Token Pool, as far as it holds | Member |
| Shortfall | VGC Admin token wallet — may go negative | Member |

A negative VGC Admin token balance is not counted in the rate. All legs of a conversion complete together or not at all; the tax moves only on completion. Minimums and idempotency are unchanged (§4.3).

**Switch-over.** The PTS Token Pool and PTS Point Pool start with nothing of their own; every other term is read live, so the rate is defined from the first moment (≈ 236 points per token on 2026-09-28, before drift). Conversions and rate-history rows made under the old formula are not recalculated.

**Floor.** Only if a pool counts nothing at all (a brand-new platform with no points anywhere) the rate is 1 point per token, so the first conversion can mint and refill the PTS Point Pool.

**Where the INR PTS Pool came from.** The rate screens show the INR PTS Pool with its movements summed by source from its own ledger (declarations, sponsorship remainders, payouts, surrender spread) instead of the retired per-source income terms. Members see only the rate itself (owner rule 2026-09-29): the pools, their parts, θ and each conversion's pool/mint split are shown to VGC Admin only, in the app and in what the server returns.

**New flows.** Any other flow that creates or spends points or tokens (awards, rewards, contracts, marketplace, seasons, loans, surrenders) takes its pool treatment from an explicit owner decision, recorded here as it is made. Until then, points and tokens in member wallets reach the pools through the member terms above.

### 4.1 The Dynamic Rate Formula

The rate is computed live by the platform from the following real-time inputs:

**Revised 2026-09-21.** Until this revision, the platform's INR position (`D`)
was recomputed on every call by re-summing five source tables
(`declarations`, `sponsorships`, `sponsorship_refunds`, `expenses`, `loans`)
and applying a haircut per income head. That live aggregation is retired.
`D` is now read directly off the **PTS Pool** balance (§3.7.1) — the haircuts
still exist, but they are applied once, as a real wallet split, at the moment
each rupee is recognised, rather than recomputed from scratch on every rate
request. See §4.11 for why this is safe against the drift risk a stored
balance normally carries.

> This retires the itemised-by-source model introduced 2026-08-12, which
> itself replaced an earlier `I + R + A − L_invest` formula where `I` was the
> raw Admin INR wallet balance and `R`/`A` were figures typed in by an admin
> with no link to a real transaction. §3.7.1 keeps that revision's core
> principle — every rupee's weight traces to a real, auditable event — while
> fixing what it left unsolved: the *wallet* the admin actually saw and spent
> from still held 100% of every inflow, undivided, so nothing stopped a
> spend from drawing on money the formula had only partially counted as
> backing. That gap is what let a single mistyped Expense Tracker entry
> (₹10,000 for an intended ₹1,000) floor the live rate same-day.

| Symbol | Meaning |
| --- | --- |
| PTS_Pool | Live balance of the Admin's PTS Pool wallet (§3.7.1) — the platform's net INR backing. Replaces the five-term itemised sum below. |
| *(reporting only, per income head — no longer live inputs to D, but still shown on the rate dashboard, §4.10, as the audit trail of how the PTS Pool reached its current balance)* | |
| I_net_sponsor | Sponsorships settled with a positive remainder (§3.7.1) — the amount credited to the PTS Pool at settlement. An `active` sponsorship contributes **zero** until then; the cash sits in that sponsorship's escrow, not in either pool. |
| I_token_purchase | Verified declarations of type Token Purchase — 100% credited to the PTS Pool at verification. |
| I_invest | Verified declarations of type Investment — 10% credited to the PTS Pool at verification; the remaining 90% goes to the Spendable Pool. |
| I_grant | Verified declarations of type Grant — 70% credited to the PTS Pool at verification; the remaining 30% goes to the Spendable Pool. |
| I_donation | Verified declarations of type Donation — 50% credited to the PTS Pool at verification; the remaining 50% goes to the Spendable Pool. |
| I_expense | Platform Outflow entries that debit the PTS Pool: Token Surrender payout (primary source), and any Investment Payout or Token Surrender amount that overflowed into the PTS Pool via its fallback valve (§3.7.1). Ordinary Platform Outflow entries and Loan Disbursements debit the Spendable Pool instead and are **not** part of this figure — they cannot be, since neither can reach the PTS Pool (§3.7.1). |
| I_loan | Every rupee ever disbursed on a loan. **Reported only — and, since 2.28, entirely outside the PTS Pool.** Loan Disbursement debits the Spendable Pool exclusively (§3.7.1); it does not appear inside I_expense and there is no double-count risk to guard against. Retained in the rate breakdown purely so lending exposure stays visible — it has no bearing on `D`. |
| T_member | Sum of all member VGC Token Wallet balances |
| T_admin | VGC Admin's VGC Token Wallet balance **plus** Marketplace Escrow Wallet balance (see §3.8) |
| P_member | Sum of all member VGC Points Wallet balances **plus** Contract escrow Points held by VGC Admin (belong to Giver until release) |
| P_admin | VGC Admin's VGC Points Wallet balance **minus** Contract escrow Points held by VGC Admin |
| t_idle | Minutes since the most recent Point Token Scheme conversion event. Capped at 43,200 minutes (30 days). |
| θ (theta) | Time-decay coefficient. Default 0.00005 per minute (0.005%/min). VGC Admin may adjust θ after any transaction; every change is logged (§4.10). θ is an internal governance parameter and is not displayed on the public rate dashboard. |

**Step 1 — Compute net obligations:**

> T_net = T_member − T_admin
>
> P_net = P_member − P_admin

**Step 2 — Guard checks:**

> If P_net ≤ 0 → Point Token Scheme is suspended. Rate dashboard displays: "Conversion temporarily unavailable — insufficient Points in circulation." Conversions re-enable automatically when P_net returns to > 0.
>
> Note on T_net: If T_admin > T_member, T_net will be negative. This is intentional — Admin holding more tokens than all members combined reverses the net obligation and increases the equilibrium rate. This behaviour is by design and is not capped or corrected.

**Step 3 — Compute the platform's net INR position and the equilibrium rate:**

> D = PTS_Pool + 10·T_admin − 10·T_member
>
> r_eq = D / P_net   (INR per VGC Point)

Note that `10·T_admin − 10·T_member` is exactly `−10·T_net`, so the token half of
the formula is unchanged, and reads directly off live wallet balances exactly as
before — only the INR half moved from a live aggregate to a pool balance.

**If D ≤ 0 or P_net ≤ 0, the floor rate governs (§4.9) rather than suspending
conversions** — see §4.3's Rate threshold row: conversions are never
suspended (owner rule, 2026-09-10), and the floor is what defends the system
in either case. (An earlier version of this section described a suspended
state here; that was superseded by 2.15 and is corrected in place.)

`PTS_Pool` is a real, transactionally-mutated wallet balance, not a live sum —
see §4.11 for how it stays trustworthy without the live-recomputation
guarantee the old formula relied on. `reserve_inr` and `hard_assets_inr` remain
on `pts_components`, now fully retired: they were already excluded from the
rate by the 2026-08-12 revision, and the PTS Pool supersedes the role they were
originally meant to play.

> Note: The coefficient 10 represents the INR value of one VGC Token at the platform's launch buy rate of ₹10 per token. It is not automatically updated if VGC Admin revises the INR-to-Token buy rate (§3.2). Any revision requires a formal SRS amendment.

**Step 4 — Apply the time drift:**

> r_published = r_eq × ( 1 + θ · t_idle )

When any Point Token Scheme conversion executes, t_idle resets to 0 and r_published snaps back to r_eq. Between conversions, r_published drifts gradually in favour of VGC Points.

**Step 5 — Apply floor and conversion threshold (see §4.9):**

> If r_published < 0.0001 → r_published = 0.0001 (floor)
>
> If r_published < 0.00011 → conversions are disabled (rate is display-only)

**Step 6 — Member-facing rate (VGC Points per VGC Token):**

> R_user = 10 / r_published

This is the figure shown to members on the Point Token Scheme page. Equivalently,
and as the rule is usually stated:

> R = 10 · ( P_member − P_admin ) / D

### 4.2 Tax

- Flat 2.5% tax on the currency being given by the member
- If member is giving VGC Points: 2.5% deducted from the gross VGC Points amount before conversion
- If member is giving VGC Tokens: 2.5% deducted from the gross VGC Tokens amount before conversion
- Conversion happens on the remaining 97.5% after tax deduction
- Tax is credited to VGC Admin's corresponding wallet
- The 2.5% tax applies to all Point Token Scheme conversions regardless of who initiates them. There are no tax-exempt conversions.

### 4.3 Pre-Conversion Checks

| Check | Rule | If Failed |
| --- | --- | --- |
| P_net guard | If P_net ≤ 0 the equilibrium rate cannot be computed | Floor rate applies (§4.9); conversions continue |
| Member wallet balance | Must be ≥ gross amount specified | Cannot proceed |
| Minimum payout | The converted (received) amount must be ≥ 0.01 | Message: amount too small to convert at the current rate |
| Admin reserve | None, in either direction — see §4.4.1: the Admin wallet of the destination currency is recirculated first and any shortfall is minted, so conversions never block on reserve. The Admin INR Wallet is never touched by a conversion. | — |
| Rate threshold | None — **conversions are never suspended** (owner rule, 2026-09-10). When D ≤ 0 or P_net ≤ 0 the floor rate governs: points become maximally cheap, so the drain direction self-throttles while Tokens→Points restores ₹20 of backing per token. A halted market damages trust more than a stretched one. | — |
| Minimum amount | Gross must be ≥ 0.01 | Cannot proceed (wallet mutations have a 0.01 minimum) |

### 4.4 Wallet Effects on Conversion

| Wallet | Points to Tokens | Tokens to Points |
| --- | --- | --- |
| Member VGC Points Wallet | Debited (gross amount specified) | Credited (97.5% of tokens given × R_user) |
| Member VGC Token Wallet | Credited (97.5% of points given ÷ R_user) | Debited (gross amount specified) |
| Admin VGC Points Wallet | Credited the FULL gross (tax and net alike — what the member gives up recirculates via Admin rather than being destroyed) | Debited by whatever it holds, up to the delivered amount (recirculation); credited 30% of any minted shortfall (§4.4.1) |
| Admin VGC Token Wallet | Debited the FULL delivered amount — this wallet alone **may go negative**, and only via PTS conversion: the overdraft is the visible record of Tokens issued beyond reserve (§4.4.1) | Credited the FULL gross (tax and net alike) |
| Admin INR Wallet | **Never touched by a conversion** | **Never touched by a conversion** |

#### 4.4.1 Reserve Rules — the Scheme Never Stops

**Tokens → Points:** whatever the Admin Points Wallet holds is provided
first (recirculation), and the remainder is **minted as a constitutional
provision** — with a 30% Admin share minted on the minted portion only, both
recorded in the points minting log.

**Points → Tokens:** the full payout is debited from the Admin Token
Wallet, which alone **may go negative** — an overdraft created only by PTS
conversions, serving as the visible record of Tokens issued beyond reserve
(comparable to a loan the Admin owes the system). A negative balance is
**excluded from T_admin** in the rate formula: issued supply is not a
negative asset, and counting it raw would cost D ₹20 per overdrafted token
instead of ₹10.

The Admin INR Wallet — which mirrors real rupees held — never moves in
either direction: no real money moves in a conversion, and the rate formula
absorbs both sides automatically (minted Points raise P_net; Tokens reaching
members reduce D through −10·T_net, and at D ≤ 0 the floor rate takes over
rather than suspending, §4.3).

What the member gives up — the full gross, tax included — is credited to the
Admin wallet of the source currency in both directions, becoming the
recirculation stock for future conversions the other way.

### 4.5 Example Calculations

Assume r_published = 0.00222 INR per Point, i.e. R_user = 4,500 Points per Token.

#### Points to Tokens Example

Member specifies 1,000 VGC Points. Wallet debited 1,000 (gross). Tax: 25 Points → Admin's Points Wallet. Remaining: 975 Points. Tokens received: 975 / 4,500 = 0.2167 VGC Tokens.

#### Tokens to Points Example

Member specifies 10 VGC Tokens. Wallet debited 10 (gross). Tax: 0.25 Tokens → Admin's Token Wallet. Remaining: 9.75 Tokens. Points received: 9.75 × 4,500 = 43,875 VGC Points.

### 4.6 Income Split Rules — Retired

**Retired 2026-09-21.** This section described an I (Operational) / R
(Reserve) split tied to the pre-2026-08-12 `I + R + A − L_invest` formula and
was never carried into the itemised-by-source formula that replaced it — `R`
and `A` had already become typed-in, unaudited figures by the time that
revision landed, and were excluded from the rate entirely rather than
computed from a split like this one. The functional need this section was
reaching for — routing a share of every inflow somewhere other than raw
backing — is now met by §3.7.1's PTS Pool / Spendable Pool split, with
different, currently-live percentages (Donation 50/50, Grant 70/30,
Investment 10/90, Sponsorship escrowed then 100/0 at settlement, Token
Purchase 100/0). Do not use the percentages that were in this table.

### 4.7 Investment Liability Mechanics

| Stage | Mechanics |
| --- | --- |
| Investment received | Investment of amount X split per §4.6. A pending liability tracker L_invest_i initialised at zero. |
| Daily accrual | Conceptually L_invest_i increases by (1.1 · X) / 365 each day. **Free-plan implementation:** rather than a nightly scheduled task, L_invest_i is computed on demand at rate-request time as `min(1.1·X, (1.1·X / 365) · days_since_start)`, which is mathematically identical to the daily accrual and requires no background job (see §1.4.1). |
| Cap | L_invest_i caps at 1.1·X on or after Day 365. |
| Mid-investment overstating | For Option B, L_invest_i does not reduce after each quarterly interest payment — it continues accruing until the final payment. This deliberately overstates the liability mid-investment, acting as a conservative rate stabiliser. The small upward tick at final settlement (~0.02X released) corrects for this over-reservation. |
| Settlement | When investment is fully paid out, L_invest_i resets to zero. |
| Aggregate | L_invest in the formula is the sum of all L_invest_i across currently-active investments. |

### 4.8 Time Decay

| Aspect | Rule |
| --- | --- |
| Trigger | Any Point Token Scheme conversion. |
| Reset | On conversion, t_idle resets to 0 and r_published snaps to r_eq. |
| Drift direction | r_published grows above r_eq between conversions — each VGC Point becomes slightly more valuable per minute of inactivity. |
| Default rate | θ = 0.00005 per minute (≈ 0.005%/min, ≈ 7.4%/day if completely idle). |
| Cap on t_idle | t_idle is capped at 43,200 minutes (30 days). Beyond 30 days the drift multiplier does not increase further. If t_idle exceeds 10,080 minutes (7 days), VGC Admin receives an alert to assess platform activity. |
| Admin adjustment | VGC Admin may revise θ after any transaction. Each change is logged with timestamp, old value, new value and reason (see §4.10). θ is an internal governance tool — adjustments are not notified to members. |

### 4.9 Bootstrap Rules and Floor

| Rule | Detail |
| --- | --- |
| Initial seed — INR | VGC Admin seeds ₹50,000 into the operational INR Receipt Ledger (I) before public sign-ups open. |
| Initial seed — VGC Points | Before the Point Token Scheme goes live, VGC Admin issues a Constitutional Provision award to Vishal Gorana (the member whose foundational efforts created this ecosystem) with an appropriate remark. This ensures P_net > 0 before the first conversion, preventing the division-by-zero condition. The points amount and remark are permanently recorded in the Constitutional Provision log. |
| Floor on r_published | If the formula computes r_published below 0.0001, r_published defaults to 0.0001. |
| Conversion threshold | If r_published is below 0.00011, conversions are disabled platform-wide. Rate still displayed. |
| Re-enablement | Conversions automatically re-enable when r_published rises back to ≥ 0.00011. |

### 4.10 Transparency and Audit

| Element | Rule |
| --- | --- |
| Rate snapshot in transaction record | Every Point Token Scheme conversion entry in the member's Passbook records the exact r_published and R_user values used at the moment of conversion. |
| Public rate dashboard | A page accessible to every logged-in member displays: current r_published and R_user, all input components (I, R, A, T_net, P_net, L_invest, t_idle), a 24-hour rate chart with major events marked, and the formula itself. |
| θ-adjustment audit log | Every change to θ by VGC Admin is logged with timestamp, old value, new value and reason. The log is accessible in the Admin Panel audit trail. θ values and adjustments are not displayed on the public rate dashboard. |
| Component drill-down | Members may click any component on the dashboard to see its sub-composition (e.g. A breaks down into listed inventory + sponsorship + cash equivalents; L_invest breaks down per active investment). |

### 4.11 PTS Pool / Spendable Pool — Implementation Notes

**Intent —** record exactly what changes, and where, so §3.7.1 and the
revised §4.1 formula are buildable without re-deriving the design from
first principles.

**Schema.**

| Change | Detail |
| --- | --- |
| `wallets.type` — new values | `inr_pts_pool`, `inr_spendable_pool`, both scoped to the Admin member row only. The existing undifferentiated Admin `inr` wallet type is retired; if `wallets.type` is a strict enum in Xano, the two new values must be added to it **before** any endpoint writes them (same trap as the `notifications.event_type` enum bite, §2 of the engineering practices doc). |
| `expenses` — new field | `pool_source` (enum: `spendable`, `pts`). Set automatically by `specific_category` at write time — never a free admin choice — per the routing table in §3.7.1. Drives which wallet `expenses_POST`/`{id}/settle` debits. |
| `sponsorships` — new field | An escrow running figure (e.g. `escrow_remaining_inr`), initialised to the declared amount at verification and decremented by each fulfilment expense and by any refund while `active`. This is the one place in the whole design where a stored, decrementing counter is correct rather than a live-recomputed aggregate — it is scoped to a single sponsorship's lifetime between verify and settle, not a lifetime platform aggregate, so the drift risk a running counter normally carries does not apply here. |
| `expenses` — sponsorship-shortfall entries | Auto-written at settlement when `remainder < 0` (§3.7.1), same pattern as the existing auto-written loan-disbursement entry (§9.4.2) and investment-payout/token-surrender entries (§17 history, 2.19/2.24). |

**Function changes.**

| Function / Endpoint | Change |
| --- | --- |
| `pts_compute_rate` | The five-table live-aggregation block (`declarations`, `sponsorships`, `sponsorship_refunds`, `expenses`, `loans` queries building `i_token_purchase`/`i_invest`/`i_grant`/`i_donation`/`i_net_sponsor`/`i_expense`/`i_invest_payout`) is replaced by a single read of the PTS Pool wallet balance. `T_net`/`T_admin`/`T_member` (token side), `P_net`/`P_member`/`P_admin` (points side, including contract escrow), θ, `t_idle`, the drift multiplier and the floor/threshold logic are all **unchanged** — this rewrite touches only the INR-position half of the function. The per-head reporting figures (`i_net_sponsor` etc., §4.1's reporting table) become a separate, cheaper query for dashboard display only — no longer load-bearing for `D` itself. |
| Declaration verify endpoint(s) | On verifying Donation/Grant/Investment/Token Purchase, split the credit across the PTS Pool and Spendable Pool per §3.7.1's percentages instead of crediting one undivided Admin INR wallet. |
| `admin/sponsorships/{id}/settle` | Add the escrow deduction (fulfilment expenses + refund) and the `remainder` computation; route a positive remainder to the PTS Pool, a negative remainder to an auto-written Spendable Pool expense. |
| `admin/investments/{id}/payouts/{payout_id}/mark-paid` | Fund the payout from the Spendable Pool first; on insufficient balance, draw the shortfall from the PTS Pool. Both legs are final (§3.7.1) — no reconciliation entry. |
| Token Surrender completion (`token-surrenders/{id}/complete`) | Fund the payout from the PTS Pool first; on insufficient balance, draw the shortfall from the Spendable Pool. Final, no reconciliation. Additionally move the buy/sell spread, tokens × (purchase rate − surrender rate), from the PTS Pool to the Spendable Pool — so the PTS Pool gives up the full purchase value (owner rule 2026-09-26). |
| `expenses_POST` / `expenses/{id}/settle` | Resolve `pool_source` from category, then balance-check and debit the resolved pool. An ordinary entry with an insufficient Spendable Pool balance is refused outright — no PTS Pool fallback exists for this class, by design. |
| `admin/loans/{id}/approve` | Funding check moves to the Spendable Pool balance (§9.4.1), refusing the request outright — no fallback — if it can't cover the disbursement. **The 2025-09-18 PTS-floor/D-projection precondition (`$rate_now.floor_active`, `$rate_now.d - amount > 0`) is removed entirely**: it existed to stop a loan flooring the PTS Pool, and a loan that no longer touches the PTS Pool cannot do that. Approval still auto-writes the Platform Outflow entry (§9.4.2), now routed to `pool_source = spendable`. |

**Auditability.** A stored, transactionally-mutated pool balance reintroduces
the class of risk that retired `reserve_inr` on 2026-08-12 — a number that
drifts from what its inputs actually sum to. The mitigation is that every
credit and debit to either pool is still a `ledger` row (as all wallet
mutations already are, via the existing `mutate_wallet`/`wallet_mutate`
functions), so the pool balance can always be independently reconstructed as
`SUM(ledger rows tagged to that wallet)` and compared against the stored
figure. A periodic reconciliation check doing exactly that — in the spirit of
`.local-archive/tools/xano_drift.py`'s classify-and-verify approach to the
Xano sync problem — is the recommended safety net before this is trusted the
way `pts_compute_rate`'s live aggregation was.

---

## 5. VGC Points Economy

**Intent —** VGC Points are the social and reputational currency of the ecosystem. They are minted when admin recognises member contributions, transferred peer-to-peer, and earned through everyday platform activity.

### 5.1 Nature of VGC Points

- VGC Points are a measure of effort and meaningful contribution
- General benchmark: 1 hour of effective effort = 12,000 VGC Points (not a fixed standard)
- VGC Points are transferable between members
- VGC Points are freshly minted by VGC Admin
- VGC Admin has their own VGC Points Wallet

### 5.2 Minting Provisions

| Provision | When Used | Effect on Member | Effect on Admin Wallet |
| --- | --- | --- | --- |
| Constitutional Provision | Activity reviewed by Admin / Admin motivational award | Receives VGC Points | Credited +30% of points given |
| Promotional Provision | Member joins Admin in reviewing / Admin motivational award | Receives VGC Points | Debited -25% of points given |

**Promotional Provision wallet check:** Before executing a Promotional Provision award, the system checks that VGC Admin's VGC Points Wallet holds at least 25% of the award amount. If the check fails, the Promotional Provision is blocked and Admin is prompted to use a Constitutional Provision instead or seed their own wallet first.

### 5.3 Monthly Minting Budget

To prevent unchecked VGC Points inflation (which would suppress the PTS exchange rate):

| Rule | Detail |
| --- | --- |
| Budget setting | VGC Admin sets a monthly VGC Points minting budget in the Admin Panel at the start of each month. |
| Budget tracking | System tracks total Points minted in the current month across both provision types. Admin Panel shows remaining monthly budget in real time. |
| Budget exceeded | Once the monthly budget is reached, only Constitutional Provision awards are permitted for the remainder of the month. Promotional Provisions are blocked. |
| Budget revision | Admin may revise the budget upward mid-month with a logged reason. Downward revision is not permitted mid-month. |
| No budget set | If Admin has not set a budget for the current month, all provisions proceed without restriction. A reminder notification is sent to Admin at the start of each month. |

### 5.4 Activity Rewards — Standard Table

VGC Admin maintains a Standard Activity Table (see Appendix A) defining VGC Points awarded for each activity. The table is version-controlled — any revision applies only to activities completed after the revision date. The current version is publicly visible to all logged-in members on the VGC Points Economy page. A change log of all revisions is maintained.

| Activity | Provision Type |
| --- | --- |
| Writing and publishing a blog | Constitutional Provision |
| Sharing own YouTube channel or video link | Constitutional Provision |
| Liking a blog or video | Promotional Provision |
| Blog or video reviewed by VGC Admin | Constitutional Provision |
| Joining VGC Admin in reviewing blog or video | Promotional Provision |
| Rating a session as a student (stars + testimony) | Constitutional Provision |
| Teacher rating a student after a session (per student rated) | Constitutional Provision |
| VGC Admin motivational award | Constitutional or Promotional |

Exact point values for each activity are defined in Appendix A.

### 5.5 VGC Points Transfer — Member to Member

Members can transfer VGC Points directly to other members. Transfers are instant and atomic. Every transfer is permanently recorded.

#### 5.5.1 Transfer Rules

| Aspect | Rule |
| --- | --- |
| Debit and credit timing | Instantaneous and atomic — sender debited and receiver credited in a single transaction |
| Balance check | Transfer amount must be ≤ sender's available balance. Insufficient balance blocks the transfer. |
| Reversibility | Transfers are final. The sender cannot reverse a transfer once submitted. |
| Dispute path | VGC Admin does not have the technical ability to reverse a completed VGC Points transfer. Mediation means Admin may facilitate a voluntary return transfer from the receiver to the sender if the receiver agrees. Admin cannot compel a reversal. |
| Notification | Both sender and receiver notified immediately. |
| Remark | Sender may optionally add a remark (visible to both parties in the ledger). |

### 5.6 Member Passbook — Transaction Entry Types

| Entry Type | Debit / Credit | Details Recorded |
| --- | --- | --- |
| Activity reward | Credit | Activity type, points, date |
| Admin award | Credit | Provision type, points, date, reason |
| Received transfer | Credit | Sender, amount, remark, date |
| Sent transfer | Debit | Receiver, amount, remark, date |
| Point Token Scheme (giving Points) | Debit | Points given (gross), tax, tokens received, rate, date |
| Point Token Scheme (giving Tokens) | Credit | Tokens given (gross), tax, points received, rate, date |
| Gaming season reward | Credit | Season, event, points, date |
| Education reward | Credit | Subject, chapter, points, date |

---

## 6. VGC Marketplace

**Intent —** A unified storefront for the entire ecosystem. Any member can propose items, VGC Admin curates and lists everything, and a same-vendor cart allows efficient checkout.

### 6.0 The Four Ways to Sell — Founding Rule (owner, 2026-12-18)

Every listing is sold in exactly one of four ways. This section is the rule every listing, screen and future change is checked against; where the app still differs, the gap is listed at the end and is to be closed.

**VGC buys from the seller and sells to the buyer** (2.210): the seller agrees to the seller MOU and bills VGC; VGC gives the buyer its invoice. Rent on a shop or home works the same way (2.212).

**Prices are set in tokens and paid in points** (2.208): amounts in this section are the seller's token prices; the buyer sees and pays their value in points at the day's PTS rate.

**One principle for all four: the money is secured before anything is handed over** — paid in full, or held as a deposit. The seller never chases a bill; the buyer never pays for what they did not get.

#### 6.0.1 Sorting a listing

1. **Does the buyer own it at the end?** Yes → **One-time**.
2. **Can either side walk away any day?**
   - Yes, and the **seller comes on a schedule** → **Subscription**.
   - Yes, and the **buyer comes when they want** → **Pay per use**.
   - No — **a signed paper binds both for a term** → **Agreement**. This covers holding something one does not own (a shop on an 11-month rent, a car, a game account — it goes back at the end) and contracted services (an annual maintenance contract, a coaching contract, a retainer — the seller can be held to perform).

| Way | In one line | Who starts each use | Deposit | Billing |
| --- | --- | --- | --- | --- |
| One-time | Give and take, once | — | — | Paid before; released to the seller on delivery |
| Pay per use | Secure the money, use, settle | The buyer | Optional | Per use, by what was measured |
| Subscription | The seller comes on schedule; every visit covered | The seller | Optional | By time or by session |
| Agreement | Bound for a fixed term; pay on the clock | — (the buyer holds it / the seller performs) | **Required** | By time only |

#### 6.0.2 One-time — give and take

The seller describes it; the buyer pays and gives delivery details; the seller delivers; the buyer marks it received (or it settles by itself after the dispute window). Payment sits in escrow until delivery. Communication is one-way (the seller's note, proof of delivery); chat opens only in a dispute. Physical, digital and service items differ only in how they are delivered.

#### 6.0.3 Pay per use — secure the money, use, settle

A standing account with one seller: the rate card and the buyer's details are settled once at sign-up, so each use is just *bill, pay, use* — no new order, no questions, no waiting for confirmation. The tab is never allowed to run into the red.

- **Amount known before the use** (two hours on PC #3, five litres of petrol, a haircut): the bill is made first, the buyer pays, then gets access (the supermarket counter).
- **Amount known only after the use** (a car by the kilometre, a meter, an open-ended sitting): the buyer first secures a **hold** large enough for a fair estimate; after the use the reading settles the bill from the hold and the rest returns to the buyer.
- An overrun is taken from the hold or paid before the next use — never left as a debt.
- The start code is the counter's exit gate: the buyer receives it only once the use is paid or held, and the seller gives access only against it.

#### 6.0.4 Subscription — the seller comes on schedule, every visit covered

Milk at 6 a.m., a tiffin, a daily car wash, a class, an online service, remote work — physical, in person, online and remote all follow the same rule. Either side may stop at any time; the deposit is all that is at stake. The buyer chooses at sign-up:

| | With a deposit | Without a deposit |
| --- | --- | --- |
| Before the first delivery | Deposit goes into escrow | Nothing |
| Each cycle | Delivered first, then billed; the buyer pays | The buyer pays first, then it is delivered |
| If the buyer does not pay | The seller is paid from the deposit | It simply does not come |
| At the end | The deposit returns, less anything unpaid | Nothing to return |

- Zero deposit is always allowed, so that a buyer without a lump sum is not shut out.
- A deposit must cover at least one cycle's bill; a smaller one counts as no deposit.
- Before each delivery the seller sees the buyer as **covered** (deposit intact, or the last bill paid) or **not covered**. When a bill is taken from the deposit the buyer becomes not covered and deliveries pause until the deposit is topped up.
- Cycles may be by time (day, week, month) or by sessions or units (a block of classes, bags of milk).

#### 6.0.5 Agreement — bound for a term, pay on the clock

- **A deposit is required**; zero is not allowed.
- **Billing is by time only** (daily, weekly, fortnightly, monthly …) — never by sessions or uses; the buyer pays at each agreed interval.
- **A missed payment ends it** once the grace period has passed: access closes and a held item goes back (a service simply stops). The seller takes from the deposit **only what is owed plus any damage**, and the rest returns to the buyer.
- The signed paper is what protects each side beyond the deposit — including the buyer's right to hold a service seller to perform.

Grace period, by payment cycle (never more than 7 days):

| Payment cycle | Grace |
| --- | --- |
| Daily (shorter than a week) | None |
| Weekly (up to 13 days) | 1 day |
| Fortnightly (14 days up to a month) | 2 days |
| Monthly or longer | 7 days |

A cycle in between takes the grace of the nearest shorter cycle (every 10 days → 1 day; every 3 weeks → 2 days).

#### 6.0.6 How the app follows it (built 2026-12-18, SRS 2.203)

The four gaps found when the rule was written are closed:

1. **Pay per use — money first.** The buyer adds money for their uses (quick amounts for 1, 2, 5 or 10 units); VGC holds it. A use is logged only while the money held, less unpaid bills, covers at least one unit; the buyer's code shows only then. A use that runs over becomes a bill paid before the next use, and the buyer can't close with such a bill unpaid. The old "pay as you go" mode is gone.
2. **Subscriptions with a deposit — billed after.** A deposit of at least one cycle's price makes a subscription *pay after*: signing up pays only the deposit; each period or block runs, is billed when delivered, and is taken from the deposit a day later if unpaid (then its usual 3-day window). A new period opens only while the deposit covers the unpaid bills plus that period; otherwise it pauses ("Not covered") and resumes, starting that day, once the buyer pays or tops up. Seller "End now" bills only what was delivered. Without a deposit, each period is paid ahead as before. Listings refuse a deposit between 0 and one cycle's price.
3. **Agreements — deposit, grace, settlement.** A deposit is required on every agreement and property lease (listing, draft, proposal and Admin approval all check). The tenant pays it once both sides accept; it must be held before the signed agreement can start it; calling off before the start returns it. Payments can be daily, weekly, fortnightly or monthly. A payment overdue inside its grace period (day none, week 1 day, fortnight 2 days, month 7 days) warns the tenant once; past it the agreement ends: payments owed up to today are taken from the deposit (paid to the owner as rent, VGC's share included), later ones are dropped, and what the deposit can't cover is recorded. At any end (term, notice or missed payment) the owner has 7 days to claim damage or release the deposit; the tenant accepts or disputes within 3 days (unanswered, the claim stands); a dispute goes to VGC Admin, who sets the owner's part; the rest returns to the tenant. With no claim in 7 days it all returns.
4. **Services as agreements need a signed paper.** A service agreement starts only on the uploaded agreement both signed — the shortcut "start with the seller's policy document" is removed. The Sell form points an agreement with no signed paper to Subscription.

Every running or paused subscription and pay-per-use plan, and every agreement, shows the same **Covered / Not covered** state to both sides before a delivery or use.

### 6.1 Overview

The VGC Marketplace is a unified platform where members can purchase items using VGC Tokens. It operates across all sectors.

### 6.2 Category Structure

| Level | Example |
| --- | --- |
| Level 1 | Education |
| Level 2 | Teachers |
| Level 3 | Online Sessions |
| Level 4 | Science |
| Level 5 | 9th Standard |
| Level 6 | Uzair's Sessions |
| Level 7 | English and Science Bundle |
| Level 8 | Final Item / Ticket |

### 6.3 Item Listing

- Only VGC Admin can list items on the marketplace
- Any member can propose marketplace items to VGC Admin
- VGC Admin discusses and agrees on all item details and revenue sharing before listing
- VGC Admin can also list items directly for VGC-owned items (no proposing member)
- Revenue sharing percentage is fixed at time of listing and cannot be changed

#### 6.3.1 Member Proposal

A proposal carries: item name, description, a rich-text Details field (same
editor as blogs, §8), an optional photo, category path, item type, **stock the
member has on hand**, suggested price, proposed revenue share, and buyer
information fields (§6.5). Sector is not asked for — the listing derives it
from nothing and never stored it.

- **Stock is stated by the proposing member**, not by VGC Admin. On acceptance
  it becomes the listing's Quantity Available; Admin may override it at the
  moment of acceptance.
- The **standard revenue split is 95% proposing member / 5% VGC Admin**. It is
  not rigid: it is open for discussion per proposal (§6.3.2), and the member
  updates the figure on the proposal after that discussion. Once the item is
  listed the agreed split is fixed (per §6.3 above).
- The proposer can **edit every field of the proposal until VGC Admin decides
  it** — through draft, submitted and changes-requested states — and can
  withdraw it in those same states.
- After listing, the proposing member can change some things **directly** and
  the rest **only with VGC Admin's approval** (§6.3.3):

  | Change | Approval needed? |
  | --- | --- |
  | Stock | No — the proposing member holds the physical stock |
  | Listing photo | No |
  | Making an existing buyer-information field required / optional | No |
  | Title, description, rich-text details | Yes |
  | Price | Yes |
  | Adding or removing a buyer-information field, or changing its label, type or options | Yes |
  | Revenue share | Never changes after listing (§6.3 above) |

#### 6.3.2 Proposal Chat

Each proposal has a private 1-to-1 chat thread between the proposing member
and VGC Admin, in the same pattern as the Contract Application Chat (§14.11).
This is where item details and the revenue share are discussed before
listing. The thread is open while the proposal is undecided and becomes
read-only once it is accepted, rejected or withdrawn. A new message notifies
the other party.

#### 6.3.3 Listing Edit Requests and Deletion

**Edit Requests.** Approval-gated changes (§6.3.1 table) are submitted as an
Edit Request carrying the complete proposed values. The listing keeps its
current details until VGC Admin approves; rejection leaves it untouched and
the requester is notified either way, with Admin's note. One Edit Request may
be pending per listing at a time.

**Deletion.** A listed item can be deleted by its proposing member (or VGC
Admin as seller), under these rules:

- **No open orders.** Deletion is refused while any order is pending
  fulfilment, awaiting its dispute window, or disputed — those buyers hold
  escrow against the listing.
- **Order history survives.** A listing that has ever been ordered is
  deactivated and hidden rather than erased, so past orders keep their item
  reference; a listing never ordered is removed outright.
- **Blog Revenue Generator tickets are excluded.** Their lifecycle follows
  the blog (§8.7, §8.9) — they cannot be edited or deleted through the
  marketplace.
- Deletion also removes the item from every member's cart and discards any
  pending Edit Request.

### 6.4 Standard Item Listing Table Fields

| Field | Description |
| --- | --- |
| Item ID | System-generated unique identifier |
| Item Name | Name of the item |
| Item Description | Detailed description |
| Sector | Gaming / Education / Financial / General |
| Category Path | Full folder path from Level 1 to final item |
| Item Type | Physical / Digital / License / Ticket / Session / Real World |
| Listed By | VGC Admin |
| Proposing Member | Member who proposed the item. Blank for VGC Admin-owned items. |
| Price | In VGC Tokens |
| Quantity Available | If applicable |
| Revenue Sharing % | Proposing Member % and VGC Admin % clearly stated. 100% VGC Admin for Admin-owned items. |
| Delivery Type | Digital / Physical / Real World payment |
| Buyer Information Fields | Up to 8 custom fields defined by proposing member |
| Date of Listing | When item was listed |
| Status | Active / Inactive / Closed |

### 6.5 Buyer Information Fields

| Input Type | Example Use |
| --- | --- |
| Text | Name, address, free-form answer |
| Number | Quantity, mobile number, PIN code |
| Dropdown | Operator selection, state, plan |
| File Upload | Document submission, photo proof |
| Date Picker | Preferred delivery date, session date |
| Yes / No Checkbox | Consent, confirmation |

### 6.6 Cart

Members may add multiple items to a cart before checking out.

| Rule | Detail |
| --- | --- |
| Same proposing member constraint | All items in a single cart checkout must have the same Proposing Member. VGC Admin-owned items form their own cart grouping. |
| Adding items | Members add items to cart from individual item pages. Cart icon shows current count. |
| Mixed cart attempt | If a member tries to add an item from a different proposing member to an existing cart, the system prompts: "Your cart contains items from [Proposing Member Name]. Start a new cart for this item?" Accepting creates a separate cart. |
| Checkout | Member reviews cart, fills buyer information fields for each item, confirms, and places the order. Token balance must cover the full cart total. |
| Token balance check | Balance is re-verified atomically at the moment of confirmation — not at cart entry. If balance is insufficient at confirmation, the order is rejected and the member sees their updated balance. |
| Order creation | Each item in the cart generates a separate Order ID for independent fulfillment tracking. |
| Stale cart item | If an item in the cart becomes Inactive or its available quantity reaches zero before the member confirms checkout, the system automatically removes it from the cart, notifies the member, and recalculates the cart total before presenting the confirmation screen. |

### 6.7 Purchase Flow

- Member browses marketplace and adds items to cart (all from the same proposing member or Admin-owned)
- System performs atomic balance check at order confirmation
- If insufficient, order is rejected
- If sufficient, VGC Tokens are immediately debited from the buyer's wallet
- For member-proposed items: tokens credited to the Marketplace Escrow Wallet (see §3.8)
- For VGC Admin-owned items: tokens credited directly to VGC Admin's VGC Token Wallet
- VGC Admin and Proposing Member are both notified of the order

### 6.8 Order Fulfillment and Settlement

| Stage | Action | Responsible |
| --- | --- | --- |
| Confirmation | Confirm the freshly placed order before fulfilment begins (§6.8.1) | Proposing Member |
| Fulfillment | Ensure successful delivery | 100% Proposing Member / Vendor |
| Proof of Delivery | Submit proof to VGC Admin and buyer within 14 days of order placement | Proposing Member |
| Dispute Window | 7 days from proof of delivery receipt | Buyer |
| Dispute Resolution | Full refund / Partial refund / Vendor favour | VGC Admin (sole discretion) |
| Settlement Request | Mark order as settled and request payout | Proposing Member |
| Payout | Release tokens from Marketplace Escrow per agreed % | VGC Admin |
| Auto-settlement | System marks settled if no dispute after 7 days from proof of delivery | System |
| No proof submitted | If no proof submitted within 14 days, VGC Admin is notified. Admin may follow up, mark as Disputed, or issue a full refund. After 30 days of no action by the Proposing Member, system auto-refunds the buyer and marks the order Cancelled. VGC Admin may extend this deadline for items with agreed lead times. |

#### 6.8.1 The Four Vendor Phases, Confirmation and Cancellation

A placed order holds the buyer's tokens in escrow and then walks four vendor
phases (owner policy 2026-09-10). Course tickets and blog Revenue Generator
tickets are exempt — they grant access at the moment of purchase and follow
their own lifecycles.

| Phase | Vendor action | Meaning |
| --- | --- | --- |
| 1. Acknowledged | Confirm order | The vendor commits a one-time, non-editable dispatch note and expected delivery date/time the buyer sees while waiting. |
| 2. Preparing | Start preparing | Fulfilment work has begun. This is the moment the buyer's free cancellation closes. |
| 3. Dispatched | Mark dispatched | The order has left the vendor. No cancellation of any kind from here. |
| 4. Delivered | Confirm delivery | Proof of delivery: note, optional link, and up to 4 photos, with the seller's bill to VGC (2.210). Starts the dispute window. |

**Item natures** (owner taxonomy 2026-09-11) — every listing declares what
kind of thing it sells, which decides its lifecycle:

| Nature | Pay | Access | Verified by | Lifecycle |
| --- | --- | --- | --- | --- |
| Product (default) | Once | One delivery | Proof of delivery | The four phases below |
| Service Job | Once | Until work done | Proof of completion | The four phases below |
| Period Pass | Per window | Seller states valid-from/until at confirmation (`pass_period_days` is the advertised typical duration; quantity = parallel units) | Vendor checks validity per visit | Confirm = activate with the stated window; expiry writes an automatic POD → response window → settle |
| Session Ticket | Per event | One check-in | Consumed at check-in | A Use Pack of exactly 1 |
| Use Pack | Once for N uses | Until quota exhausted | Vendor records each use | Last use writes an automatic POD → response window → settle |
| Lifetime Access | Once | Forever | Platform-enforced | Settles at purchase (RG blog tickets) |
| Rental | Once per term | `rental_period_days`, then returned | POD at handover; return date shown | Product flow + return-due date |

Each listing also declares its **delivery medium** — how the thing reaches
the buyer, orthogonal to the nature: **Digital Good** (a code/key/file),
**Physical Good** (shipped or handed over), **In-Person Service** (parties
meet), **Online Live Service** (over a call or stream — the confirm-time
note carries the meeting link), **Remote Deliverable** (work handed over
digitally), and **Platform-Hosted** (VGC itself enforces access — RG blogs
and courses). The medium changes the wording of dispatch and proof, not the
money flow. The propose form presents both axes as definition cards rather
than bare dropdowns.

Ongoing-access natures (Pass/Pack/Session) differ from the phase flow in two
ways: the buyer may involve VGC Admin **at any time while active** (denial of
access must not wait for a calendar deadline), and free self-cancel ends at
**activation** rather than at preparation — a day-29 cancel of a 30-day pass
would be theft of service. The vendor's unilateral full-refund cancel still
applies until completion.

Every listing carries a **delivery commitment** (1–90 days, set at proposal,
admin-approved, changed only via an edit request). Each order's deadline is
placed-at + that period; the buyer sees it at checkout and on the order, and
the phase-1 promise may not exceed it. **VGC Admin enters an order's life at
whichever comes first**: the commitment runs out before delivery (the buyer
may then raise a ticket — Admin mediates toward waiting longer, with the
buyer's agreement, or a fair escrow split with **no admin fee**), or delivery
is confirmed (the buyer has a **3-day response window** to dispute — here a
split deducts the admin fee first — or to settle early; silence auto-settles).
The vendor may cancel unilaterally at any time before delivery is confirmed:
the buyer receives the full escrow, the vendor receives nothing, and any open
pre-delivery dispute resolves in the buyer's favour automatically.

Cancellation rules follow the phases:

| When | Who cancels | How |
| --- | --- | --- |
| Before preparation starts (placed or acknowledged) | Buyer, freely | Immediate: full escrow returned, stock restored, passbook credited. |
| During preparation | Buyer **requests**; Proposing Member decides | Accept → the vendor chooses **how much of the escrow to refund (0 to full)** — preparation may already have cost them; the refund goes to the buyer with a passbook entry and the remainder settles through the normal revenue split as payment for work already done. Decline → order proceeds; the buyer is notified, the order shows the declined request (with the vendor's note), and the buyer may ask VGC Admin to intervene — which raises a dispute (§6.8.2). One request may be pending at a time; a pending request blocks every phase advance until decided. |
| After dispatch or delivery | Nobody | The dispute window (§6.8 table) is the only recourse. |

Every escrow movement — hold, refund (full or partial), settlement, admin
share — writes a passbook entry for the member whose wallet moved.

#### 6.8.2 Dispute Resolution

Marketplace order disputes follow the contract-dispute model (§14.11 pattern):
once a dispute is raised (after dispatch within the window, or after a
declined cancellation request), VGC Admin mediates through **two private chat
threads** — Admin ↔ Buyer and Admin ↔ Proposing Member — with text and photo
attachments. The parties never see each other's thread. Admin resolves at
sole discretion (full refund / partial refund / vendor favour, §6.8 table);
the chat trail stays readable after resolution but no further messages can be
sent.

### 6.9 Real World Items

Some marketplace items such as mobile recharges require VGC Admin to make an actual INR payment to fulfil the order. The member pays the fixed VGC Token price. The actual INR cost may vary. VGC Admin logs this outgoing INR payment as a Platform Outflow entry in the Expense Tracker (§10).

---

## 7. Groups

**Intent —** Members need spaces to self-organise around shared interests, projects, or sectors.

### 7.1 Overview

The Groups feature is available to all logged-in members. Members can create groups, join existing groups, and interact through group posts. Groups are tied to a single sector.

### 7.2 Group Types

| Group Type | Description |
| --- | --- |
| Public | Visible and joinable by any logged-in member. Posts readable by all logged-in members, including members who have not joined the group. Public group content is not accessible to unauthenticated visitors. |
| Private | Visible to all logged-in members (name, description and sector shown) but posts readable only by group members. Joining requires approval. |

### 7.3 Group Discovery and Default View

All groups are discoverable by all logged-in members. Default view filtered by the member's sector of interest. Members can change filter to any sector or all sectors.

### 7.4 Group Creation

| Field | Type | Notes |
| --- | --- | --- |
| Group Name | Text | Unique and descriptive |
| Group Description | Text | Purpose of the group |
| Sector | Dropdown | Gaming, Education, Financial or General |
| Group Type | Dropdown | Public or Private |
| Group Icon / Cover Image | File Upload | Optional |

#### 7.4.1 What Stays Editable After Creation

| Field | Editable? | By whom |
| --- | --- | --- |
| Group Description | **Yes** | Group Admin or Co-Admin |
| Group Icon / Photo | Yes | Group Admin or Co-Admin |
| Group Name | No — write-once | — |
| Sector | No — write-once | — |
| Group Type (Public/Private) | No — write-once | — |

The description is the field members actually keep current, so it is editable
in place from the group header. Name, sector and privacy are fixed at creation:
changing them would alter the group's identity or visibility rules after
members have already joined on that basis.

The group photo can be tapped to view it full-screen.

### 7.5 Group Roles and Permissions

| Role | How Assigned | Key Permissions |
| --- | --- | --- |
| Group Admin | Creator automatically becomes Group Admin | All permissions: manage members, approve join requests, invite members, promote Co-Admins, transfer admin status, delete group |
| Co-Admin | Promoted by Group Admin | Approve join requests, invite members, remove posts, remove members (cannot delete group or transfer admin) |
| Member | Joins via request or invitation | Create posts, comment, react, view group content |

#### 7.5.1 Group Admin Rules

| Situation | Rule |
| --- | --- |
| Admin wants to leave | Must transfer admin status to another group member first. Cannot leave without transferring. |
| Admin wants to delete | Initiates deletion. A 24-hour deletion hold is applied. All group members are notified via in-app and email that the group will be deleted in 24 hours. Members may save their own content during the hold. After 24 hours all posts and member records are permanently removed. |
| Admin wants to transfer admin status | Can transfer to any current member. Receiving member becomes new Group Admin; previous admin becomes regular member. |
| Admin is the only member | May delete the group directly without the 24-hour hold. |

### 7.6 Joining a Group

| Group Type | Method | Approval Required |
| --- | --- | --- |
| Public | Member clicks Join — directly added | No |
| Private (request) | Member sends a join request | Yes — Group Admin or Co-Admin approves or rejects |
| Private (invite) | Group Admin or Co-Admin sends an invite | Member accepts or declines |

### 7.7 Member Removal

| Aspect | Rule |
| --- | --- |
| Effect of removal | Removed member immediately loses access to the group and its posts |
| Rejoining after removal | Cannot rejoin on their own — blocked from the group |
| Re-entry via Group Admin | Only the Group Admin can re-invite a removed member |
| Co-Admin limitation | Co-Admins cannot re-invite removed members |
| Appeal to VGC Admin | A removed member may submit a reinstatement appeal to VGC Admin. Admin reviews and may reinstate the member if removal was in error. A VGC Admin reinstatement overrides the Group Admin or Co-Admin's decision. |

### 7.8 Post Content

| Content Type | Description |
| --- | --- |
| Text | Plain text. Composed in a `<textarea>`, so the author's line breaks and blank lines are the formatting, and the post preserves them exactly as typed. A body longer than five lines is collapsed behind a **See more** control. Posts stored as HTML by earlier revisions still render as formatted text |
| Images | Photo or image uploads |
| GIFs | Animated GIFs from upload |
| Videos | Video file uploads or video links |
| Polls | Multiple choice polls |
| File Attachments | Documents, PDFs and other files |
| Link Previews | Shared URLs with auto-generated preview thumbnails |

### 7.9 Post Visibility

| Group Type | Who Can Read Posts |
| --- | --- |
| Public | All logged-in members |
| Private | Group members only |

### 7.10 Moderation

| Moderator | Moderation Powers |
| --- | --- |
| Group Admin and Co-Admins | Remove posts, remove members, approve or reject join requests |
| VGC Admin | Remove posts, remove members from any group, delete any group that violates platform rules |

### 7.11 Notifications

| Event | Notified Parties |
| --- | --- |
| New post in a group | All members of the group |
| New comment on a post | Post author |
| Reply to a comment | Original commenter |
| Join request received (Private group) | Group Admin and Co-Admins |
| Join request approved or rejected | Requesting member |
| Invite sent to a member | Invited member |
| Member removed from group | Removed member |
| Admin status transferred | New Group Admin and previous Group Admin |
| Group deletion announced (24-hour hold) | All group members |

---

## 8. Blog

**Intent —** Long-form member content is valuable to the ecosystem. The Blog feature rewards effort with VGC Points, gives writers a Revenue Generator monetisation path, and keeps editorial oversight in VGC Admin's hands.

### 8.1 Overview

The Blog feature is available to all logged-in members. Any member can write and store blogs. A blog is private until published. Blogs support rich media and are tagged to one sector and multiple descriptive tags.

### 8.2 Blog Statuses

| Status | Description |
| --- | --- |
| Draft | Written and saved. Visible only to author. |
| In Review | Submitted for VGC Admin review. Visible only to author. |
| Published | Approved by VGC Admin. Visible per visibility rules. |
| Rejected | Reviewed but not approved. Visible only to author. Member may edit and resubmit. |
| Abandoned | Member has relinquished ownership. Blog slot freed. Blog remains under VGC Admin control. |
| Taken Down | Removed by VGC Admin. No longer visible to others. |

### 8.3 Writing a Blog

| Field | Type | Notes |
| --- | --- | --- |
| Blog Title | Text | Title of the blog post |
| Blog Content | Rich Content | Supports text, images, videos, GIFs, embedded links and file attachments |
| Sector | Dropdown | One sector — mandatory |
| Tags | Multi-select | Multiple tags for discovery |
| Comments Enabled | Toggle | Can be changed after publishing |

There is no cap on the number of blogs a member may write or hold.

### 8.4 Review and Approval Flow

| Step | Detail |
| --- | --- |
| 1. Member submits for review | Blog status changes to In Review. VGC Admin notified. |
| 2. VGC Admin reviews | Admin reads the blog and decides to approve or reject. |
| 3. Admin specifies Constitutional Provision points | Mandatory for both approval and rejection. Points can be 0 to any amount. |
| 4a. Approved | Blog status changes to Published. Member receives specified VGC Points. |
| 4b. Rejected | Blog status remains Rejected. Member receives specified VGC Points (may be 0). Member may edit and resubmit. |

### 8.5 Revenue Generator Blogs

| Aspect | Rule |
| --- | --- |
| Eligibility | Any member with a Published blog. No subscription required. |
| Prerequisite | Blog must already be approved and published before a Revenue Generator ticket can be proposed. |
| Marketplace item proposal | Author proposes a view ticket to VGC Admin via the standard marketplace proposal process (§6.3). |
| Listing | VGC Admin reviews and lists the ticket. Revenue sharing agreed and fixed at listing. Typically 90% to author, 10% to VGC Admin. |
| Blog visibility after conversion | Blog becomes visible only to members who have purchased the view ticket. |
| Grandfathering | Members who had already liked or commented on the blog before it became a Revenue Generator retain read access at no charge. All new readers require a ticket. |

### 8.6 Blog Visibility

| Blog State | Visible To |
| --- | --- |
| Draft | Author only |
| In Review | Author only |
| Rejected | Author only |
| Published (standard) | All logged-in members |
| Published (Revenue Generator) | Members who have purchased the view ticket + grandfathered prior readers |
| Abandoned | Under VGC Admin control |
| Taken Down | Not visible to others. Author can see it in their blog list. |

### 8.7 Blog Deletion and Abandonment

| VGC Points Earned | Blog State | Member Action Available | Outcome |
| --- | --- | --- | --- |
| 0 points | Draft or Rejected (never published) | Delete permanently | Blog permanently removed |
| 0 points | Published | Abandon only | Blog remains under VGC Admin control |
| More than 0 points | Any | Abandon only | Blog slot freed; blog remains under VGC Admin control |

A Published blog — regardless of points awarded — cannot be permanently deleted by the member. This protects content the community has already engaged with.

Before confirming abandonment the member is shown a plain disclaimer: ownership will be permanently transferred to VGC Admin, the blog will be removed from the public feed, and the record is retained in the backend for audit purposes. VGC Admin has full discretion over the abandoned content.

**On abandonment, three things happen beyond the status change:**

1. **Sale stops.** If the blog is a Revenue Generator, its marketplace ticket is
   deactivated so no further tickets can be sold. Previously the listing stayed
   active while the blog itself was already unreadable, so members could buy a
   ticket to a blog they could never open.
2. **It leaves the saved list of everyone who did not buy a ticket.** Those
   saved/favourite rows are deleted outright, not merely hidden by a filter,
   and a blog that is not Published can no longer be newly saved. Members who
   **purchased** the Revenue Generator ticket are the exception: their
   favourite entry is kept — and created if they never saved the blog — so
   the content they paid for stays reachable (the public feed only lists
   Published blogs, so favourites is a purchaser's path back to it).
3. **VGC Admin is notified** that the blog is awaiting a decision in the
   Abandoned queue.

Read access after abandonment: VGC Admin, plus members who purchased the
Revenue Generator ticket, who retain **read-only** access (no new likes or
comments). Grandfathered readers (free access via prior likes/comments) and
the author lose access. This resolves the former open item on ticket-holder
refunds: purchasers keep what they paid for, so no refund arises on
abandonment. (§8.9 takedown refunds remain a separate, unimplemented rule.)

**The purchaser guarantee is status-proof** (owner rule, 2026-09-21): a member
who bought a Revenue Generator ticket while the blog was live keeps read
access through **every** later state the blog can reach — abandonment,
takedown, and the author archiving it. No action available to the author can
take away what was bought; the only hard delete in the system (§8.7 table,
row 1) is limited to never-published blogs, which by definition can have no
purchasers. Until 2026-09-21 archiving was the one path that violated this —
the archive endpoint promised purchaser access in a comment while the read
endpoint knew nothing of it, so archiving an RG blog silently cut every
ticket-holder off.

### 8.8 Engagement

| Feature | Detail |
| --- | --- |
| Likes | Any logged-in member who can view the blog may like it. |
| Comments | Any logged-in member who can view the blog may comment. Author can enable or disable comments at any time. |
| Default sector view | Members see blogs matching their sector of interest by default. Filter can be changed. |
| Search and discovery | Blogs are searchable by sector tag and descriptive tags. |

### 8.9 Moderation

| Moderator | Powers |
| --- | --- |
| VGC Admin | Can take down any published blog. When a Revenue Generator blog is taken down, its ticket is automatically closed and all ticket purchasers receive a full VGC Token refund. Can permanently delete any Abandoned blog. |
| Blog Author | Can delete their blog (if never published and 0 points earned) or abandon it. Can enable or disable comments at any time. |

### 8.10 Notifications

| Event | Notified Parties |
| --- | --- |
| Blog submitted for review | VGC Admin |
| Blog approved and published | Blog author |
| Blog rejected | Blog author |
| Blog taken down by VGC Admin | Blog author |
| Revenue Generator blog taken down — ticket closed and refunded | All members who purchased the view ticket |
| Revenue Generator ticket listed on marketplace | Blog author |
| Revenue Generator ticket purchased | VGC Admin and Blog author |
| New comment on a blog | Blog author |

---

## 9. Loan to Members

**Intent —** VGC Admin extends short-term INR assistance to members in need with no collateral. The facility is interest-free for the first year, and charges interest only after that. This keeps it what it is meant to be — a short-term welfare bridge — without turning a late repayment into a penalty the member cannot climb out of.

> **Revised 2026-08-01.** §9.5–§9.6 previously specified a three-phase mechanism (help at ₹10/token, a Year-2 rebase at the ₹8.50 surrender rate, then 10% p.a. from Year 3). That structure was replaced by the owner and this section now describes what is built. See §9.5.

### 9.1 Overview

Any logged-in member may submit a loan request to VGC Admin. Approved loans are tracked by a unique Loan ID. Repayment is in VGC Tokens. A member may hold multiple active loans simultaneously.

### 9.2 Loan Request Form

| Field | Type | Notes |
| --- | --- | --- |
| Member ID | Text | Auto-filled from session |
| Full Name | Text | Auto-filled from profile |
| Mobile Number | Number | Auto-filled from profile |
| INR Amount Requested | Number | Amount needed |
| UPI ID | Text | For INR transfer on approval. The disbursement is sent here, so it is required. |
| Repayment Period | Select | **Minimum 12 months.** Longer terms are offered (12/18/24/36/48/60); shorter ones are not. The Planned Return Date is derived from this. |
| Planned Return Date | Date | Derived from the repayment period. Not merely informational — it can end the interest-free window early (§9.5). Enforced server-side at ≥ 12 months from today. |
| Purpose / Reason | Text | Member states the reason |
| Supporting Document | File Upload | Optional. Stored as a Cloudinary URL — Xano file storage is unavailable on the current plan. |
| Date of Request | DateTime | Auto-filled by system |

**Confirmation before submission.** The member is shown every field back — amount, term, return date, UPI ID, purpose, document, the tokens they will owe, and the interest terms — and nothing reaches VGC Admin until they confirm it.

### 9.3 Loan States

| State | Description | Triggered By |
| --- | --- | --- |
| Pending | Awaiting VGC Admin review | Member submits form |
| Rejected | Admin declined the request | VGC Admin marks Rejected |
| Approved | Admin approved and transferred INR | VGC Admin marks Approved |
| Active | Loan live with outstanding balance | Set alongside Approved |
| Settled | Member fully repaid | System marks when balance = 0 |
| Written Off | Admin forgiven the balance | VGC Admin marks Written Off |

### 9.4 Loan Approval Flow

| Step | Detail |
| --- | --- |
| 1. Member submits request | Loan ID generated. Status: Pending. VGC Admin notified. |
| 2. VGC Admin reviews | Admin views purpose, amount, UPI ID and document. |
| 3a. Rejected | Status: Rejected. Member notified. No INR transferred. |
| 3b. Approved | Admin transfers INR to member's UPI ID. Admin records the actual INR transferred and the transfer reference, and marks Approved. |
| 4. Loan becomes Active | The token principal owed is established and the interest-free window is fixed. Status: Active. **The member's token wallet is not debited** — see §9.5. |

#### 9.4.1 Admin Funding Requirement

**Revised 2026-09-21.** A loan is funded out of the **Spendable Pool**
(§3.7.1), not the retired undifferentiated Admin INR wallet this section
originally named, and not the PTS Pool. A loan is VGC Admin choosing, in the
moment, to extend welfare assistance out of discretionary funds — unlike a
Token Surrender payout or an Investment Payout, it does not trace back to a
prior promise the platform already made, so it draws from the same pool an
ordinary expense would. Approval is refused when the Spendable Pool balance
cannot cover the disbursement, naming both figures; **the member is simply
not granted the amount** — the Admin's only options are to lower the
disbursed amount or reject the request. The approval screen shows the
Spendable Pool's current balance and what would remain, so the constraint is
visible before submitting. There is no fallback to the PTS Pool: a loan
request the Spendable Pool cannot cover is not a loan VGC can currently make.

**This retires the PTS-floor/D-projection guard added 2026-09-18.** That
guard refused approval while the rate was floored, or when the disbursement
itself would take `D` to zero or below — necessary while disbursement was a
full-weight draw on the platform's PTS backing. Since Loan Disbursement no
longer touches the PTS Pool in either direction, it cannot floor the rate, and
the guard has nothing left to check. The Spendable Pool balance check above is
now the only funding precondition on loan approval.

#### 9.4.2 Disbursement Is Recorded as a Platform Outflow

Approving a loan **automatically writes a Platform Outflow entry in the Expense
Tracker** and debits the Admin INR Receipt Ledger through it. This is not a
separate manual step for the Admin to remember — it is part of the approval, so
the expense log and the wallet cannot drift apart.

This follows the §3.7 rule that the Platform Outflow entry is the *sole* debit
mechanism on the Admin ledger. Token Surrender payouts, investment returns and
sponsorship refunds already deferred to it; loan disbursement was the one
payout that did not, and previously credited the member while leaving the Admin
side entirely unaccounted.

The generated entry is categorised `Financial & Insurance / Loan Disbursement`,
references the loan, and is written Settled and locked.

**Consequence for the Point Token Scheme rate:** since 2.28, this entry is
routed to the **Spendable Pool** (§3.7.1), not the PTS Pool — so a loan
disbursement has **no effect on `D`** at all, in either direction (§4.1).
Earlier revisions of this section described avoiding a double-subtraction
against the rate formula; that concern no longer applies, because Loan
Disbursement is no longer subtracted from the rate formula even once. Total
lending is still reported in the rate breakdown (`I_loan`, §4.1) purely for
visibility.

### 9.5 Interest Mechanism

**The debt is the loan's outstanding balance, and nothing else.** Approval records what the member owes in VGC Tokens; it does not touch their wallet. Tokens move exactly once, when the member repays (§9.7).

> This replaced an earlier design in which approval debited the token wallet *and* set the loan's outstanding balance to the same figure, while repayment debited the wallet again. That charged the same debt twice: a member with a ₹25,250 loan held a wallet at −2,525 tokens against an outstanding of 2,525, and reaching Settled would have cost 2,525 tokens to return the wallet to zero plus 2,525 more to hand over. The approval-day debit also had no matching credit anywhere, so the tokens were destroyed rather than transferred.

**Principal.** On approval, the member owes:

```
principal_tokens = INR actually disbursed / buy rate   (₹10 per token by default)
```

**Interest-free window.** No interest accrues until:

```
interest_free_until = the EARLIER of
    approval date + 365 days
    the member's Planned Return Date
```

This is fixed at approval and stored on the loan, so a later edit to the Planned Return Date cannot move a member's terms retroactively. Because the minimum term is 12 months (§9.2), in practice the window is a full year unless the member chose exactly 12 months and approval was delayed.

**After the window.** 10% per annum, **simple**, accrued per whole day on the **unpaid principal only** — never on unpaid interest:

```
daily interest = principal outstanding × 0.10 / 365
```

Whole days rather than fractions, so a member checking twice in one day sees the same figure both times; the remainder carries forward rather than being lost. Settling one month late costs roughly 0.83%, not a full year's interest.

**When it is charged.** Accrual is lazy — computed on read rather than by a nightly job, because scheduled tasks are a paid Xano feature not available on the current plan. It is idempotent: charging depends only on the elapsed time since interest was last settled, so reading twice charges once. Read-only screens (the admin list) project the same figure arithmetically from the stored row without writing.

**A written-off or settled loan stops accruing permanently.**

| Period | Method | Notes |
| --- | --- | --- |
| Approval | `principal = INR disbursed / ₹10` | Recorded as the loan's opening balance. Wallet untouched. |
| Approval → interest-free date | No interest | The member owes exactly the principal. |
| After the interest-free date | `+ principal × 10% / 365` per day | Simple, on unpaid principal. Continues until Settled or Written Off — there is no year at which it stops. |

### 9.6 Worked Example

A ₹18,000 loan taken over a 24-month term, approved 1 Aug 2026. The interest-free window is one year — the 24-month term does not extend it.

| Event | Calculation | Principal | Interest | Outstanding |
| --- | --- | --- | --- | --- |
| 1 Aug 2026 — Approval | ₹18,000 / ₹10 | 1,800.00 | 0.00 | 1,800.00 |
| 1 Oct 2026 — Member repays 500 tokens | Inside the free window, all of it clears principal | 1,300.00 | 0.00 | 1,300.00 |
| 1 Aug 2027 — Interest-free window ends | Nothing charged on the day itself | 1,300.00 | 0.00 | 1,300.00 |
| 5 Sep 2027 — 35 days later | 1,300 × 10% × 35/365 = 12.47 | 1,300.00 | 12.47 | 1,312.47 |
| 5 Sep 2027 — Member repays 100 tokens | Interest first (12.47), then principal (87.53) | 1,212.47 | 0.00 | 1,212.47 |
| 4 Sep 2028 — 365 days later | 1,212.47 × 10% × 365/365 = 121.25 | 1,212.47 | 121.25 | 1,333.71 |

Had the member settled the full 1,800 before 1 Aug 2027, the loan would have cost them nothing beyond the principal.

### 9.7 Member Repayment

| Aspect | Rule |
| --- | --- |
| Payment method | Member initiates payment from the Loan details view. Tokens are debited from the member's wallet and credited to VGC Admin's VGC Token Wallet. The member must hold the tokens — this debit is balance-checked. |
| Allocation | Accrued interest is cleared first, then principal. Each payment records the split so the member can see it rather than infer it. |
| Installments | Any number of installments of any amount at any time. |
| Full settlement | A "settle in full" action exists as its own control rather than an amount to type: accrued interest carries more decimal places than a member can enter, so no typed figure lands exactly on zero. |
| Overpayment | Refused. A payment may not exceed the current outstanding balance. |
| Settled loans | Accept no further repayments and accrue no further interest. |
| Multiple active loans | Each Loan ID is tracked independently, and interest accrues per loan. Loans are processed in Loan ID order. |
| Consolidated position | Members with more than one active loan see the combined outstanding — split into principal and interest — above the list, plus a per-loan schedule showing the interest-free date, days remaining, and what interest will cost once it starts. |

### 9.8 Loan ID Details View

| Information | Detail |
| --- | --- |
| Loan ID | Unique system identifier |
| Status | Current state |
| INR Amount Requested / Approved | What was asked for, and what VGC Admin actually transferred |
| UPI ID | Where the disbursement was sent |
| Transfer Reference | Admin's UPI/bank reference for the transfer |
| Repayment Period | Term in months, as chosen |
| Planned Return Date | Member's stated date at application |
| Date of Approval | When the loan became Active |
| Interest-Free Until | The date after which 10% p.a. begins (§9.5) |
| Principal Owed at Approval | Opening token balance |
| Current Outstanding Balance | VGC Tokens currently owed, split into principal and accrued interest |
| Charge History | Opening balance and any interest charged, with date and calculation |
| Repayment History | All repayments with date, tokens paid, and the interest/principal split |
| Supporting Document | Link to the member's uploaded document, if any |
| Reason | Rejection reason or write-off reason, where applicable |

The same information — plus the member's name, member ID, email and mobile — is available to VGC Admin from the Loan Management screen, since approving a loan means transferring real money to the UPI ID shown.

### 9.9 Written Off

VGC Admin may write off a loan when one or more of the following applies: (a) outstanding balance is below the minimum threshold set by Admin in the Admin Panel; (b) member has documented hardship; (c) loan has been Active for more than 5 years with no repayment activity. Write-off decisions are logged with a stated reason in the Admin Panel audit trail.

| Action | Effect |
| --- | --- |
| VGC Admin marks Written Off | Interest is brought up to date first, so the audit trail records the real figure being forgiven. Outstanding balance, principal and accrued interest all set to zero. No further interest. Loan ID closed. Member notified of the amount cleared. |

### 9.10 Notifications

| Event | Notified Parties |
| --- | --- |
| Loan request submitted | VGC Admin (with amount, term and UPI ID) |
| Loan request approved | Member (with amount, UPI ID, tokens owed and the interest terms) |
| Loan request rejected | Member (with the admin's stated reason — a reason is required) |
| Repayment made | VGC Admin and Member (member's notice carries the interest/principal split) |
| Loan fully settled | Member and VGC Admin |
| Loan written off | Member (with the amount cleared) |

Interest accrues continuously rather than as discrete annual events, so there is no "annual debit applied" notification. The member sees the running interest figure and a countdown to the interest-free date on the Loans screen instead.

---

## 10. Expense Tracker

**Intent —** Every member gets a personal expense ledger. For VGC Admin, this module is the sole mechanism through which the PTS Pool and Spendable Pool (§3.7.1) are debited. Admin's Platform Outflow entries are publicly visible to all logged-in members, supporting ecosystem transparency.

### 10.1 Overview

The Expense Tracker is available to all logged-in members. Members record real-world expenses privately. For VGC Admin, every outgoing INR payment must be logged as a Platform Outflow entry — this is the sole debit mechanism for the Admin's pools. Platform Outflow entries are visible (read-only) to all logged-in members on the Platform Financial Ledger page. All other entries are strictly private. Which pool a Platform Outflow entry debits is determined automatically by its category, not chosen by the Admin — see §10.7.

### 10.2 Expense Entry Form

| Field | Type | Notes |
| --- | --- | --- |
| Entry ID | Auto | System-generated |
| Date of Payment | Date | Date of expense |
| Amount (INR) | Number | Amount in INR |
| Payment Mode | Dropdown | Cash, UPI, Debit Card, Credit Card, Net Banking, Cheque, Mobile Wallet, EMI, BNPL, Other |
| Platform / Reference | Conditional | Additional fields based on Payment Mode (see §10.3) |
| Main Category | Dropdown | 15 main categories (see §10.4) |
| Specific Category | Dropdown | Dependent on Main Category |
| Reason / Remark | Text | Free-form note or informal IOU detail |
| Entry Type | Dropdown | **Personal** (default for all members — does not affect any wallet) / **Platform Outflow** (VGC Admin only — debits the PTS Pool or Spendable Pool, whichever §10.7 resolves for the entry's category). The Entry Type dropdown is available only in the Admin's expense entry form; general members do not see this field. Platform Outflow entries created by Admin are publicly visible on the Platform Financial Ledger page (see §10.1); all other entries remain private. |
| Remark Visibility | Toggle | **VGC Admin only, applies to Platform Outflow entries only.** Admin may set the Reason / Remark field for each Platform Outflow entry to **Public** (the remark is shown on the Platform Financial Ledger page) or **Private** (the remark is visible only in the Admin interface). Default is Private. All other Platform Outflow fields (date, amount, main category, specific category, payment mode) are always visible on the public Platform Financial Ledger page regardless of this setting. |
| Settlement Status | Toggle | Pending (default) or Settled |
| Date of Entry | Auto | System timestamp |

**Settlement confirmation:** Marking an entry as Settled requires the member to confirm via a dialog: *"Once marked Settled, this entry cannot be edited or deleted. Confirm?"* After confirmation, the entry is permanently locked. There is no undo window.

### 10.3 Payment Mode and Platform Details

| Payment Mode | Platform / Bank Field | Reference / Additional Field |
| --- | --- | --- |
| Cash | None | None |
| UPI | Dropdown: Google Pay, PhonePe, Paytm, BHIM, Amazon Pay, Cred, WhatsApp Pay, Other | UPI Transaction ID (optional) |
| Debit Card | Dropdown of major banks: SBI, HDFC, ICICI, Axis, Kotak, PNB, Bank of Baroda, Canara, Yes Bank, IndusInd, Other | Transaction Reference (optional) |
| Credit Card | Dropdown: HDFC, ICICI, SBI, Axis, Kotak, Amex, Citibank, IDFC First, Yes Bank, IndusInd, Other | Transaction Reference (optional) |
| Net Banking | Free text — member enters bank name | UTR Number (optional) |
| Cheque | Free text — member enters bank name | Cheque Number (optional) |
| Mobile Wallet | Dropdown: Paytm Wallet, Amazon Pay Balance, Mobikwik, Freecharge, JioMoney, Other | Transaction Reference (optional) |
| EMI | Free text — member enters lender or platform name | EMI Reference (optional) |
| Buy Now Pay Later (BNPL) | Dropdown: Simpl, LazyPay, ZestMoney, Amazon Pay Later, Flipkart Pay Later, Other | Order Reference (optional) |
| Other | Free text — member describes the payment method | Reference (optional) |

### 10.4 Main Categories and Specific Categories

| Main Category | Specific Categories |
| --- | --- |
| Household | Rent / Mortgage, Electricity, Water, Gas / LPG Cylinder, Internet / Broadband, Cable / DTH, Society / Maintenance Charges, Home Repairs / Renovation, Domestic Help, Furniture / Fixtures, Home Appliances, Pest Control, Home Security |
| Food & Dining | Groceries / Vegetables, Restaurant / Cafe / Dhaba, Food Delivery, Snacks / Street Food, Beverages, Bakery / Sweets / Mithai |
| Transportation | Petrol / Diesel / CNG, Vehicle Servicing / Repair, Auto / Rickshaw / E-Rickshaw, Cab / Taxi, Bus / Metro / Local Train, Toll / Parking, Vehicle Insurance, Vehicle EMI, Air Travel, Rail Travel, Road Trip / Interstate Travel |
| Healthcare & Medical | Doctor / Consultation Fee, Medicines / Pharmacy, Diagnostic / Lab Tests, Hospitalisation / Surgery, Dental Treatment, Eye Care / Optician, Mental Health / Therapy, Health Insurance Premium, Gym / Fitness / Yoga |
| Education | School / College Fees, Tuition / Coaching Classes, Books / Stationery, Online Courses / Certifications, Examination / Application Fees, Uniforms / School Supplies, School Events / Trips |
| Shopping & Lifestyle | Clothing / Apparel, Footwear, Electronics / Gadgets, Mobile / Accessories, Personal Care / Grooming / Salon, Jewellery / Watches, Home Decor, Gifts / Presents, Toys / Games, Sports Equipment |
| Entertainment & Leisure | Movies / Cinema, OTT / Streaming Subscriptions, Gaming, Sports / Fitness Activities, Concerts / Shows / Events, Books / Magazines, Hobbies / Crafts / Art, Amusement / Theme Parks |
| Travel & Holidays | Hotel / Accommodation, Flight Tickets, Train / Bus Tickets, Sightseeing / Entry Tickets, Travel Insurance, Foreign Exchange / Forex, Travel Accessories / Luggage, Holiday Shopping |
| Financial & Insurance | Loan EMI Repayment, Credit Card Bill Payment, Life Insurance Premium, Vehicle Insurance Premium, Home Insurance Premium, Mutual Fund / SIP, Fixed Deposit / RD, Taxes / Government Fees, Professional Fees |
| Office & Business | Office Supplies / Stationery, Business Travel / Conveyance, Client Entertainment, Courier / Delivery / Logistics, Software / Tools Subscription, Equipment / Machinery, Marketing / Advertising, Printing / Photocopying, Business Registration / Legal, Employee Salaries / Wages |
| Utilities & Subscriptions | Mobile Recharge / Postpaid Bill, Landline / Broadband Bill, Streaming Platforms, Software / App Subscriptions, Cloud Storage / Hosting, Domain / Website |
| Social & Occasions | Wedding / Reception, Birthday / Anniversary, Religious Ceremony / Pooja / Festival, Donations / Charity, Gifts to Others, Party / Celebration |
| Pets | Veterinary / Medical, Pet Food / Treats, Grooming, Pet Accessories, Pet Medicines |
| Remittance & Transfers | Family Support / Sent to Family, Paid on Behalf of Someone, Rent Paid to Landlord, Friend / Colleague Reimbursement Given |
| Miscellaneous | Unclassified Expense, Other |

### 10.5 Entry States and Edit / Delete Rules

| Status | Description | Edit / Delete Allowed |
| --- | --- | --- |
| Pending | Default status. Expense unresolved. | Yes |
| Settled | Member confirmed expense fully resolved. Permanently locked after confirmation dialog. | No |

### 10.6 Dashboard and Summary View

| Dashboard Element | Detail |
| --- | --- |
| Total Expenses Recorded | Sum of all entries (Pending and Settled) in INR |
| Pending vs Settled Breakdown | Count and INR value of each |
| Spending by Main Category | Chart and table |
| Monthly Spending Summary | Total INR per month |
| Spending by Payment Mode | Breakdown by payment method |
| Recent Entries | Most recent entries with quick access |
| Filter and Search | Filter by date range, category, payment mode, settlement status. Full text search on Reason / Remark. |

### 10.7 Pool Routing and the Spendable Pool Gate

**Revised 2026-09-21.** Every Admin Platform Outflow entry debits exactly one
of the two Admin pools (§3.7.1); which one is resolved automatically from the
entry's Specific Category and is not an admin-editable field.

| Specific Category | Pool debited |
| --- | --- |
| Financial & Insurance → Loan Disbursement | Spendable Pool only — no PTS Pool fallback (§9.4.1) |
| Financial & Insurance → Investment Payout | Spendable Pool, PTS Pool on shortfall (final, §3.7.1) |
| Token Surrender payout | PTS Pool, Spendable Pool on shortfall (final, §3.7.1) |
| Sponsorship fulfilment expense (while the sponsorship is `active`) | That sponsorship's own escrow — not a pool at all, see §13.4 |
| Sponsorship settlement shortfall (auto-written) | Spendable Pool |
| Every other category | Spendable Pool only |

**The last two rows are the ones that matter day to day.** An ordinary
Platform Outflow — utilities, supplies, event costs, anything an admin would
recognise as "just an expense" — and, as of 2.28, a **Loan Disbursement**
too, can only ever debit the Spendable Pool, and each is refused outright if
that balance can't cover it: *"Spendable Pool balance (₹X) is insufficient
for this ₹Y expense/disbursement."* There is no fallback to the PTS Pool for
either class, by design (§3.7.1) — neither an ordinary expense nor a loan can
move the exchange rate any more, because the wallet they draw from was never
credited with money the rate counted as backing. This is the direct fix for
the incident that prompted this revision: a ₹10,000 entry meant to read
₹1,000, logged under Miscellaneous, would now fail as an ordinary balance
check — a boring, comprehensible error — rather than silently flooring the
live rate.

---

## 11. Gaming Sector

**Intent —** Passionate members lead game-specific communities as Pioneers, running seasons of events, managing participants, and earning from their leadership. VGC Admin holds funds and adjudicates disputes, so Pioneers can focus on delivering great experiences while the ecosystem stays financially safe.

### 11.1 Community Games

Any game can become a Community Game in the VGC ecosystem. A game is formally listed only after VGC Admin reviews and approves a complete proposal submitted by the prospective Pioneer.

### 11.2 Becoming a Pioneer — Overview

To become a Pioneer, a member must purchase a designated Pioneer Candidacy marketplace item listed by VGC Admin. This purchase is the mechanism through which the non-refundable proposal fee is paid.

| Aspect | Rule |
| --- | --- |
| Proposal fee | 50 VGC Tokens — paid via the **New Game Proposal Candidacy** marketplace item listed by VGC Admin. This is a distinct item from the Election Candidacy item used in §11.6.1. |
| Refundability | Non-refundable regardless of outcome |
| What it unlocks | Access to submit all three sets of information (§11.3) |
| Simultaneous pioneerships | Maximum one active pioneership per member at any time |
| Role overlap | Pioneer can also be Manager and Treasurer of the same season |

> **Implementation note (2026-08-22).** The built flow
> (`PioneerCandidacyScreen`, `pioneer-candidates` POST/PATCH) is a single
> registration form, not a marketplace-item purchase. There is no **New Game
> Proposal Candidacy** or **Election Candidacy** marketplace listing — the form
> debits VGC Tokens directly via `mutate_wallet` and never touches the
> marketplace/cart system. The two fee *amounts* now match this table exactly:
> the game picker's last option is "Add New Game" (mandatory name, creates the
> `games` row in the same request, 50-token fee); picking an existing active
> game from the dropdown is 10 tokens. What the amount is gated on differs from
> the spec, though: it is "was a new `games` row created this request", not
> "which of two distinct marketplace items did the member purchase" — there is
> currently no per-election-cycle Election Candidacy concept, so a member
> re-standing for a game that already has a Pioneer pays the same 10 tokens as
> anyone else.
>
> Only §11.3.2 (Season Details) is collected, and not completely — no
> Committee Members block, no §11.3.1 or §11.3.3 as separate steps, no §11.4
> no-edit-after-submission lock (the form is explicitly editable while
> `status = pending`), no formal invitation-letter flow beyond a notification.
> Season Image and each event's Image are collected (Cloudinary URL, not the
> `File Upload` type this SRS specifies — consistent with every other
> member-uploaded image in this workspace, see `ENGINEERING_PRACTICES.md`
> TR-226) and copied onto the `seasons`/`events` rows when the election closes.
> The per-event "Rules and Details" field is the real rich-text editor (not
> plain text) as of the same date — see §11.3.3's implementation note below for
> the three fields that are *not*.

### 11.3 Three-Set Information Structure

Every pioneer candidate must submit three distinct sets of information. All three are reviewed together by VGC Admin before any decision.

#### 11.3.1 Set 1 — Community Game Setup

| Field | Type | Notes |
| --- | --- | --- |
| Game Name | Text | Official name of the game |
| Game Logo | File Upload | Official logo |
| Game Genre | Text | e.g. Strategy, Battle Royale, Sports, Card Game |
| Game Preface | Rich Text | How this game should exist in the VGC ecosystem. Rendered as plain text today, and no screen writes it — see the implementation note in §11.3.3 |

#### 11.3.2 Set 2 — Season Details

| Field | Type | Notes |
| --- | --- | --- |
| Season Name | Text | Title of the proposed season |
| Season Image | File Upload | One image representing the season |
| Funding Type | Dropdown | Independent Funding or Secure Funding |
| Overall VGC Points Budget | Number | Total VGC Points Pioneer commits to distribute across all events |
| Starting Date | Date | Proposed season start date |
| Ending Date | Date | Proposed season end date (2 to 4 months duration) |
| Number of Events | Number | Total events planned |
| Event Details (per event) | Repeating block | For each event: Name, Image, Rules and Details, Rewarding Rules, Participant Information Fields (each with Label and Input Type: Text, Number, Dropdown, File Upload, Date Picker, Yes/No Checkbox) |
| Committee Members | Repeating block | For each member: Name, Image, Role (Manager / Treasurer) |

#### 11.3.3 Set 3 — Marketplace Item Proposal

| Field | Type | Notes |
| --- | --- | --- |
| Item Name | Text | Name of the marketplace item |
| Item Image(s) | File Upload | One or more images |
| Unit Price | Number | Price in VGC Tokens |
| Item Stock | Number | Number of units available |
| Item Description | Rich Text | Full description |
| Buyer Information Fields | Repeating block | Fields required from buyer — each with Label and Input Type |

> **Implementation note (2026-08-05).** Three fields this SRS types as **Rich
> Text** are built as plain text: Item Description (above), Game Preface
> (§11.3.1) and Course Description (§12.2). Their compose control is a plain
> `<textarea>`, not the rich editor used for blogs, contract requirements and
> detailed proposals — so the author's line breaks are the only formatting they
> carry, and the read screens now preserve those (`.text-block`). Game Preface
> has no compose screen at all; it is seeded.
>
> Whether these fields should gain the rich editor to match this specification,
> or the specification should be corrected to plain text, is **undecided** —
> recorded here rather than silently resolved in either direction.

### 11.4 Submission Rules — No Modifications Permitted

| Rule | Detail |
| --- | --- |
| No editing after submission | Once all three sets are submitted, no modifications are permitted under any circumstances. |
| Error or omission | Pioneer must purchase a new Pioneer Candidacy item and submit a completely fresh candidacy. The new submission supersedes the previous one for review purposes. The original 50-token fee is non-refundable. |
| Rationale | The submission represents a formal commitment to the community. Mistakes are not acceptable from a Pioneer. |

### 11.5 First-Time Community Game Listing (Season 1)

| Step | Detail |
| --- | --- |
| 1. Member purchases Pioneer Candidacy item | Access to all three submission sets unlocked |
| 2. Member submits all three sets | Community Game Setup, Season Details and Marketplace Item Proposal |
| 3. VGC Admin reviews | Admin evaluates all three sets together |
| 4a. Approved | Game listed as Community Game. Season and events set up. VGC Admin sends letter of invitation to Pioneer (see §11.7). |
| 4b. Rejected | Proposal declined at sole discretion of VGC Admin. The 50-token fee is non-refundable. |

### 11.6 Pioneer Elections (Season 2 Onwards)

#### 11.6.1 Candidacy Registration Window

| Aspect | Rule |
| --- | --- |
| Registration opens | Any time during the ongoing season |
| Registration closes | 15 days before the ongoing season ends |
| How to register | Candidate purchases the **Election Candidacy** marketplace item (a separate item from the New Game Proposal Candidacy item used in §11.2) and submits Set 2 and Set 3. Set 1 not required — game already listed. VGC Admin lists one Election Candidacy item per game per election cycle. |
| Candidacy deposit | 10 VGC Tokens per candidate — the price of the Election Candidacy item |
| Deposit return rule | Returned only if the candidate receives at least 3 votes. Forfeited if fewer than 3 votes — absolute rule regardless of whether the candidate wins. |
| Minimum candidates | At least 1 candidate must be registered for an election to be held |

#### 11.6.2 VGC Admin Candidate Review and Publishing

After registration window closes, VGC Admin reviews all submitted candidacies and publishes the official candidate list.

| Information Published | Detail |
| --- | --- |
| Candidate Name | Name of the contesting member |
| Proposed Season Preface | Candidate's vision |
| Events Summary | Overview of planned events |
| Funding Type | Independent or Secure |

#### 11.6.3 Election Timing and Voting

| Aspect | Rule |
| --- | --- |
| Election held | When 3 days are remaining in the ongoing season |
| Voting rights | Members who entered at least one event (an entry or a proof of work) of the game's previous or ongoing season vote free. Anyone else must hold the election's voting ticket from the VGC Marketplace (SRS 2.38). |
| Voting rights ticket price | Set by VGC Admin |
| Result | Candidate with maximum votes wins |
| Tie resolution | If two candidates are tied on maximum votes, VGC Admin casts the deciding vote. If three or more candidates are tied on the same maximum vote count, VGC Admin selects the winner directly. In all tie cases the selection and rationale are recorded publicly and visible to all members in the Election Results section for that game. |

### 11.7 Season Commencement — Idea First, Then Money, Then Listing

> **Rewritten 2026-09-22 (owner design, SRS 2.30).** The previous mechanism —
> invitation letters, a Secure Funding Deposit marketplace item, a 50/50
> points split with Admin, and a 26% reward split across committee roles — is
> retired in full. What follows is the built design.

**The ordering principle:** a candidacy is an *idea*, and the idea must be
visible to the people judging it — VGC Admin for a first-time selection,
voters for an election — *before* any money moves. Financial setup happens
only after the judgement, and public listing of the season happens only after
the financial setup. Three gates, in order: **visible → decided → funded →
listed**.

#### 11.7.1 First-Time Selection Path (new game)

| Step | Rule |
| --- | --- |
| 1. Candidacy submitted | The full season idea (name, description, dates, budget, funding model, events with reward rules) is visible to VGC Admin. The 50-token game fee moves to **escrow** — counted as the member's in the PTS formula, and credited to nobody yet. |
| 2. Admin selects | Admin adds the game's official name, logo and description; the game goes live in Community. **Only now** are the 50 escrowed tokens credited to VGC Admin. (An admin decline refunds the 50 tokens and removes the proposed game.) |
| 3. Pioneer funds | The season enters `pending_funding`, visible to the pioneer and Admin only. The pioneer settles the financial commitment per the funding model (§11.13) — no deadline pressure on the first season of a new game. |
| 4. Season lists | On funding settlement the season's details **lock** and it lists publicly as `upcoming`, with a countdown to its start date-time. It opens for participation automatically at that moment. |

#### 11.7.2 Election Path (game with a running season)

| Deadline | Rule |
| --- | --- |
| Candidacy window closes | All candidacies must be filed **at least 15 days before the ongoing season ends**. From filing, every candidate's full season idea is publicly visible so candidates can campaign for votes. |
| Election held | **3 days before** the ongoing season ends. |
| Voting window | **24 hours**, exactly. Results display the moment the window closes. |
| Winner funds | Automatically: the winner's funding has been in escrow since VGC Admin confirmed their candidacy, so the season is funded the moment the result is decided, and every other candidate's escrow is refunded (SRS 2.37). Candidacies should therefore be confirmed before voting opens. |
| New season lists | Only when BOTH are true: the winner has funded, and the current season has ended. Then it lists as `upcoming` with its countdown. |
| Winner fails to fund | No longer arises for a confirmed candidacy — its funding is already held (SRS 2.37). An unconfirmed winner's season waits in `pending_funding` and funds the moment VGC Admin confirms it. |
| All candidates fail | The game **leaves Community** — status inactive — until a new pioneer is selected through the first-time path (§11.7.1): the new candidate pays the 50-token fee again, but on selection **inherits whatever the Game Points Wallet holds** as their starting pool. |
| Proposal chat | From submission until the season locks at funding settlement, every candidacy carries a **private chat with VGC Admin** (contract-application-chat pattern). The candidacy remains editable through this discussion phase; the lock at funding settlement closes both editing and the negotiation. |

#### 11.7.3 Season Timing

Start and end are a full **date and time**, not a date alone (owner QoL —
same precision as marketplace pass validity). A season runs at most the span
stated on the locked candidacy; at its end date-time it becomes `ended`
automatically (lazy, on read) and no new event entries are accepted. The
funding settlement moment is also the **lock**: season name, description,
dates, budget, events and their reward rules are frozen from then on.

### 11.8 Mid-Season Pioneer Departure

If a Pioneer leaves or becomes unable to continue during an active season:

| Scenario | Rule |
| --- | --- |
| Committee member willing to take over | VGC Admin designates a willing committee member (Manager or Treasurer) as acting Pioneer. Season continues. All existing marketplace items and their agreed revenue splits remain unchanged for the remainder of the season. The original Pioneer forfeits all season-related marketplace revenue and rewards regardless of reason for departure. |
| Acting Pioneer completes the season | All season-end benefits (deposit return via Deposit Return item if applicable, 26% reward if target met, marketplace payout) accrue to the acting Pioneer and revised committee structure — not to the original Pioneer. |
| Season has Secure Funding and is terminated | If no committee member is willing and VGC Admin terminates the season, the original Pioneer's deposit is forfeited to VGC Admin. VGC Admin may compensate participants at sole discretion. |
| Season has Secure Funding and is completed by acting Pioneer | The Deposit Return item is purchased by VGC Admin at season end (deposit returned to the original Pioneer's VGC Token Wallet as it was their own money deposited). However, the original Pioneer receives no marketplace revenue and no 26% reward. |
| Season has Independent Funding | Original Pioneer forfeits all marketplace revenue for the remainder of the season to VGC Admin. |

### 11.9 Season Committee Roles

| Role | Responsibility |
| --- | --- |
| Pioneer | Proposing, managing events, overall season leadership |
| Manager | Handling queries, issues and participant problem solving |
| Treasurer | Managing all VGC Points funding for the season |

### 11.10 Season

- Duration: 2 to 4 months
- A season is a collection of events
- Pioneer sets rules and rewarding rules for each event at the time of candidacy submission
- All season data and results are archived at season end — viewable but not modifiable

### 11.11 VGC Points Distribution Records

For the 80% distribution target to be auditable, the Pioneer must formally record each reward given to participants. A Distribution Record captures:

| Field | Detail |
| --- | --- |
| Amount of VGC Points | The number of VGC Points being awarded |
| Member | The recipient member (Member ID and name) |
| Event Reference | The specific event for which this reward is being given |

The actual transfer of VGC Points happens via the member-to-member transfer mechanism. However, only transfers that have a corresponding Distribution Record with a valid event reference count toward the 80% distribution target.

**Example:** Pioneer has a budget of 1,000 VGC Points. An event awards 10 Points to every member who submits a screenshot of their in-game character. 50 members submit. Pioneer creates 50 Distribution Records (10 Points each, with the event reference) and transfers the Points. Total counted: 50 × 10 = 500 Points. Distribution rate: 500 / 1,000 × 100 = 50%. During the season the Pioneer also transfers 300 Points to a member for an activity outside event rules — no Distribution Record with an event reference is created for this transfer. Those 300 Points are not counted. Final rate remains 50%, below the 80% threshold, so the 26% reward is not paid.

VGC Admin verifies the distribution rate at season end by reviewing the Pioneer's Distribution Records against their outbound transfer ledger.

### 11.12 Season Page and Event Page

#### 11.12.1 Season Page

| Element | Detail |
| --- | --- |
| Season Name | Name of the season |
| Season Image | Visual identity |
| Pioneer Preface | Welcome message and vision |
| VGC Points Budget | Total Points committed for distribution |
| Funding Model Type | Independent or Secure |
| List of Events | All events — each clickable to its Event Page |
| Committee Members | Name, image and role of each member |

#### 11.12.2 Event Page

| Element | Detail |
| --- | --- |
| Event Name | Name of the event |
| Event Image | Visual for the event |
| Event Rules | Full rules and rewarding rules set by Pioneer |
| Participant Submission Form | All fields defined at setup |
| Processed Results | Scorecard-style presentation coordinated by VGC Admin and Pioneer — rankings, top performers, breakdowns |

### 11.13 Funding Models

> **Rewritten 2026-09-22 (owner design, SRS 2.30).** Both models now fund a
> **Game Points Wallet** — one wallet per game, persisting across seasons.
> It is operable only by the game's current pioneer, only while a season is
> live (frozen otherwise), and every debit from it is a rule-governed
> distribution (§11.15). In the PTS formula the game wallet's points count on
> the **member side**, exactly as contract escrow does.

#### 11.13.1 Independent Funding

| Aspect | Rule |
| --- | --- |
| Source of points | The pioneer's own VGC Points: the full stated budget is held in escrow from VGC Admin's confirmation of the candidacy, moves to the Game Points Wallet the moment the candidate becomes the pioneer, and is refunded the moment another candidate does (SRS 2.37). |
| Participation ticket | Proposed by the **pioneer** as a marketplace item linked to the season — RG-blog-ticket pattern: members must hold it to enter the season's events. Revenue escrows until season settlement, then splits **VGC Admin / pioneer per the share the pioneer proposed and VGC Admin confirmed** — 90% pioneer / 10% VGC Admin by default (§11.13.4). |
| Leftover points | After the season ends and before it is marked settled, the pioneer may withdraw any amount of the points remaining in the Game Points Wallet, up to its full balance (including any pool inherited from earlier seasons — owner decision 2026-09-27). After settlement the remainder stays in the game's pool. |
| 26% reward | Not applicable. |

#### 11.13.2 Secure Funding

The pioneer risks tokens instead of spending points; the platform creates the
points and the pioneer earns a reward for distributing them well.

| Aspect | Rule |
| --- | --- |
| Stake | Tokens equivalent to **2× the stated points budget**, computed at the **live PTS rate at the funding-settlement moment**, gross of the standard 2.5% PTS tax — i.e. `tokens = (2 × budget ÷ R_user) ÷ 0.975`. Same arithmetic as a member Tokens→Points conversion; the differences are that the points land in the Game Points Wallet, and both legs sit in escrow rather than circulation. |
| Token escrow | The full staked amount is debited from the pioneer's token wallet into escrow for the whole season and is counted as the **member's** in the PTS formula throughout. Returned **in full** when the season is marked settled. |
| Points credited | 2× the budget is credited to the Game Points Wallet at the same moment. **Half (= the budget) is immediately sub-escrowed**; the other half is the distributable budget for the season's events. |
| Worked example (owner, 2026-09-22) | Budget 4,000 pts at R_user = 800 pts/token: stake ≈ (8,000 ÷ 800) ÷ 0.975 ≈ 10.26 tokens escrowed; 8,000 points credited to the game wallet — 4,000 distributable, 4,000 escrowed. |
| Participation ticket | Proposed by **VGC Admin**; 100% of ticket revenue to VGC Admin, nothing to the pioneer. |
| The 80% datum | 80% of the **game wallet's balance when the season opens** (the distributable half plus any inherited pool; owner decision 2026-09-27) — in the example with no inherited pool, 3,200 points — measured from the season ledger's rule-governed distributions (§11.15), never self-reported. |
| Reward if datum met | **26% of the actual amount distributed**, paid to the pioneer out of the points escrow when the season is marked settled. (Max possible: 26% of the full budget.) |
| Reward if datum missed | Nothing from escrow to the pioneer. |
| Escrow remainder | Whatever the points escrow holds after any reward — and any undistributed balance of the distributable half — stays in the Game Points Wallet as the **game's point pool**, available to the game's next pioneer. |

The former mechanism — a Secure Funding Deposit marketplace item, Admin
performing the conversion and keeping 50% of the points, an auto-generated
Deposit Return item, and the 26% split across Pioneer/Manager/Treasurer —
is retired in full.

#### 11.13.3 Escrow Summary (both models + candidacy fees)

Every escrow in this section follows one rule: **while held, it counts as the
paying member's in the PTS formula** (the same treatment as contract points
escrow, §4.1), and it resolves only at an explicit decision point:

| Escrow | Created at | Resolves |
| --- | --- | --- |
| 50-token new-game fee | Candidacy submission | Selection → credited to VGC Admin; decline → refunded |
| 10-token election deposit | Candidacy submission | ≥3 votes at election close → refunded; else → credited to VGC Admin |
| Secure token stake | Funding settlement | Season settled → returned in full to pioneer |
| Secure points escrow (the budget-sized half) | Funding settlement | Season settled → up to 26%-of-distributed to pioneer, remainder to the game's point pool |
| Ticket revenue (Independent) | Each ticket sale | Season settlement → split Admin/pioneer per agreed terms |

#### 11.13.4 Season Participation Tickets

> **Added 2026-09-25 (owner, SRS 2.31).**

| Aspect | Rule |
| --- | --- |
| Season ticket | Exactly one per season, mandatory. Admits the holder to **every** event of the season. |
| Event tickets | Optional, **up to 4 per event**. Each admits to that event only. |
| Who defines them | Independent: the pioneer, on the candidacy, together with their **% share of ticket revenue**. Secure: VGC Admin, on the candidacy; 100% of revenue is Admin's. |
| Ticket fields | Name, description, price (VGC Tokens), stock, image, up to 8 buyer-information fields. |
| Confirmation | After the proposal chat, VGC Admin **confirms** the candidacy. Confirmation locks every field — season details, events, tickets and the revenue share. Funding is refused until confirmed. Admin may reopen an unfunded proposal; it must be confirmed again. For an election, candidacies are confirmed before voting so the winner's 12-hour funding window is not spent waiting on Admin. |
| Listing | Created by the system at funding as marketplace listings managed like Revenue Generator blog tickets: one per member, access granted (order settled) at purchase, not purchasable through the cart, not editable or deletable by members. |
| Sale window | On sale only from the season's start date-time to its end date-time. The season starts (events open) and ends (events close, tickets delist) automatically, evaluated lazily on read. |
| Entry rule | Entering an event requires holding the season ticket or one of that event's tickets. Seasons funded before tickets existed are exempt. |
| Money | Every sale credits the **VGC Admin token wallet** at once, so it counts Admin-side in the PTS formula. Independent: this is an escrow — nothing reaches the pioneer until settlement. |
| Settlement | When the season has ended, VGC Admin **marks it settled** (one-shot): Independent — the pioneer's confirmed share of all ticket revenue moves Admin → pioneer; Secure — the token stake is returned in full. The 26% reward and game point pool steps of §11.13.2 are not yet part of settlement. |

### 11.14 Community Game Page Structure

#### 11.14.1 Community Games List Page

Each game shown with Game Logo and Game Name.

#### 11.14.2 Individual Game Page

| Element | Detail |
| --- | --- |
| Game Logo | Official logo |
| Game Name | Official name |
| Game Genre | Genre |
| Game Preface | Written by Pioneer |
| Link to Seasons | Navigates to Seasons area |
| Link to Election | Navigates to Election area |
| List of Members | All members associated with this game |

#### 11.14.3 Seasons Area

| Section | Element | Detail |
| --- | --- | --- |
| Active Season | Season Image, Name, Status | Live |
| Ended Seasons | Season Image, Name, Status | Ended |

#### 11.14.4 Season Page

As per §11.12.1.

#### 11.14.5 Event Page

As per §11.12.2.

#### 11.14.6 Election Window

| Element | Detail |
| --- | --- |
| Voting Rights Ticket | Link to purchase the voting rights ticket from VGC Marketplace. All voters must purchase this ticket regardless of group membership. |
| Past Election Results | Results of all previous elections |
| Candidates List | All registered candidates with Season Image, Season Name, Season Preface, VGC Points Budget, and Funding Model Type |
| Voting (when live) | When voting is open, member casts vote to a candidate |

### 11.15 Point Distribution Framework — Declared Rules, Enforced Ledger

> **Added 2026-09-22 (SRS 2.30; owner approved the proposed design).** The
> principle: the pioneer declares the distribution rules **before** the season
> is approved, and the server refuses any distribution that does not match
> them — fairness by construction, not by trust.

| Element | Rule |
| --- | --- |
| Structured reward rules | Each event on the candidacy declares an **allocation cap** (its slice of the season budget; the sum of caps must not exceed the budget) and one or more reward components: a **placement table** (1st: X pts, 2nd: Y, 3rd: Z, …), a **participation reward** (flat points per accepted entry, with an entry cap), **judged awards** (named prizes with fixed amounts), and **proof-of-work tasks** (owner decision 2026-09-27, alongside the others): a fixed payment per approved proof, with a limit on paid proofs and on proofs per member; a member submits a description and/or up to 4 photos and the pioneer or VGC Admin approves (paying automatically) or rejects with a reason. Locked with the season when VGC Admin confirms the proposal. |
| Rules are the promise | The reward rules are visible to participants on the event page before they enter. |
| Distributions only through rules | The pioneer distributes from the Game Points Wallet by selecting an event + a submission + a rule component — never a free-typed amount. The server validates: season live (or within the post-end settlement grace), component not already awarded for that rank/entry, event cap not exceeded, recipient actually submitted to that event. |
| Ledger as audit trail | Every award writes a season-ledger row naming the event, the rule component and the recipient. The season page's public Ledger tab is the fairness record. |
| Timeliness by deadline | Each event's rules include a **distribution deadline** (days after the event closes). Enforced lazily on read: past the deadline the distribute action for that event is withdrawn from the pioneer and the event is flagged for VGC Admin intervention — which also protects the pioneer's own 80% target from one forgotten event. |
| The 80% test computes itself | Distributed-to-participants ÷ distributable budget, computed live from the ledger and shown on the season page to both pioneer and Admin. Never self-reported. |

---

## 12. Education Sector

**Intent —** Teaching is a first-class economic activity in the VGC ecosystem. Any member can propose a course ticket for VGC Admin to list. Students purchase tickets, attend sessions verified by QR check-in with Teacher manual verification, and rate their experience after each session.

### 12.1 Teacher

Any logged-in member can become a Teacher by proposing a course ticket to VGC Admin for listing on the VGC Marketplace. No interview, appointment, or permission fee is required. A Teacher and a Student are not mutually exclusive.

### 12.2 Course Ticket — Proposal Fields

| Field | Type | Notes |
| --- | --- | --- |
| Course Name | Text | Name of the course |
| Description | Rich Text | Topics, learning outcomes, prerequisites — see the implementation note in §11.3.3 |
| Course Image(s) | File Upload | One or more images |
| Price per Student | Number | In VGC Tokens |
| Total Seats | Number | Maximum students who can purchase |
| Sessions | Repeating block | For each session: Date (required), Start Time (required), End Time (required), Venue or Platform |
| Buyer Information Fields | Repeating block | Up to 8 custom fields — each with Label and Input Type |

### 12.3 Listing and Revenue Split

| Aspect | Rule |
| --- | --- |
| Review | VGC Admin reviews the proposal and lists if approved |
| Revenue split | Agreed on a case-by-case basis at listing. No minimum or maximum defined — entirely at VGC Admin's discretion. Default is 90% to Teacher, 10% to VGC Admin. Fixed at listing and cannot be changed after. |
| Payout eligibility | All sessions under that ticket must be Completed before Teacher can request payout |
| Payout request | Teacher initiates from Teacher Dashboard once all sessions are Completed |
| Payout processing | VGC Admin credits VGC Tokens to Teacher's wallet per agreed split |

### 12.4 Ticket Visibility Rules

| Ticket Type | Visibility Rule |
| --- | --- |
| Single-session ticket | Automatically hidden from marketplace after session's date and time passes |
| Multi-session ticket | Automatically hidden after the last session's date and time passes |

### 12.5 Session Amendments After Listing

After listing, the Teacher may propose amendments (rescheduling sessions or adding new sessions) by submitting a request to VGC Admin.

| Aspect | Rule |
| --- | --- |
| Standard review | VGC Admin must process amendment requests within 48 hours of submission. |
| Urgent amendments | If the amendment request is submitted within 48 hours of the session's scheduled start time, it is flagged as Urgent. Admin must process within 6 hours. If Admin fails to process an Urgent amendment in time, it is auto-approved. |
| On approval | Session dates and times updated. Ticket visibility window updates automatically. If the ticket was previously auto-hidden because the original session date had passed, it is made visible again on the marketplace for the period between the amendment approval date and the new session date. Ticket price and revenue split cannot be changed. |

### 12.6 QR Check-In and Teacher Manual Verification

Every session uses a QR check-in system followed by Teacher manual verification. Payment and attendance are tracked separately.

#### 12.6.1 Session and Enrollment Statuses

**Session statuses:**

| Status | Description |
| --- | --- |
| Scheduled | Session date is in the future. Ticket visible and purchasable. |
| Live | Teacher has started the session from their dashboard. Check-in is open. |
| Completed | Teacher has ended the session. Attendance finalised. Ratings unlock. |

**Enrollment statuses (per student per session):**

| Status | Description |
| --- | --- |
| Purchased | Student has bought the ticket. Not yet checked in. |
| Checked-in | Student's QR code has been scanned and validated by the system. Awaiting Teacher manual verification. |
| Verified | Teacher has manually marked the student as present. Attendance recorded. |

**Session auto-end rule:** If a session remains in Live status for more than 4 hours past its scheduled end time, the system automatically marks it as Completed. The Teacher is notified. Any students still in Checked-in status at that point are automatically promoted to Verified status — the Teacher had sufficient opportunity to manually verify during the session window. Invalid and duplicate scan log entries are not affected.

#### 12.6.2 In-Person Session Attendance Flow

| Step | Actor | Action |
| --- | --- | --- |
| 1 | Teacher | Starts the session from Teacher Dashboard. Session status changes to Live. |
| 2 | Student | Opens purchased ticket on their device. A unique encrypted QR code is displayed. |
| 3 | Teacher | Opens attendance scanner on their device. Scans the student's QR code. |
| 4 | System | Validates: ticket authenticity, payment status, correct session match, and duplicate scan prevention. Rejects if any check fails. |
| 5 | System | On successful validation: enrollment status moves to Checked-in. Student's name and details appear in the Checked-in list on Teacher's dashboard. No OTP is generated or sent. |
| 6 | Teacher | Reviews the Checked-in list on dashboard. Manually marks each student as Verified by tapping the Verify button next to their name. |
| 7 | System | Enrollment status set to Verified. Timestamp and verification details recorded. |
| 8 | Teacher | Dashboard shows real-time counts: Purchased, Checked-in, and Verified. Invalid and duplicate scan attempts are flagged separately. |

#### 12.6.3 Online Session Attendance Flow

| Step | Actor | Action |
| --- | --- | --- |
| 1 | Teacher | Starts the session from Teacher Dashboard. Session status changes to Live. Meeting link becomes active. |
| 2 | Student | Attempts to join the session via the VGC platform. |
| 3 | System | Validates ticket authenticity and payment status before granting access. |
| 4 | System | On successful validation: student is granted entry to the meeting link. Enrollment status is automatically set to Verified (online join confirmation is sufficient for attendance). |

#### 12.6.4 Fraud Prevention

| Mechanism | Detail |
| --- | --- |
| Unique QR per enrollment | Each QR code is tied to a specific student and specific ticket. Cannot be used by another member. |
| Duplicate scan blocking | A QR code already scanned for a session cannot be scanned again. |
| Invalid ticket rejection | Unpaid, cancelled, or wrong-session tickets are rejected immediately at scan. |
| Teacher manual gate | For in-person sessions, a scanned QR alone is not sufficient — the Teacher must manually verify each student from their dashboard. |

### 12.7 Post-Session Ratings

After each session is marked Completed, ratings unlock for both students and Teacher.

#### 12.7.1 Student Rating of Teacher

| Aspect | Rule |
| --- | --- |
| Who can rate | Any student with a Verified enrollment for that session |
| Format | 1–5 star rating with a written testimony |
| VGC Points | Auto-credited immediately upon submission via Constitutional Provision |
| Visibility | On Teacher's public profile and on the course ticket listing page |

#### 12.7.2 Teacher Rating of Students

| Aspect | Rule |
| --- | --- |
| Who rates | The Teacher, rating each student individually |
| Format | 1–5 star rating per student |
| VGC Points | Auto-credited to the Teacher immediately upon each student rating submitted, via Constitutional Provision |
| Visibility | On the rated student's public profile |

### 12.8 Payout

| Aspect | Rule |
| --- | --- |
| Eligibility trigger | All sessions under the ticket must have status Completed |
| Cancelled session | If a session is cancelled by the Teacher, it is marked Cancelled and excluded from payout calculations. Buyers receive a proportional VGC Token refund for that cancelled session. |
| Zero-attendance session | If a session reaches its scheduled date with zero Verified attendees, it is auto-marked Completed (no-show session) and does not block payout. |
| Request | Teacher initiates payout request from Teacher Dashboard |
| Amount | Per agreed revenue split applied to total ticket sales |
| Processing | VGC Admin reviews and credits VGC Tokens to Teacher's VGC Token Wallet |

### 12.9 Teacher Dashboard

| Dashboard Element | Detail |
| --- | --- |
| My Tickets | All listed course tickets with current status |
| Session Controls | Start session (→ Live); End session (→ Completed) |
| Attendance View | Real-time per-session counts: Purchased, Checked-in, Verified. Flagged log of invalid and duplicate scans. |
| Attendance Scanner | QR code scanning interface for in-person sessions |
| Manual Verification Panel | List of Checked-in students with Verify button for each (in-person sessions) |
| Ratings Received | All star ratings and student testimonies |
| Student Ratings Given | Record of all ratings Teacher has given |
| Payout Status | Per ticket: total sales, revenue split, payout request status, payout confirmation |

### 12.10 Notifications

| Event | Notified Parties |
| --- | --- |
| Course ticket listed | Teacher |
| Course ticket purchased | Teacher and VGC Admin |
| Session started (Live) | All students enrolled on that ticket |
| Attendance Verified | Student (confirmation) |
| Session Completed | All Verified students (ratings unlocked) and Teacher (ratings unlocked) |
| Student submits rating and testimony | Teacher |
| Teacher submits rating for a student | Rated student |
| All sessions Completed — payout available | Teacher |
| Payout processed | Teacher |
| Session amendment approved | Teacher |

---

## 13. Financial Sector

**Intent —** Formalise the inflow of real-world INR through four well-defined heads — Donation, Grant, Sponsorship, Investment — each with its own refundability, recognition and return rules.

### 13.1 INR Acceptance — 4 Heads

VGC accepts INR under four heads from members and non-members alike. All payments are made via UPI to the single authorised VGC UPI ID or in cash to VGC Admin. A declaration form must be submitted after every payment. Verified inflows are split between the operational INR Receipt Ledger and the VGC Reserve per §4.6.

| Head | Who Can Give | Refundable | Key Feature |
| --- | --- | --- | --- |
| Donation | Anyone — member or non-member | Never | Donor name and amount published on Donor Page. Identity is always recorded and published; no anonymous option. |
| Grant | Anyone — member or non-member | Never | Giver states reason or cause. Reason is private between giver and Admin. Giver identity recorded and published on Donor Page. |
| Sponsorship | Any person or company | Yes (full or partial) | Sponsor states conditions. Requires UPI ID for refunds. Listed on Sponsor Page if conditions met. |
| Investment | Anyone | No (returns guaranteed) | Fixed return. Option A: 10% p.a., lump sum. Option B: 8% p.a., quarterly interest. |

### 13.2 Investment Options

*Closed to members 2026-12-20 (2.214). The options below are kept for the record and for any investment already made. Nothing in the app offers them, and the server refuses a new one.*

| Option | Rate | Duration | Payment Structure |
| --- | --- | --- | --- |
| Option A | 10% per annum | 1 full year | Single payout at year end: Principal + Interest |
| Option B | 8% per annum | 1 full year | 4 payments: Q1 interest, Q2 interest, Q3 interest, Q4 Principal + Interest |

#### 13.2.1 Investment Payout Default

If VGC Admin is unable to make a payout on the agreed date, the obligation does not lapse.

| Scenario | Rule |
| --- | --- |
| Payout missed | Payout becomes overdue. Interest continues to accrue at the contracted rate on the original principal only (not compounding on missed payments). |
| Option B partial payment missed | The missed payment is tracked as an additional obligation. Interest accrues only on the original principal. All outstanding amounts (principal + accrued and missed interest) must be settled before the investment is marked Settled. No automatic write-off. |
| Overdue request mechanism | If a payout is overdue by more than 30 days, the investor may submit a formal Overdue Payout Request via the platform. VGC Admin must provide a written response within 7 days with an updated payout commitment date. |
| Transparency | All overdue investments are flagged in the Admin Panel Financial Management module. VGC Admin must publicly disclose the count of overdue investments (not amounts or names) on the platform's public transparency page. |
| Settlement | VGC Admin manually marks investment as Settled once full principal + all accrued interest is paid. Member's INR Receipt Ledger is credited. |

### 13.3 Sponsorship Recognition

Upon successful completion of a sponsorship deal VGC provides the following recognition:

- Sponsor Badge visible on their VGC profile if they are a member
- Listed on dedicated Sponsor Page with deal details
- Formal ecosystem-wide announcement acknowledging the sponsor
- Name or logo displayed in the funded sector permanently
- Partial deal sponsors listed with partial completion noted

### 13.4 Sponsorship Lifecycle and Settlement

The sponsor is the Giver and VGC Admin the Taker — the contract analogy, without the contract machinery.

| Stage | Rule |
| --- | --- |
| Creation | Verifying a Sponsorship declaration auto-creates the sponsorship record in `active` status. The declared INR is held in a **per-sponsorship escrow figure** (§4.11) — it credits **neither** the PTS Pool nor the Spendable Pool, and does not count in the PTS exchange-rate formula (§4.1's `D`) until the sponsorship is settled. |
| Communication | A private 1-to-1 chat between the sponsor and VGC Admin carries the deal — clarifications, evidence of conditions being met, negotiation. Text and image attachments. There is no conditions-met percentage; the chat is the record. |
| Sponsor levers | None. The sponsor cannot cancel, request a refund, or open a dispute. VGC Admin is the sole decision-maker on the sponsorship's outcome. |
| Fulfilment, while `active` | **Added 2026-09-21.** Any Platform Outflow VGC Admin logs to fulfil the sponsorship's terms is deducted from **that sponsorship's own escrow figure** — not from either pool. This may happen any number of times, across the life of the sponsorship, before settlement. |
| Settlement | VGC Admin alone marks the sponsorship settled, recording an optional **returned amount** with its UPI transaction reference and a settlement note. Any return is sent from the Admin's own UPI **outside the platform** and is likewise deducted from the escrow figure (§4.11), keeping it mirroring real cash. `remainder = escrow − fulfilment expenses − returned amount`. If `remainder ≥ 0`, it is credited **100% to the PTS Pool** and starts counting in the exchange rate. If `remainder < 0` — fulfilment plus the return exceeded what was collected — the shortfall is debited from the **Spendable Pool** and the system auto-writes the corresponding Platform Outflow entry; nothing is drawn from the PTS Pool for a sponsorship shortfall. |
| After settlement | The chat locks read-only as the permanent record of what was agreed. Each side may rate the other **once — one shot, final** — with 1–5 stars and an optional written response. Ratings are public and appear on member profiles alongside contract ratings. |

### 13.5 Post-Verification Actions

| Transaction Type | Immediate Action After VGC Admin Verification |
| --- | --- |
| Member buys VGC Tokens | Member's VGC Token Wallet credited immediately; INR credited 100% to the PTS Pool (§3.7.1) |
| Donation | Donor name and amount published on Donor Page; INR split 50% PTS Pool / 50% Spendable Pool (§3.7.1) |
| Grant | Giver name and amount published on Donor Page (reason stays private); INR split 70% PTS Pool / 30% Spendable Pool (§3.7.1) |
| Sponsorship | Sponsorship record auto-created in escrow (§13.4); sponsor ↔ Admin chat opens; UPI ID noted for any settlement return; **no pool credited yet** |
| Investment | Calculations completed, investment recorded, payout schedule created; INR split 10% PTS Pool / 90% Spendable Pool (§3.7.1) |

---

## 14. Contract

**Intent —** Members frequently need to hire each other for one-off work. A **Contract Opportunity** is an advertisement; the things that actually bind are the **Detailed Proposals** made against it. One Opportunity can carry many proposals, each with its own price, its own deadline, its own escrow and its own settlement, because a Giver often needs several people for one piece of work and has no reason to make them share a fate.

Revised 2026-08-16 against `VGC_Contract_Feature_SRS_v1.0`. The change is the **two-stage flow**: applying is now an expression of interest that carries no terms, and a Candidate may not write a Detailed Proposal until the Giver asks for one. Before 2026-08-12 there were two contract types — VGC Administrated (escrowed) and Non-VGC (trust-based) — and a contract could have exactly one Taker. Both are gone: every contract is escrowed, and an Opportunity may have any number of accepted proposals running at once.

### 14.1 The Two Stages

| Stage | What it is |
| --- | --- |
| **Opportunity** | A Giver advertises a requirement and attracts Candidates. It is not a contract, it holds no money, and its budget is guidance only. |
| **Contract** | Created when the Giver accepts a Detailed Proposal. One Giver, one Taker, one set of locked terms, one escrow. |

A single Opportunity may therefore produce several independent Contracts. Completing, disputing, settling or rating one of them has no effect on any other.

### 14.2 The Flow

| # | Step |
| --- | --- |
| 1 | **Giver creates an Opportunity.** Title, requirements, guidance budget, application closing date, requested completion date. It may be saved as a **draft** first — invisible to Candidates, and refusing applications, until published. |
| 2 | **Candidates apply** — "I'm Interested". Experience, qualifications, why they suit the work. **No price, no dates, no terms, and no points move.** |
| 3 | **Chat opens** between Giver and Candidate as soon as the application exists. |
| 4 | **Giver requests a Detailed Proposal** from the Candidates they want one from, either from the application or from the chat. This commits nothing, and may be sent to as many Candidates as the Giver likes. |
| 5 | **Candidate submits a Detailed Proposal:** scope, price in VGC Points, start and completion dates. They may keep revising it. |
| 6 | **Giver accepts, requests changes, or declines.** Requesting changes must say what to change, and returns the proposal to the Candidate to revise and resubmit; there is no limit on the rounds. |
| 7 | **Acceptance activates a Contract.** The proposal's points move from the Giver into escrow and **every field on the proposal freezes** — no alteration by anyone, ever again. The Opportunity stays open unless the Giver closes it, and other proposals may also be accepted. |
| 8 | **Taker submits the completed work** with a statement of what was done, deliverables, and any supporting evidence. |
| 9 | **Giver settles**, either as *completed* or by *asking VGC to intervene*. VGC charges 5% of escrow for its time and investigation. |
| 10 | **Completed** → the escrow is credited to the Taker's VGC Points wallet in full. VGC takes nothing. |
| 11 | **Intervention** → VGC Admin reads the locked proposal, its revision history, the completion submission and the chat, and can message both parties privately. The outcome is theirs alone: the Taker is awarded between 0 and **95%** of escrow, VGC retains 5%, and the remainder returns to the Giver. There are no further penalties on either member. |
| 12 | **Both parties rate and comment** once the contract is settled. |

### 14.3 Why the Giver Must Ask First

A Candidate cannot produce a Detailed Proposal by applying. This is a functional requirement, not a UI convention:

- A Giver advertising work should not receive priced, dated offers from strangers before a word has been exchanged.
- The request is per Candidate. Asking one does not exclude the others, and asking is not a commitment to accept.
- A proposal written after a conversation is a proposal about the work that is actually wanted.

The gate was briefly removed on 2026-08-12, when applying required the full proposal up front, and reinstated on 2026-08-16.

### 14.4 The Opportunity

| Field | Notes |
| --- | --- |
| Title | Required |
| Requirements | Required, rich text |
| Sector / category | Required |
| Guidance budget (VGC Points) | Required, positive. **Indicative only** — it never moves money, never becomes the Contract Value, and never creates escrow. |
| Application closing date | Last day applications may arrive |
| Requested completion date | Guidance for proposals |
| Conditions | Optional. Guidance, never a payment gate. |
| Private notes | Optional, not shown to Candidates |

An Opportunity may be edited by its Giver **only while it is listed and nothing has been accepted against it**. Once any proposal is accepted, Candidates have committed against the wording as it stood, so the listing freezes with them. The guidance budget is never editable.

Opportunity status answers exactly one question — is this taking applications?

| Status | Meaning |
| --- | --- |
| `draft` | Written but not published. Visible to its Giver and to VGC Admin only, and clearly marked as unpublished. |
| `listed` | Accepting applications |
| `delisted` | The Giver stopped new applications by hand |
| `expired` | The application closing date passed. Applied on read, since the platform has no scheduled tasks (§1.4.1). |
| `cancelled` | The Giver withdrew the listing |

**None of these terminate a Contract.** Closing or expiring an Opportunity stops new applications and does nothing else: accepted proposals run to their own settlement, and undecided ones stay decidable.

### 14.5 The Proposal Lifecycle

| Status | Meaning |
| --- | --- |
| `interest` | Applied. Nothing held, no terms, chat open |
| `proposal_requested` | The Giver has asked this Candidate for a Detailed Proposal |
| `proposed` | Submitted or resubmitted; awaiting the Giver's decision |
| `changes_requested` | Sent back with a note saying what to change |
| `assigned` | Accepted. Escrow taken, every field frozen |
| `under_review` | The Taker says the work is done |
| `vgc_review` | The Giver asked VGC to decide the payout |
| `settled` | Escrow disbursed; ratings open |
| `rejected` | The Giver declined it |
| `withdrawn` | The Candidate pulled out |

One application per Candidate per Opportunity. A Candidate may withdraw at any point before acceptance; after acceptance the points are escrowed and the routes are completion or intervention.

Every version of a Detailed Proposal is retained, along with the change request each one answers. The version current at acceptance is the contractual one.

### 14.6 Money

| Event | Movement |
| --- | --- |
| Creating an Opportunity | None |
| Applying | None |
| Requesting or submitting a proposal | None |
| **Acceptance** | Proposal price debited from the Giver, credited to escrow (Admin VGC Points wallet) |
| **Settled as completed** | Full escrow credited to the Taker. VGC takes nothing. |
| **Settled by VGC after intervention** | Taker gets 0–95% of escrow at Admin's discretion; VGC retains 5%; the Giver receives the remainder |

There is **no listing fee**. A contract that settles cleanly costs the Giver exactly the proposal amount. The only fee VGC charges is the 5% for an intervention, and it comes out of escrow rather than out of the Giver on top of it — which is precisely why the Taker's ceiling is 95%.

Escrowed points count toward `P_member` and away from `P_admin` in the Point Token Scheme formula (§4.1): they sit in the Admin wallet but belong to the Giver until settlement.

### 14.7 Completion

The Taker's submission carries a statement of what was completed, and may carry deliverables, links and image evidence. It is what the Giver decides on, and what VGC reads if asked to intervene — a submission is required, not a bare status change.

A passed completion date does not block submission. The points are already escrowed by then, so refusing late work saves the Giver nothing and strands the escrow; the Giver decides what late work is worth at step 9.

### 14.8 Cancellation

A Giver may cancel an Opportunity while it is `draft`, `listed`, `delisted` or `expired` **and nothing has been accepted against it**. Undecided applications are closed and their Candidates notified; nothing was ever held for them, so nothing is refunded.

Once any proposal is accepted, the Opportunity cannot be cancelled — its points are escrowed and its Taker is working. The Giver's route is to delist, which stops new applications while every accepted proposal runs to its own settlement.

### 14.9 Chat

Two separate channels:

- **Giver ↔ Candidate**, per application, open from the moment they apply and through the work itself. It becomes read-only once the application is settled, rejected, withdrawn, or handed to VGC. **VGC Admin can read it** when deciding a dispute, and can never write into it.
- **Admin ↔ each party**, two private threads, open only while the proposal is in `vgc_review`. Supports image attachments. The Giver cannot see the Taker's thread or vice versa.

### 14.10 Ratings and Reviews

Once a proposal is `settled`, both parties may leave one rating (1–5 stars) and a comment for the other. One rating per party per proposal. Ratings aggregate into the public member reputation page, and are never available before settlement. No VGC Points are paid for submitting a rating.

### 14.11 Audit Trail

Every significant action is recorded with its actor and time: Opportunity created, published, edited, closed, expired and cancelled; application submitted, withdrawn and rejected; proposal requested, submitted, resubmitted and changes requested; proposal accepted; escrow funded and released; completion submitted; intervention requested; the Admin decision; and ratings. The trail exists for dispute resolution, and is separate from the Admin's own audit log.

### 14.12 What This Deliberately Does Not Do

Recorded so that a later reader does not "fix" a decision:

- **There is no separate Contract record.** `VGC_Contract_Feature_SRS_v1.0` §42 recommends fourteen entities; §42 also states that the schema belongs to the implementation phase. An accepted proposal *is* the contract: it holds the locked terms, the escrow, the completion submission and the settlement. Proposal versions, completion submissions and the audit trail — the parts of that split that carry behaviour — are their own records. A future requirement for a Contract that outlives the proposal which created it, such as reassignment to a different Taker, is the trigger to revisit this.
- **Dispute outcomes are not binary.** v1.0 §28 frames the decision as *Taker Wins* / *Giver Wins*. The implementation awards any figure between 0 and 95% of escrow, which is a superset; the admin panel offers the two named outcomes as presets.
- **Application and proposal fields are not individually structured.** v1.0 §7 and §14 enumerate roughly twenty fields between them. Only the proposed start date carries behaviour and it is stored; the rest are prompts above a rich-text field, because a locked contractual document is better served by one preserved version than by twenty columns that can each drift.

## 15. Admin Panel

**Intent —** All governance, moderation and financial control is concentrated in a single super-admin interface. There is exactly one VGC Admin in the ecosystem.

### 15.1 Admin Panel Modules

| Module | Key Functions |
| --- | --- |
| Member Management | View, edit, suspend members. View member wallets and transaction history. |
| Wallet Management | Credit or debit any wallet. Mint VGC Points via Constitutional or Promotional Provision. |
| Declaration Management | View submitted INR declarations. Verify or reject. |
| Token Surrender Management | View surrender requests with their invoices. Mark as Completed after INR transfer. |
| Marketplace Management | List items, manage categories, manage orders, resolve disputes, process settlements. Update INR-to-Token buy rate and Token-to-INR surrender rate (30-day notice required). |
| Gaming Management | Review and approve or reject proposals. Manage Pioneer invitations, elections and candidacy lists. Manage candidacy deposit returns. Manage seasons, events and participant submissions. Handle mid-season pioneer departures. Purchase Deposit Return items at season end. Manage marketplace items linked to gaming. |
| Education Management | Review and approve course ticket proposals. Approve session amendment requests. Monitor active sessions. Process Teacher payout requests. View all ratings and testimonies. |
| Financial Management | Track investments, manage payout schedules, flag overdue investments, manage donors and sponsors. |
| Point Token Scheme | Monitor live rate and component values. Adjust θ after any transaction with logged reason. View conversion history and rate audit trail. Manage Reserve allocation and Hard Assets registry. |
| VGC Points Awards | Award points via Constitutional or Promotional Provision. Set and manage monthly minting budget. |
| Donor and Sponsor Pages | Publish and manage donor and sponsor recognition records. |
| Reports and Analytics | Financial summaries, wallet balances, ecosystem activity reports. |
| Election Management | Publish candidate lists. Manage election timing. Manage voting rights tickets. Resolve ties by casting deciding vote (logged publicly with rationale). |
| Groups Management | View all groups. Remove posts or members. Delete groups violating platform rules. |
| Blog Management | Review and approve or reject blog submissions. Specify Constitutional Provision points on each review. Approve Revenue Generator ticket proposals. Take down published blogs. Manage Abandoned blogs. |
| Loan Management | View all loan requests with the member's UPI ID, contact details, term, return date and supporting document. Approve (recording actual INR transferred and a transfer reference) or reject (a stated reason is required and is shown to the member). View active Loan IDs, outstanding balances split into principal and interest, charge history and repayment history. Write off loans. Set write-off threshold. Filter by any status. |
| Expense Tracker | Log all outgoing INR payments as Platform Outflow entries. Platform Outflow entries are publicly visible. Personal entries are private. |
| Contract Management | View all contract listings. Monitor Active, Completed, Expired and Cancelled contracts. Verify fulfillment for VGC Administrated contracts. Release or withhold escrowed VGC Points. Manage disputes. Reject listings with non-verifiable conditions. |
| Admin Audit Log | Read-only chronological record of all Admin actions: wallet credits/debits, declaration verifications, contract resolutions, θ adjustments, write-offs, blog approvals, rate changes, election votes. Filterable by date, action type and affected member. Accessible to VGC Admin only. Summary statistics of platform governance actions are visible publicly. |

### 15.2 Admin Account Security

| Requirement | Detail |
| --- | --- |
| Two-Factor Authentication | Admin account requires TOTP-based 2FA (e.g. Google Authenticator). Login from a new device requires an additional email OTP. |
| Recovery | Recovery codes generated at 2FA setup. Stored securely offline by VGC Admin. |
| Failed login lockout | Three consecutive failed login attempts lock the account for 30 minutes. |
| Login event logging | All Admin login events (success and failure) are logged with timestamp, device fingerprint and IP address. Logged in the Admin Audit Log. |
| Backup Admin | VGC Admin may designate one Backup Admin whose credentials are stored securely offline. If no successful Admin login is detected for 72 consecutive hours, the system notifies the Backup Admin and grants them temporary full admin access. All Backup Admin actions are logged separately and flagged for review when primary Admin resumes access. To prevent a false trigger during planned absence, VGC Admin may activate Vacation Mode from the Admin Panel, which pauses the 72-hour inactivity counter and sends the Backup Admin a notification that the primary Admin is deliberately away. Vacation Mode can only be set while logged in and expires at the date Admin specifies. |

---

## 16. Notifications

**Intent —** Every member is kept informed of events that affect them without having to manually check dashboards.

The system sends automated notifications via in-app alerts and email. For full notification details specific to Groups, Blog, Loan to Members and Contract refer to §7.11, §8.10, §9.10 and §14 respectively.

### 16.1 Core Notification Events

| Event | Notified Parties |
| --- | --- |
| New order placed on marketplace | VGC Admin and Proposing Member |
| Order settled | Buyer and Proposing Member |
| Dispute raised | VGC Admin and Proposing Member |
| Dispute resolved | Buyer and Proposing Member |
| VGC Points transfer sent | Sender (confirmation) and Receiver (incoming) |
| INR declaration submitted | VGC Admin |
| INR declaration verified | Submitting Member |
| Token surrender request received | VGC Admin |
| Token surrender request completed | Requesting Member |
| Election announced | All members (voting rights ticket available for purchase) |
| Season started | All registered participants |
| Season ended | Pioneer, Manager, Treasurer and all participants |
| Investment payout due | VGC Admin |
| Session Completed (all sessions on a ticket) | Teacher (payout now available) |
| Contract application received | Contract Giver |
| Contract assigned — Taker selected | Contract Taker (assigned) and other applicants (rejected) |
| Contract marked complete by Taker | Contract Giver |
| Dispute raised on contract | VGC Admin and the other party |
| Contract payment released | Contract Taker |
| Contract Application Deadline passed — no Taker assigned | Contract Giver, and all members who submitted an application for that contract |
| Token buy or surrender rate change announced (30-day notice) | All members (platform-wide) |
| Overdue investment — no response from Admin within 7 days | Escalation alert to Admin |

### 16.2 Notification Channels and Member Preferences

By default every member receives notifications via both in-app alerts and email.

| Channel | Default | Member Control |
| --- | --- | --- |
| In-app alerts | On | Cannot be disabled for transactional events (wallet activity, contract status changes, dispute outcomes, loan approval/repayment/settlement). Can be disabled for engagement events (new group posts, blog comments). |
| Email | On | Can be toggled per category (Marketplace, Gaming, Education, Financial, Groups, Blog, Contract, Loan). Critical security alerts (login from new device, password reset) and financial alerts (wallet debits, declaration verification) cannot be disabled. |
| Quiet hours | Off | Member may specify hours during which in-app push notifications and email are batched. Critical security and financial alerts bypass quiet hours entirely and are delivered immediately regardless of quiet hours settings. |

---

## 17. Non-Functional Requirements

| Requirement | Detail |
| --- | --- |
| Security | All member data encrypted in transit (TLS) and at rest. Passwords hashed using bcrypt or stronger. Role-based access control throughout. Admin account secured with TOTP 2FA (see §15.2). |
| Performance | Wallet balance checks and token debits must execute in real time upon order placement. UI interactions should respond within 300ms on a standard connection. |
| Availability | Platform should target 99% uptime during active seasons and election windows. |
| Scalability | Architecture on XANO and WeWeb must support a growing member base without architectural rewrites. |
| Data Integrity | All financial transactions must be atomic. No partial wallet updates allowed. XANO's transaction guarantees must be verified before development begins. If XANO does not natively support full ACID transactions across multiple tables, a compensating transaction pattern must be designed: write a pending record first, execute the operation, resolve the pending record. If the operation fails midway, the pending record triggers a rollback on the next system check. |
| Audit Trail | Every wallet transaction, marketplace order, points transfer, contract event, Point Token Scheme conversion, θ adjustment and admin action must be permanently logged with timestamp, actor and before/after state. |
| Live Rate Computation | The Point Token Scheme rate is recomputed on a maximum frequency of once per 10 seconds (debounced). Within a 10-second window, multiple triggering events are batched and a single recomputation runs. The last computed rate is cached and served to all member requests within the window. t_idle is still tracked per-minute — the cache refresh does not reset t_idle. **Free-plan implementation:** there is no nightly batch task; L_invest and amortised sponsorship values are computed on demand from elapsed time at each rate computation (see §1.4.1 and §4.7), so the published rate is always current without a scheduled job. The 10-second debounce cache is a row holding the last computed rate plus its timestamp; a request recomputes only if the cache is older than 10 seconds. |
| Mobile Responsiveness | All WeWeb pages must render correctly on mobile devices (responsive layouts down to 360px width). |
| Admin Exclusivity | Actions restricted to VGC Admin only: verify declarations, list items, resolve disputes, write off loans, release contract escrow, approve pioneer proposals, approve blog submissions. |
| Data Protection (DPDP Act 2023) | Platform complies with India's Digital Personal Data Protection Act 2023. Explicit consent collected at sign-up for personal data processing (privacy policy and terms of service shown with mandatory acknowledgement checkbox — consent recorded with timestamp). Upon account closure and archival: personal identifiers (Name, Email, Mobile, DOB, City, State, UPI IDs) are anonymised. Transaction ledger entries are retained in non-reversible anonymised form (one-way hash of Member ID — no reverse lookup). This satisfies both the right to erasure and the audit retention requirement. Data breach notification within 72 hours where applicable. Members can submit a data erasure request at any time from their profile. |
| Search | Platform-wide keyword search across Marketplace items (item name, description, category path), Groups (name and description), and Blog (title, content, tags). Keyword-based with filters by sector and category. Results respect visibility rules (private group posts hidden from non-members, Revenue Generator blogs hidden from non-purchasers). |

---

## 18. Recommended Development Phases

| Phase | Module | Description |
| --- | --- | --- |
| Phase 1 | Member Registration and Login | Registration, unique ID, login, member profile. Under-18 guardian approval flow. Email OTP verification. Device fingerprinting (record device ID and IP; max 3 registrations per device per 24 hours). Rate limiting on OTP requests (max 5 per email per hour). Privacy policy and terms of service shown at registration with mandatory acknowledgement (DPDP Act compliance — consent recorded with timestamp). Data erasure request flow in member profile. |
| Phase 2 | Wallet System | All three wallets, INR Receipt Ledger, Marketplace Escrow Wallet, declaration form, token surrender form, rate update mechanism (admin configurable with 30-day notice). |
| Phase 3 | Admin Panel Basics | Admin login with TOTP 2FA, Backup Admin setup, member management, wallet management, declaration verification, Admin Audit Log. |
| Phase 4 | VGC Points Economy | Minting provisions (Constitutional and Promotional) with Promotional wallet check, monthly minting budget, activity rewards, instant member-to-member transfer, passbook ledger. Standard Activity Table (Appendix A) loaded as version 1.0. |
| Phase 5 | Point Token Scheme | Live rate formula (I, R, A, T_net, P_net, L_invest, θ, t_idle), P_net ≤ 0 guard, 30-day t_idle cap, income split rules, investment liability amortisation, time decay, floor and threshold, public rate dashboard (θ values not displayed), conversion logic, 2.5% tax, admin wallet checks. Bootstrap with initial ₹50,000 seed and Vishal Gorana Constitutional Provision. Testing note: Phase 5 PTS must be tested with simulated T_admin values covering Admin wallet at 0, 100 and 10,000 tokens. Full end-to-end testing (with real marketplace purchases moving T_admin) is a mandatory gate before Phase 6 goes to production. |
| Phase 6 | VGC Marketplace | Category hierarchy, item listing (member-proposed vs Admin-owned), Marketplace Escrow Wallet integration, same-vendor cart checkout, purchase flow, atomic balance check, order management, 14-day proof deadline, 30-day auto-refund, dispute resolution, settlement, Vendor role in member profile. |
| Phase 7 | Gaming Sector | Pioneer Candidacy item, three-set submission, no-edit-after-submission rule, first-time listing approval, universal paid voting (voting rights ticket required for all voters), election timing (15-day registration window, 3-day voting trigger), public Admin tie-breaking vote log, candidate list publishing, pioneer invitation letter, Independent and Secure funding commencement flows, 3-day deposit deadline, 2.5% tax disclosure on Secure Funding conversion, auto-generated Deposit Return item, Distribution Record system (3 fields: amount, member, event), 80% distribution calculation, mid-season departure handling (forfeiture rules), season and event pages, VGC Points distribution, season archival. |
| Phase 8 | Education Sector | Course ticket proposal and listing, session date management, ticket auto-hide, QR code generation (client-side WeWeb JS library), QR scan validation, Checked-in status, Teacher manual verification from dashboard, online session auto-verification on join, session amendment flow with 48-hour / 6-hour SLA, post-session ratings with auto VGC Points credit, cancelled session handling, zero-attendance auto-Completed, Teacher Dashboard, Teacher payout request. |
| Phase 9 | Financial Sector | Donations, grants, sponsorships (partial fulfilment criteria), investments (Option A and B, overdue mechanism, no-compound rule), payout scheduling, donor and sponsor pages, overdue investment public count on transparency page. |
| Phase 10 | Notifications and Reporting | Full notification system with quiet hours (critical alerts bypass), platform-wide notification for rate changes, passbook, admin reports and analytics. |
| Phase 10A | Search | Platform-wide keyword search across Marketplace, Groups and Blog. Sector and category filters. Visibility rules enforced in results. |
| Phase 11 | Groups | Group creation, sector tagging, Public and Private join flows, 24-hour deletion hold, all post types, Group Admin and Co-Admin roles, moderation, comment notifications, removed member appeal mechanism. |
| Phase 12 | Blog | Blog writing, mandatory VGC Admin review flow, VGC Points on review (Constitutional Provision), Revenue Generator blogs via marketplace tickets, grandfathering of prior readers, deletion / abandonment rules, monetisation consent at abandonment. |
| Phase 13 | Loan to Members | Loan request flow with confirmation step and 12-month minimum term, VGC Admin approval recording actual INR disbursed, interest-free window, daily simple interest at 10% p.a. thereafter, member repayment with interest-first allocation, multi-loan tracking and consolidated position, write-off criteria and threshold. |
| Phase 14 | Expense Tracker | Personal expense entry, Entry Type field (Personal / Platform Outflow), 15 categories, payment mode conditional fields, Pending / Settled states with confirmation dialog, spending dashboard, Platform Financial Ledger page (public read-only view of Admin Platform Outflow entries). |
| Phase 15 | Contract | Contract Opportunity with draft/publish and separate Application Closing and Requested Completion dates; expression-of-interest applications; Giver-initiated Request Detailed Proposal; proposal submission, revision and acceptance with full version history; escrow at acceptance only; completion submission with evidence; Giver settlement or VGC intervention at 5% of escrow; per-proposal independence; ratings after settlement; contract audit trail. |

---

## 19. Glossary

| Term | Definition |
| --- | --- |
| VGC Admin | The single super-administrator who governs the entire VGC ecosystem. Holds parallel INR Receipt Ledger, VGC Token and VGC Points wallets at the platform level. |
| Member ID | Unique system-generated identifier assigned to every registered member. Permanent and non-transferable. |
| INR Receipt Ledger | The wallet that records INR movements. For VGC Admin it is the ecosystem's inflow ledger; for members it is a credits-only record of INR received from VGC Admin. Named "Receipt Ledger" to reflect that it records receipts, not a spendable balance. |
| VGC Token Wallet | Wallet holding VGC Tokens. Non-transferable between members. Used for marketplace purchases, loan repayments and Point Token Scheme conversions. |
| VGC Points Wallet | Wallet holding VGC Points. Transferable between members instantly. Used for rewards, contract payments and ecosystem activities. |
| Marketplace Escrow Wallet | A platform-level wallet that holds VGC Tokens from purchases of member-proposed marketplace items until settlement. Counted as part of T_admin in the PTS formula. |
| Point Token Scheme | Feature allowing conversion between VGC Points and VGC Tokens at a dynamic rate computed live from real-time platform state. A 2.5% tax applies on the currency given. Tax applies to all conversions without exception. See §4 for the full formula. |
| VGC Reserve | Funds held by VGC Admin outside the operational ecosystem in FDs, Bonds and money market instruments — appearing as R in the rate formula. |
| Hard Assets (A) | Listed marketplace inventory (at INR equivalent), signed time-bound sponsorship commitments (amortised), and cash equivalents. |
| Investment Liability (L_invest) | Pending obligation tracker for active investments. Grows linearly at 1.1·X / 365 per day per investment, capped at 1.1·X, resets to zero on full settlement. |
| Time Drift (θ, t_idle) | Per-minute drift applied to the equilibrium rate between conversions. Default θ = 0.005%/min. t_idle capped at 43,200 minutes (30 days). Moves rate in favour of VGC Points to discourage stagnation. |
| Equilibrium Rate (r_eq) | The PTS rate computed purely from platform state before time drift: r_eq = (I + R + A − L_invest − 10·T_net) / P_net. |
| Published Rate (r_published) | The rate shown to members: r_published = r_eq × (1 + θ·t_idle), subject to floor (0.0001) and threshold (0.00011). |
| Net Token Position (T_net) | T_member − T_admin (including Marketplace Escrow). A negative T_net is intentional and increases the rate. |
| Net Point Position (P_net) | P_member − P_admin. Contract escrow Points counted in P_member. Must be > 0 for conversions to be enabled. |
| Constitutional Provision | Points minting where VGC Admin awards points to a member while Admin's VGC Points Wallet is credited +30% of the amount awarded. |
| Promotional Provision | Points minting where VGC Admin awards points to a member while Admin's VGC Points Wallet is debited -25% of the amount awarded. Blocked if Admin's wallet would go below zero. |
| Activity Reward | VGC Points awarded for completing predefined platform activities per the Standard Activity Table (Appendix A). |
| Pioneer | Member who leads a gaming season. Becomes Pioneer by purchasing the Pioneer Candidacy item, submitting three sets of information and receiving a formal invitation from VGC Admin. Maximum one active pioneership at a time. |
| Community Game | Any game formally listed by VGC Admin after approving a complete three-set pioneer proposal. |
| Distribution Record | A formal record created by a Pioneer for each VGC Points reward given to a participant. Contains: amount of VGC Points, recipient member, and event reference. Only transfers with a corresponding Distribution Record and valid event reference count toward the 80% distribution target. |
| Pioneer Candidacy Item | Two distinct marketplace items maintained by VGC Admin. (1) New Game Proposal Candidacy — listed once per new game; costs 50 VGC Tokens; non-refundable; unlocks the full three-set submission flow. (2) Election Candidacy — listed by Admin once per game per election cycle; costs 10 VGC Tokens (the candidacy deposit); deposit returned only if the candidate receives at least 3 votes. |
| Secure Funding Deposit Item | A marketplace item listed by VGC Admin for a specific pioneer, priced at the agreed deposit amount. |
| Deposit Return Item | A marketplace item auto-generated upon deposit confirmation. Price locked to the exact deposit amount, visible only to VGC Admin, purchasable once, non-editable. Purchased by VGC Admin at season end if the 80% distribution target is met. |
| Season | A 2 to 4 month collection of events within a community game, led by a Pioneer. |
| Independent Funding | Season funding model where Pioneer funds all rewards from their own VGC Points and may sell marketplace items (90% to Pioneer, 10% to Admin). |
| Secure Funding | Season funding model where Pioneer deposits VGC Tokens with VGC Admin. Pioneer receives 50% of resulting VGC Points (after 2.5% PTS tax) for participant distribution. Deposit always returned via Deposit Return item at season end. 26% VGC Points reward paid only if 80% distribution target is met. |
| Teacher | Any logged-in member who proposes a course ticket to VGC Admin for listing. No appointment or fee required. May simultaneously be a Student. |
| Course Ticket | Marketplace item proposed by a Teacher and listed by VGC Admin. Students purchase it to enrol in sessions. |
| Session | A single scheduled teaching event. Progresses through Scheduled → Live → Completed statuses. |
| QR Attendance | A QR-based check-in mechanism for sessions. Student displays their unique encrypted QR code; Teacher scans it; system validates and marks student Checked-in; Teacher manually marks Verified. No OTP involved. |
| Enrollment Status | Per student per session: Purchased (ticket bought, not checked in), Checked-in (QR scanned, validated), Verified (Teacher manually confirmed present). |
| Teacher Dashboard | Dedicated VGC platform interface for Teachers with ticket management, session controls, attendance scanner, manual verification panel, ratings and payout status. |
| Student | A member who has purchased a course ticket. May simultaneously be a Teacher. |
| Proposing Member | A member who has proposed a marketplace item to VGC Admin. Once the item is listed on the marketplace, they are referred to as a Vendor. |
| Vendor | A member whose proposed marketplace item has been approved and is actively listed on the VGC Marketplace. Revenue share from sales is credited to their VGC Token Wallet upon settlement from the Marketplace Escrow. |
| Proof of Delivery | Evidence submitted by the Proposing Member / Vendor confirming successful fulfilment of a marketplace order. Must be submitted within 14 days of order placement. |
| Declaration Form | Form submitted by the payer after making an INR payment to VGC under any of the four heads or for a Token Purchase. |
| Donor Page | Public page listing all verified donors and grant givers with name and amount. All identities are published; no anonymous option. |
| Sponsor Page | Public page listing all sponsors with deal details upon successful completion of sponsorship conditions. |
| Group Admin | Creator and primary manager of a VGC Group. Has all permissions. |
| Co-Admin | Group member promoted by Group Admin to assist in moderation. Cannot delete the group or transfer admin status. Cannot re-invite removed members. |
| Revenue Generator Blog | A published blog accessible only to members who have purchased a dedicated view ticket. Prior readers who liked or commented before conversion retain access (grandfathered). |
| Abandoned Blog | A blog relinquished by its author. Author's claim removed; blog remains under VGC Admin control. Monetisation requires separate consent at abandonment. |
| Loan ID | Unique system-generated identifier for each loan application. |
| Interest-Free Window | The period during which a loan accrues no interest: from approval until the earlier of one year later and the member's Planned Return Date. Fixed at approval. (Replaced the earlier "Three-Phase Loan" structure on 2026-08-01 — see §9.5.) |
| Expense Entry | A single real-world expense record. Can be Personal (private) or Platform Outflow (VGC Admin only, publicly visible). |
| Platform Outflow | An Expense Tracker entry type used exclusively by VGC Admin to log outgoing INR payments. This is the sole mechanism by which the Admin INR Receipt Ledger is debited. Platform Outflow entries are visible to all logged-in members on the Platform Financial Ledger page. |
| Contract Giver | A member who creates a contract listing, defines requirements, budget and deadlines, and assigns the work to a Contract Taker. |
| Contract Taker | A member who applies for and is assigned a contract. Limited to 2 simultaneously Active contracts. |
| Application Deadline | The date on which a contract listing auto-deactivates and no new applicants are accepted. The only enforced date in a contract listing. |
| Requested Completion Date | An informational field in a contract listing indicating when the Giver hopes the work is done. Not enforced by the platform. |
| VGC Administrated Contract | Contract type where VGC Admin holds the full budget + 5% listing fee in escrow at listing. 95% released to Taker upon verified fulfillment. |
| Contract Opportunity | A Giver's advertisement of work needed. Not itself a contract: it holds no money, its budget is guidance, and it may carry many proposals. |
| Detailed Proposal | A Candidate's binding offer — scope, price and dates — written only after the Giver requests one. Every version is retained; the one accepted becomes the contract. |
| Listing Fee | 5% of contract budget paid by the Giver to VGC Admin at listing of a VGC Administrated contract. Non-refundable. |
| Completion Fee | 5% of contract budget retained by VGC Admin upon releasing payment to Taker in a VGC Administrated contract. |
| Sector Tag | A single sector label (Gaming, Education, Financial or General) applied for filtering and discovery. |
| Surrender Request | Request by a member to be paid INR, at the current surrender rate, for the VGC Tokens earned from sales they tag; lists the seller's bill for each (2.209, 2.210). |
| Seller MOU | The understanding a member agrees to once before selling: they sell to VGC, and VGC sells to the buyer (2.210). Covers shops and homes since version 2 (2.212). |
| Seller's Bill | The seller's bill to VGC for one sale, made by the app in their name or uploaded by them (2.210). |
| Fee Book | A teacher's record of the monthly fees for a batch. Parents pay the teacher directly; VGC keeps the record and never holds the money (§20). |
| Standard Activity Table | Version-controlled document maintained by VGC Admin defining VGC Points awarded for each platform activity. See Appendix A. Current version publicly visible to all logged-in members. Changes apply only to activities completed after the revision date. |

---

## 20. Payments Made Directly Between Members

*Added 2026-12-20 (2.213).*

### 20.1 What Belongs Here

This section is for features where **the money goes straight from the person paying to the person being paid**. It is separate from the rest of this document and adds to it: nothing in §§1–19 is removed or changed by it.

A feature belongs here only if all of these are true:

1. VGC never receives, holds or passes on the money.
2. No VGC Tokens or VGC Points are bought, sold or given for it, and no VGC Admin wallet or INR ledger entry is made. It is therefore outside the PTS rate (§4).
3. VGC keeps the record only: what is owed, what the two people say was paid, and the receipt.
4. The person who receives the money is the one who confirms it arrived.

This describes how the features work. It is not legal advice, and the arrangement has not yet been looked at by a lawyer or CA.

### 20.2 Student Fee Book

*Live 2026-12-20. Community Classroom → Student fees (`/fees`).*

A teacher keeps a fee book for each batch. Each month the app writes the bill, reminds the parent and, once the teacher confirms, gives the receipt.

**Batch.** Name, the day fees are due (1 to 28), and optionally the teacher's UPI ID and the name on it. Without a UPI ID, parents pay in cash. A teacher under 18 cannot keep a fee book; a parent or guardian must. Closing a batch stops new bills; unpaid bills stay.

**Student.** Name, monthly fee (₹1 to ₹1,00,000), and whether billing starts this month or next. A changed fee applies from the next bill. A student marked as left gets no new bills; if they come back, the months away are not billed.

**Parent.**

| Parent | What happens |
| --- | --- |
| Has a VGC account | The teacher names the account and the parent is asked. Only after they say yes do they see the child's fees and the teacher's UPI ID, and the time they agreed is kept. If they say no, they are taken off. The account must be an adult's. |
| Has no VGC account | The teacher confirms that the parent agreed to the record, and sends reminders and receipts from their own WhatsApp. |

### 20.3 A Month's Fee

| State | Meaning | Who moves it |
| --- | --- | --- |
| To pay | Billed; shown as Late after its due day | The app |
| Being checked | The parent says it is paid, by UPI (reference optional) or cash | Parent |
| Paid | The money reached the teacher; the receipt is written | Teacher |
| No fee | The teacher let the month go | Teacher |

- The teacher can also mark a fee paid without waiting for the parent, change the amount of an unpaid month, say a payment has not arrived (it goes back to *To pay*), or undo a mistaken *Paid* or *No fee*. An undone receipt no longer counts. An agreed parent is told each time.
- A month is billed once per student. A bill made after its due day has passed, such as for a student who joins mid-month, gives five days to pay.
- The parent pays with a button that opens their UPI app with the amount filled in, a QR code, or the copied UPI ID.
- The receipt is numbered (series F) and kept as it stood when it was written: teacher, city, student, batch, month and amount. It is the teacher's receipt, not VGC's bill, and can be printed or saved as a PDF.

### 20.4 Reminders

An agreed parent is told once when a fee is billed and once more if it is late. Bills and reminders are made on read (§1.4.1): when someone opens the fee pages, or when the app's other reminders run.

### 20.5 Who Can See What

- A batch is open only to its teacher. A month's fee is open only to the teacher and the agreed parent.
- About a child, only the name, batch and fees are kept. The account is the parent's.

### 20.6 Not Done Yet

- A real UPI payment from a phone has not been tried. Some UPI apps may refuse a payment link to a personal UPI ID; the QR code and the copied UPI ID are the other ways to pay.
- Using VGC Points as a discount on fees, and any VGC charge to teachers, are ideas only and are not part of this section until the owner decides them.

### 20.7 The Smaller VGC (for now)

*Added 2026-12-20 (2.215).* Until the closed parts are redesigned, VGC is only what can be offered plainly in rupees or for free.

| Open | What a member can do |
| --- | --- |
| Student fees | The fee book, as in 20.2 to 20.5 |
| Classes | Start a class, add lessons, take a free seat, join, be marked present, rate the teacher. Lessons have no price and no tests |
| Library | Read free blogs, write and publish. No reader tickets. Likes and dislikes are counted but pay no points |
| Groups | Posts, polls and comments |
| Profile | Own details, password, notifications, data erasure |

**Closed for now:** wallets, VGC Tokens and VGC Points, buying and surrendering tokens, the marketplace and shops, Rentals, contracts, loans, sponsorship, donations, investment, games and seasons, tests, activity rewards, and paid lessons, blogs and volumes.

- A closed screen sends the member to Home. A request to a closed part is refused by the server with "This part of VGC is closed for now."
- VGC Admin's console works as before.
- Notifications about closed parts are not shown.
- A seat in a free lesson is still stored as an order at price 0. It is the only order a member can place.
- Older blogs and lessons with a price are kept but not shown.
- A closed part comes back only when the owner says so.

### 20.8 Paying a Fee Online (practice only)

*Added 2026-12-20 (2.216).* A trial of Cashfree for class fees. Only VGC Admin can open it, from Admin, then Practice payment.

1. The screen shows a made-up fee of ₹500 for "Practice Student". Pressing **Pay ₹500 online** asks Cashfree's test server for a payment page and opens it.
2. Admin pays there with Cashfree's test UPI ID. Cashfree sends them back to VGC.
3. VGC **asks Cashfree** whether it was paid. Coming back to the page proves nothing. It is paid only when Cashfree says so for that same payment, in rupees and in full.
4. Paid shows a practice receipt marked "Not a real receipt". Not paid offers the payment page again.

Rules:

- The server can reach only Cashfree's test address. A live key put in by mistake is refused and not used.
- The two test keys are entered by the owner in Xano. They are never in the app, the code or a chat.
- No member's name, phone or email is sent to Cashfree. The payer is always "Practice Parent".
- Practice payments are kept in their own table and never touch the fee book or its receipts.

**Not decided, and needed before real payments:** whose classes may be paid this way (a fee collected in VGC's account is VGC's to handle, which 20.1 avoids for other teachers), who bears Cashfree's charge, and how refunds work.

---

## 21. Version 1 in Rupees

*Added 2026-12-20 (2.217).* The owner's decisions for the main VGC, and what is built of them. It is **not live**. Nothing in sections 1 to 20 is withdrawn; where this section differs, it applies only once version 1 is switched on.

### 21.1 Three Versions

- **Version 1** is the main VGC. This section is its rupee form.
- **Version 2** is the smaller VGC (20.7), live now.
- **Version 3** is the time-based idea, set aside.

### 21.2 Hidden, Not Removed

In version 1 these open for nobody, VGC Admin included, and have no links, numbers or notices: VGC Tokens, VGC Points, the PTS and conversion, the wallet, buying and giving back tokens, sending points, points for likes and dislikes, activity rewards, blog review, contracts (until the owner redesigns them), all of gaming, donations, grants, the supporters' page, investment, loans and expenses. Their records and screens are kept. An address of one opens Home, or the admin console for VGC Admin.

### 21.3 Prices

- Everything is shown and typed in rupees. A stored price of 1 token is ₹10, so nothing stored is converted.
- Blogs, volumes, classes, tests, goods, services, subscriptions, pay per use, agreements, rent, Log Sheets (₹100 for a fee of 10 tokens) and coloured titles are all priced in ₹.
- A test gives **marks**. It holds no points and pays none.
- A blog goes on at once when its author publishes it. Members can still report one, and VGC Admin can still take it down.

### 21.4 Who Gets What

| Payment | The seller | VGC |
| --- | --- | --- |
| Goods, services, classes, tests, blogs, subscriptions, pay per use, agreements | 90% | 10% |
| Rent of a shop or home | 95% | 5% |
| Log Sheets, coloured titles, sponsorship | – | 100% |

- The payment company's charge comes out of VGC's part, so the seller is told one plain number: "You get 90%."
- The share is the same for everyone. Older shares kept on an item, shop, course or lease no longer apply.

### 21.5 When the Seller Is Paid

- Goods and services: when the buyer confirms, or 3 days after delivery.
- Classes and tests: after they are held.
- Blogs and rent: at once.

### 21.6 Cancelling

VGC bears no charge for a cancelled order, and the buyer is told all of this before paying.

| Who cancels | The buyer gets | The payment charge is borne by |
| --- | --- | --- |
| The buyer, at any time after ordering | The money back, less the payment charge | The buyer |
| The seller, or the seller does not deliver | All of it back | The seller, from what they are paid next |
| A dispute | As VGC Admin decides | Whoever is at fault |

### 21.7 VGC Holds No Deposits

- **Pay per use:** each use is paid just before it starts. No money is added in advance.
- **Subscription:** each period is paid ahead, with no deposit.
- **Agreement and rent:** the deposit goes straight from the buyer or tenant to the seller or owner, who returns it. VGC does not hold it and cannot settle a quarrel over it; the signed paper should cover it. The signed paper no longer waits for a deposit through VGC.

### 21.8 Bills

*Differs from 2.210, where the seller billed VGC and VGC invoiced the buyer.*

- The **seller bills the buyer** for the full price. The seller may upload their own bill; otherwise the app makes it in the seller's name.
- **VGC bills the seller only for its share.**
- The buyer sees the seller's bill. The seller sees both. What VGC charged is never shown to the buyer.
- The **seller agreement** is rewritten (version 3), and every seller agrees again before selling: they sell to the buyer themselves, what they are paid and when, bills, cancelling, deposits, true name, PAN and bank account or UPI ID before the first sale, selling through a parent when under 18, and their own taxes.

### 21.9 What Is Built, and What Waits

**Built, tested on made-up data, and switched off:** 21.2, 21.3, the share and wording of 21.4, 21.7, and 21.8 except collecting the seller's PAN and bank details.

**Waits for the payment company (the second part):** paying, splitting and refunds; the timing of 21.5; the charges of 21.6; PAN and bank details; the list of a seller's bills. Until then nothing that costs money can be bought in version 1: the button says that paying online is not switched on yet, and the server refuses too. Free things work.

**To be checked by the owner's lawyer and CA:** 21.6 and the seller agreement.

### 21.10 Delivery Within 30 Days

*Added 2026-12-21 (2.218).* For version 1 this replaces the 90-day limit on a listing's delivery time.

- **Why:** the payment company (Cashfree) holds a seller's part for at most 45 days from payment, and this cannot be extended. If nothing is done by then, the money goes to VGC, not to the seller. Thirty days to deliver and 3 days to confirm leave about 12 days to settle a dispute.
- **Listings:** a seller states 1 to 30 days. This holds for items, shop items, edit requests, and when VGC Admin approves them.
- **Orders:** the date a seller promises when confirming is within 30 days of the order. A session ticket's session, and the start of a pass, follow the same limit.
- **Older items** with a longer delivery time cannot be bought until the seller shortens it. On 2026-12-21 there were none.
- The seller agreement says so (21.8).

**Still open:** things that run on after they start, such as a pass, a pack of uses, or a course with sessions over several months. Paid at once and held to the end, their money would pass the 45 days.

*This was settled the same day, in 21.11.*

### 21.11 One Month at a Time

*Added 2026-12-21 (2.219).* In version 1, nothing that runs on after it starts is paid for more than a month at a time. A buyer never has more than about a month's money at risk, and the seller is paid before the 45 days are up.

| What | The rule |
| --- | --- |
| **Pass** | Lasts 31 days at most and ends within 38 days of the order. For longer, the buyer buys the next one. |
| **Pack of uses** | Used within 31 days of the seller confirming. The seller confirms within 7 days of the order; after that it can only be cancelled. The item page says so before paying, and the order shows "Use it by". |
| **Subscription** | Paid at least once a month (up to 31 days, 4 weeks or 1 month). It starts within 7 days of paying; sign-up to a batch opens 7 days before it starts; the seller accepts within 7 days. A block of sessions or hours ends after a month, and then the next block falls due. |
| **Course** | Has no price of its own. Each session is paid for separately, from 30 days before it. A free seat can be booked any time. |
| **Test** | Can be paid for from 30 days before it closes. |

When a month ends, the buyer has 3 days to raise a problem, and then the seller is paid.

Items listed before this with a longer pass cannot be bought until the seller shortens them. Pay per use, agreements and rent were already paid a month at a time or less.

**Still open (owner):** what happens to uses left in a pack or block when its month ends.

*This was settled the same day, in 21.12.*

### 21.12 Uses Left When the Month Ends

*Added 2026-12-21 (2.220).* If a pack of uses, or a subscription's block of sessions or hours, ends with some left, they are lost and the seller is paid in full.

**The buyer is told before paying,** in a yellow note: "Use all of them within 31 days of the seller confirming. Any uses left after that are lost, and the money for them is not returned." It shows on the item page, in the basket (for each pack in it), when subscribing to a block, and each time the next block is paid for.

**The seller is told** when listing a pack, and in the seller agreement.

**When the buyer still gets money back:**
- The seller delivers only part of a pack, or ends a subscription early: the undelivered part is refunded, as before.
- The seller could not provide the uses: the buyer raises a problem within 3 days of the month ending, and whoever is at fault bears it.

When a pack ends, its order records how many uses were left.

### 21.13 Shared Links and Other Text Outside the Screens

*Added 2026-12-21 (2.221).* In version 1:

- The preview of a shared link, on WhatsApp for example, and its public page give the price, rent and deposit in rupees. A test shows marks.
- Links to gaming seasons and events answer "This is not available", like the rest of gaming.
- Notices that gave a price in points give it in rupees.
- A member's page shows test ranks in marks.
- The app's install description and the standard text of a shared link no longer mention a wallet or tokens.
  *This one point is live on baroda.app since 2026-12-21, as is dropping the wallet line from robots.txt.*

**What stays, unseen by members:** prices are stored in tokens (1 = ₹10), and the closed parts and their records are kept (21.2).

### 21.14 The Public Website, and Sign-in by Invitation

*Added 2026-12-21 (2.222).*

- The seven public pages (Home, About, What you can buy, Contact, Terms, Privacy, Refunds) describe the rupee marketplace, with the rules of this section, and the legal name, phone, email and address. They go live together with version 1, never before it; until then the pages of 20.7 stay.
- **New promises on them, for the owner to confirm:** a refund is sent within 3 working days; a complaint is answered within 48 hours and settled within one month, with the owner as grievance officer; a list of what may not be sold.
- **Sign-in by invitation:** while VGC is closed, a member named by VGC can sign in with the ordinary sign-in page. Everyone else is still refused, by the server. The invitation is taken back after the review.

---

### 21.15 Live, and Open to Look At Without Signing In

*Added 2026-12-21 (2.223).* Version 1 replaced version 2 on baroda.app on this day. Where 21.1 to 21.14 say “not live”, they describe the time before it. Version 2 (20.7) can be built again with `npm run build:v2`.

**What is open and what is closed**

- Anyone can open the seven website pages, the list of everything on VGC (`/browse`, “Look around”), and the page of each thing (`/s/{type}/{id}`). No account is needed, so a payment company needs no sign-in either.
- Sign-in and joining stay closed until the owner says otherwise. Buying, booking and selling need an account, and online payment is not connected. Each page says so, and asks people not to send money.
- An invited reviewer (21.14) is still possible, and no longer needed.

**The list** shows items on sale, shops, coming classes, courses, tests, places to rent and blogs, with search. An empty part is left out. Tickets for blogs, tests and classes are not listed as items.

**A thing’s page** shows its pictures, price in rupees, seller, shop and address, delivery time, full description, and a link to the refund rules. A free blog can be read in full. A paid one shows its title and price only.

**Names**

- A seller or teacher is named in full.
- A blog writer is shown by first name, with no photo, since many writers are students.
- A member under 18 is “A VGC member”. So is anyone whose name an under-18 account also carries, because a child may have a second account opened with a parent’s birth date.
- Member profile pages are not open to visitors while sign-in is closed.
- The older reading addresses on the server (library, volumes, classroom, courses, sessions, topics, ratings, member showcase, platform settings) now need sign-in.

**Hidden for now, not deleted.** Gaming: 7 items (2, 34, 35, 122, 125, 129, 133), the tickets 109, 110 and 112, shops 7 and 8, courses 29 and 30, tests 21 and 22, topics 13 and 14, and blogs 117, 141, 142, 144, 215, 260, 262 to 270, 278, 279, 281 and 282. Not suitable or test entries: items 3 (its text and picture speak of tokens), 32 and 103, and blogs 157 and 290. Gaming examples were taken out of the Sell form and the topic list. One gaming group (7) is left as it is; groups are seen by members only.

**Load.** The website keeps its own copy of what visitors read for five minutes, so visitors do not use up the server’s small allowance of requests. A change to an item can take five minutes to show.

### 21.16 Sign-in and Joining Are Open

*Added 2026-12-21 (2.224).* This replaces “sign-in stays closed” in 21.14 and 21.15.

- Anyone aged 18 or over can make a free account and sign in. Someone younger joins through a parent or guardian, as before (2.1.2). Old members sign in with the same email and password.
- Signed in, people can use what is free: blogs, classes, groups, the fee book, and listing things to sell. **Nothing that costs money can be bought** until the payment company is connected (21.9). The page of a paid thing says “opens soon”, asks people not to send money, and offers a free account. The page of a free thing offers the account only.
- The website pages have “Sign in” and “Create an account”.
- A member’s profile page can be seen by signed-in members only, not by visitors.
- An old member’s tokens and points are still kept and still hidden (21.1).
- The owner is to share VGC with people he knows first: the server answers only about ten requests in 20 seconds for all signed-in members together.

### 21.17 Visitors Browse First

*Added 2026-12-21 (2.225).* This adds to 21.15 and 21.16; the website pages’ “Sign in” and “Create an account” of 21.16 become the two buttons below.

- **baroda.app opens on Browse**, the page of everything on sale, shops, classes, courses, tests, rentals and blogs. The page of words that used to open first is called **How it works**.
- **One top bar** on every page a visitor sees, the website pages included: the VGC name (which goes to Browse), then Browse, How it works, Prices, About and Contact, then a **Log in** button and a **Sign up** button on the right. A signed-in member sees **Open my VGC** instead of the two buttons. On a phone the buttons sit beside the name and the links go on the line below.
- **An app link opened by a visitor shows the visitor page, not the sign-in screen**: an item, shop, blog, volume, course, class, test or rental opens its public page; the home screen, the marketplace, the blog list, the courses list and the rentals list open Browse at that part. Pages that belong to an account (orders, profile, selling, writing) still ask to sign in.
- The sign-in and sign-up screens have “Look around without an account”, back to Browse.
- Devices that kept the closed site (“We’re building”) move on to this one by themselves, once; anyone with VGC open at that moment sees the page reload one time.

### 21.18 VGC Takes 16% of Everything

*Added 2026-12-24 (2.226), and live since that day.* This replaces the 90/10 and 95/5 shares of 21.4 and the shares named in 21.14.

- **The seller gets 84% and VGC gets 16%** of every payment VGC helps a seller take: goods, services, classes, tests, blogs, subscriptions, pay per use, agreements, and the rent of a shop or home.
- Example: on a sale of ₹1,000 the seller gets ₹840 and VGC ₹160. On a rent of ₹10,000 the owner gets ₹8,400 and VGC ₹1,600.
- The payment company's charge still comes out of VGC's part. What VGC itself sells (Log Sheets, coloured titles, sponsorship) stays 100% VGC's.
- **Deposits carry no share.** They go straight between the two people, as in 21.7.
- The seller agreement says the new share, so it is version 4: a seller agrees to it before selling.

### 21.19 Suggested Shares, and a Share of Its Own

*Added 2026-12-24 (2.227). Published the same day.* This refines 21.18: 16% is no longer the share of everything, and no share is fixed for everyone.

- **VGC's suggested share is 8.5% of anything lent out and given back, where there is a deposit**, and 16% of all else (owner: “when something is given and it is expected back… where there is a deposit”). So 8.5% is for the rent of a shop or home, a fixed-term agreement (which always has a deposit) and a short rental such as a computer for a week. A short rental has no deposit field on VGC, and is counted as lent out all the same.
- Example: on a rent of ₹10,000 the owner gets ₹9,150 and VGC ₹850. On a sale of ₹1,000 the seller gets ₹840 and VGC ₹160.
- **It is a suggestion, already filled in, and it can be changed.** A seller who opens a shop or lists one item sees the suggested split and may ask for another. VGC Admin sees what was asked for and confirms or changes it when approving.
- **VGC Admin can change it later** for a shop, one item, a listed place or a lease: lower for a business where VGC wants only its costs back, higher where the item and the demand allow it. VGC's share can be from 2% to 50%.
- **Which share counts:** the one agreed for the item; if none, the one agreed for its shop; if none, the suggested one.
- The seller is told when their share changes. A subscription, a pay-per-use plan or a lease keeps the share it started with; only a running lease's can be changed, and only downwards.
- Shares stored before the rupee version (95/5, 85/15, 0% on rent) are kept as they were and never count as agreed ones.
- The seller agreement and the public pages say this, so the agreement is version 5.
- **For the payment work still to come:** the share must be saved on each order when it is paid, so that a later change never touches a sale already made.

### 21.20 Points as a Discount: Half and Half

*Added 2026-12-24 (2.228). Published the same day with points discounts switched off. They can only be switched on once online payments work.*

- **Points and rupees are never connected directly.** Points are recorded in the top layer and rupees move in the bottom one. The middle layer, VGC Vadodara and its Admin, decides what points are worth as a discount (owner 2026-12-24).
- **VGC Admin has three wallets in the middle layer:** its own INR wallet, a discount INR wallet it is willing to share with members, and its points wallet.
- **The price shown is everything the buyer pays.** VGC's share is inside it. The GST on that share and the payment company's fee come out of the share, never on top.
- **The discount:** points used ÷ all counted points × the rupees in the discount wallet, rounded down to the paisa. Counted points are those members hold and those in the common pool, never VGC Admin's own. Points used go to the common pool. A discount is never more than the price.
- **The discount wallet pays a discount once.** Nothing from that sale brings it back by itself. Its rupees are only what VGC Admin puts in; the first ₹100 is seed money.
- **Half and half:** after the GST on VGC's share (18%, inside the share) and the payment company's fee (2.15% of what the buyer pays), half of what is left goes to the discount wallet and half stays with VGC Admin. A sale that only covers its costs refuels nothing.
- **The seller gets the same with or without a discount.** The payment company pays the seller their part of what the buyer paid, and VGC Admin's INR wallet pays the rest.
- Example: a ₹500 lamp, VGC's share 16%, ₹100 in the discount wallet, and 300 of 1,000 points used.

| What happens | ₹ |
| --- | --- |
| Discount (300 ÷ 1,000 × 100) | 30.00 |
| Buyer pays | 470.00 |
| Seller gets (394.80 from the payment company + 25.20 from VGC Admin) | 420.00 |
| VGC's share (16% of 500) | 80.00 |
| GST on the share | 12.20 |
| Payment company's fee | 10.11 |
| Left | 57.69 |
| Half to the discount wallet (100 − 30 + 28.85 = 98.85) | 28.85 |
| Half kept by VGC Admin, before income tax | 28.84 |

- **VGC's lowest share is 2.6%, not the 2% written in 21.19.** At 2% a ₹1,000 sale loses ₹4.55 after GST and the fee.
- **For VGC Admin there is a page, Discount wallets,** with the three wallets, the present rate, and practice sales on made-up money that are kept nowhere. VGC Admin can write down money put into or taken out of the discount wallet; that is a record, and nothing is paid by it. Opening the page only counts: it settles no old order.
- **For the payment work still to come:** booking these amounts on a real sale, holding the points used until the item is delivered, and deciding whether points earned before the rupee version count.

### 21.21 A Private Site, Built Block by Block

*Added 2026-12-24 (2.229). Block 1 is live on the private site.*

- **baroda.app is frozen as it is** for everyone while VGC is rebuilt. Only urgent faults are fixed there.
- **The private site is new.baroda.app.** Only the people the owner names may enter: VGC Admin, Vishal, Sneha and wolfpack (owner 2026-12-24). Anyone else who signs in is sent to baroda.app, and the server refuses them too. Search engines are told to stay away.
- **Both sites share one server and the same accounts,** so a changed name or password counts on both. The private site only adds; it never changes what baroda.app or its members have.
- **It grows one block at a time.** The owner tries each block, and the next one starts only when he says it is right.
- **The blocks, in the owner's order:** 1 Account, 2 VGC INR (the marketplace), 3 VGC Points, 4 VGC Vadodara, 5 Discount, 6 the rest one by one, 7 real payments, 8 the private site becomes baroda.app.
- **Block 1:** signing in (members, and VGC Admin with the second step), a forgotten password, the profile with its photo, details, password and data deletion, and a home page with three rooms: VGC Vadodara, VGC Points and VGC INR. The rooms are empty until their own block. Nobody can join on the private site; new people join on baroda.app.

### 21.22 Block 2: The Fixed Rules and Communities

*Added 2026-12-24 (2.230). Live on the private site only. The order of blocks in 21.21 moves by one: the marketplace is now Block 3.*

- **The main account** is VGC Admin. It looks after the whole site and neither starts nor joins a community. This is so for now (owner 2026-12-24).
- **The fixed rules** are shown under VGC Points and are locked. They are written in the program, so no Admin and not even the main account can change them. The first is: one hour of honest work earns 12,000 points.
- **A community has its own Admin,** the person who started it. Each person may start one. Before starting, they must accept the fixed rules.
- **What an Admin chooses:** the name, the place, what it is for, the fair pay for an hour, and whether tax is on top of it or inside it, with the rate if known. Every later change is written down for everyone to see.
- **Fair pay is for understanding only.** It is never a promise to pay, and it is never written as the price of points. In VGC Vadodara it is ₹40 for an hour of honest work, in hand, with any tax on top.
- **Members** join a community without asking anyone, may join several, and may leave. An Admin may also be a member of another community.
- **Another country:** this site follows Indian law and uses rupees. A person elsewhere can join a community here to try it, then take their own copy to their own web address, with their own currency and their own country's law. The copy is not built yet.
- **Choosing which community reviews a work** (the owner's example: Wolfpack writes a blog and sends it to Vishal's community or to Sneha's) comes with the review block.

### 21.23 The Fixed Rules in Full: Points per Hour and the Common Pool

*Added 2026-12-25 (2.231). Live on the private site only. No rule is new or changed; the page now shows them in full, 19 in three groups.*

- **Your points per hour comes first and is marked as the main rule.** It is the points in the wallet ÷ the hours since joining, less hours given back, shown as a whole number (a half goes up). At 0 a clock of 6 months starts, with an email then and another 7 days before the end. Rising above 0 stops it. A new member starts at 0, so the clock runs from the day of joining.
- **When the clock runs out,** the wallet is shared equally among active members. With nothing in the common pool the account closes for good; with points there it sleeps. A sleeping account wakes when points reach its wallet.
- **Earning and giving points** holds the rules on reviewed work, the committee, the Admin's pool and giving.
- **The common pool** has its own group: who owns it, keeping points under a personal code, the 2.5% shared each way and who receives it, using points for hours back, why the pool grows, and what comes out. It says plainly that points in the pool are not in the wallet, so a member who puts everything in falls to 0 and their clock starts.
- **Two worked examples** are calculated by the program itself: 12,000 points and nothing after them (0 after about 2 years 9 months), and Asha's 10,000 points in the common pool (15,438 back; 9,507 if nobody had used any points).
- The same full rules are shown in the form where a person accepts them before starting a community.

### 21.24 Why Points Matter and What They Can Do

*Added 2026-12-25 (2.232). Live on the private site only. The rules page now has 24 rules in four groups; nothing locked has changed.*

- **Why points matter** stands first on the page: an hour of honest work counts the same for everyone, everywhere, and points are the checked record of it.
- **What points can do** is a new group between earning points and the common pool. With points a member can:
  - get work done by another member, for a number of points the two agree on;
  - give to family, to keep their account open or to pass on what was earned, like a will;
  - get hours back, or keep points in the common pool;
  - deal with members of a linked community, even in another country, once the two Admins agree to link.
- **Their potential grows with the members.** The rules fix only what an hour of work earns; what points bring is agreed between people. The page says that nobody promises a fixed worth.
- A discount in rupees is not mentioned here, because points and rupees are never connected directly. It belongs to a community's Admin and comes with the discount block.

### 21.25 The Rules Page: Member Things First, Admin Things Last

*Added 2026-12-25 (2.233). Live on the private site only. 30 rules in five groups.*

- **Points per hour (a member's efficiency) = points in the wallet ÷ (hours since joining − hours given back).** The hours since joining are a fixed fact that nobody can change; hours given back are a separate number taken off them. Using up 12,000 points takes off 24 hours. Paying by an agreement, once fulfilled, takes off just enough to keep the number the same. A gift takes off none.
- **Worked example on the page:** 60,000 points and 1,000 hours make 60. After 12,000 points leave the wallet: 60 if paid by an agreement (200 hours taken off), 49 if used up (24 taken off), 48 if given as a gift.
- **The Admin's pool is for the common good.** It pays 25% of what each committee earns. The rest may pay only for work that helps the whole community, such as keeping discussions fair and helping new members. Within that, what to spend and when is the Admin's own decision.
- **Where points work:** in the community that gave them and in communities linked directly with it, nowhere else.
- **A member chooses,** each time they submit work, which community's committee reviews it.
- **Order of the page:** what concerns a member comes first (points per hour, earning, what points can do, the common pool). What concerns running a community comes last, under "For Admins".
- The owner expects to add finer points as the blocks move on.

### 21.26 The Word "Rate", and Clearer Rules

*Added 2026-12-25 (2.234). Live on the private site only. 33 rules in five groups. No locked number has changed.*

- **Points per hour is called a rate**, with a word before it that says whose rate it is:

| Name | Sum |
| --- | --- |
| Personal rate | Points in the wallet ÷ (hours since joining − hours given back) |
| Contract rate | Points of the contract ÷ hours the work takes |
| Community rate | Points of all active members ÷ all their counted hours |

- Only the personal rate can close an account. The sums for the contract rate and the community rate are the builder's reading of the owner's words, shown to him for correction.
- **A contract gives hours back to the giver:** points of the contract ÷ the giver's personal rate. At 60, giving 12,000 points brings back 200 hours and the rate stays 60. The program uses the exact rate, not the rounded one, as the rulebook says. The page now says "contract" everywhere, not "agreement".
- **Using up points** gives 24 hours for every 12,000. The points also leave the wallet, so the personal rate goes up only if it was above 500 (12,000 ÷ 24). At 500 it stays the same; below 500 it falls.
- **Rising above 0 resets the clock** to the full 6 months.
- **When the clock runs out, the wallet goes to 0.** The example shows it going from 12,000 to 0.
- **Doing work and reviewing work both earn points.** Reviewing is work too.
- **The committee goes by the community's standard table:** the work it has reviewed and the hours it gave. Each decision is added to the table.
- **The common pool belongs to one community** and is for that community's members.
- **Two kinds of deposit:** to use up (hours back; the points do not return) and to store (a personal code; may grow with time; stays the member's own if the account sleeps, while the wallet is shared out).
- **The Admin's pool** pays 25% of what each committee earns. The rest is for the common good of the community, and the Admin decides what that is. This replaces the examples named in 21.25.
- **Open: joining two communities for good.** The owner's thought: separating later would be very hard, so either they merge for ever under one Admin, or the Admins stay independent and split the 30% as they agree. Not decided, and not on the page.

### 21.27 Communities Stay Independent; Links Are for the Members

*Added 2026-12-25 (2.235). Live on the private site only. 35 rules in five groups. This settles the point left open in 21.26.*

- **Communities do not merge.** Linked or not, each keeps its own Admin, standard table, Admin's pool and common pool.
- **The 30% goes to the Admin's pool of the community that reviewed the work.** The member chooses that community each time, so linked communities have nothing to split.
- **A link is for the members.** They can give each other points, make contracts and use services in both communities. The Admins get nothing extra from it. Both Admins must agree to start a link.
- **Trust keeps a link alive.** If a community gives too many points, or gives points for poor work, it loses its credibility and others can walk away. Either Admin can end a link alone.
- **When a link ends,** points work only in the community that gave them. This follows from the locked rule that a community accepts only points given by communities linked directly with it.
- **Open:** what happens to a contract that has already started when the link ends.

### 21.28 The Rules People Want to Read

*Added 2026-12-25 (2.236). Live on the private site only. 36 rules in five parts.*

- **When a link ends, contracts already started still finish** and their points are given as agreed. No new contracts can start between the two communities. This settles the point left open in 21.27.
- **The first page** shows one hour going round a dial while 12,000 points count up, then five coloured cards, one for each part, in the style of the wallet. A light travels round the part to read next. The page shows which parts this phone has gone through. That is only a help for the reader, is kept on the phone alone and proves nothing.
- **Each part has something to try,** worked out by the same sums as the rules:

| Part | What the reader can try |
| --- | --- |
| Your personal rate | Give points by a contract, use them up or gift them, and see the rate move. Move time forward until the clock starts and the wallet empties. See the three rates |
| Earning points | Choose the hours and see the points for the member and for the committee |
| What points can do | A picture of points going out and work coming back |
| The common pool | Store, grow and take out, with the pool filling up |
| Running a community | Link two communities, or let one walk away |

- **The rules come one at a time,** on cards that move sideways, each with its number and its picture. One button leads through every rule and into the next part.
- **All rules in one list** stays one tap away, by number. The form for starting a community shows the same list.
- For people who have asked their phone for less motion, nothing on the page moves.

### 21.29 The Admin’s Two Points Pools, the Discount Pool and the Ledger

*Added 2026-12-26 (2.237). Live on the private site only (Block 3). 39 rules in five parts. Where this differs from 21.22 to 21.28, this section holds.*

**Starting a community.** The form asks for the name, the place, what it is for (optional) and the rupees the Admin puts in the ₹ discount pool, from ₹1 to ₹1,00,00,000. It no longer asks for fair pay or tax. The Admin confirms two things: these rupees can never be taken out, and the fixed rules are accepted.

**The ₹ discount pool**

- The Admin can add rupees at any time. Nobody can take them out, the Admin included. They leave only as discounts for members.
- Every change of the pool is listed, with the amount left after it. This list holds rupees and is kept apart from the points ledger.
- Points for ₹1 = (points in all members’ wallets + points in the common pool) ÷ rupees in the discount pool. The Admin’s pool is not counted.
- Until real payments start, the rupees are a practice number, and the page says so. No discount is given yet.

One reviewed hour makes 26,400 counted points: 12,000 for the member and 14,400 for a committee of two. With ₹1,000 in the pool:

| Hours reviewed so far | One hour of work (12,000 points) takes off |
| --- | --- |
| 1 | ₹454.54 |
| 10 | ₹45.45 |
| 100 | ₹4.54 |

To keep an hour at ₹40 off, the pool needs ₹88 for each reviewed hour.

**Two points pools.** An Admin has their own wallet, like any member, and the Admin’s pool. The Admin’s pool starts with 10,000 points for the work of establishing the community, which is 50 minutes at 12,000 points an hour. These are the only points given without a committee.

**The ledger.** Each community has one, in order of time. It holds points only.

| Entry | What everyone sees | Who reads the sentence |
| --- | --- | --- |
| Reviewed work, and the start of the community | The whole entry | Everyone |
| A transfer, a contract, the common pool | Row number, time and code | Only the people in it, signed in |

- Each entry has a SHA-256 code made from the community’s name, the Admin’s name, the row number, the date and time, the sentence, a secret part (private entries only) and the code of the row before.
- **The code is a receipt number, never a key.** It finds an entry. It cannot be read back into a sentence and it cannot move points; only the owner of the points can, by signing in.
- The secret part is needed because a plain sentence can be guessed: without it, a test sentence was found after 20,500 tries.
- **Checking.** Any member allowed on the site can ask the system to make every code again from row 1. It names the first row that does not match.
- A change of the community’s name later does not touch old codes: each row keeps the names it was written with.

**What the codes do not protect against.** Someone who can open the database itself can read private sentences, and could rewrite every code after a change. Copies of the codes held by linked communities will guard against the second (a later block).

**Not built yet:** reviewed work, transfers, contracts and the common pool do not write entries yet, so today a ledger holds only the start of the community. The standard activity table will fill itself from reviewed work, with the review block.

### 21.30 The Name Stays, and the Admin Acts: Rupees and Contracts

*Added 2026-12-26 (2.238). Live on the private site only (Block 3). 40 rules in five parts. Where this differs from 21.22 to 21.29, this section holds.*

**The name.** No two communities can have the same name. Capital letters and extra spaces make no difference, so “KOSMO  unlimited” is the same name as “Kosmo Unlimited”. The name is chosen once, when the community starts, and nobody can change it, the Admin included, because every entry in the ledger carries it. This is rule 40. The Admin can still change the place and the description, and each change is listed for everyone.

**Adding rupees.** The Admin has a button “Add rupees” on the community’s own page and on the discount pool’s page. It shows the pool before and after, and says that rupees can never be taken out again. The rules of 21.29 for the pool stay as they are.

**A contract from the Admin’s pool.** The Admin is the giver: the community needs something, a member does it, and the points come from the Admin’s pool.

| Step | Who | What happens |
| --- | --- | --- |
| Offered | The Admin | Writes what is needed, what must be ready at the end, the points, the hours of work and the days to finish |
| “I can do this” | Any member of the community | The Admin sees the names; other members don’t |
| Chosen | The Admin | Chooses one of them. The days start to count |
| Finished | The chosen member | Says what they have done |
| Something is missing (if so) | The Admin | Says what; the member finishes it and says so again |
| Points given | The Admin | The points go from the Admin’s pool to the member’s wallet, and the ledger gets a private entry |

- The contract rate, points ÷ hours of work, is shown beside the 12,000 of reviewed work. It informs; it sets no limit.
- **Promised points.** The points of a contract that is offered, chosen or finished stay in the Admin’s pool but can’t be offered a second time.
- The Admin can take a contract back until a member is chosen, and later only if the member’s days have passed and the work was not reported as finished. Finished work can’t be taken back.
- The chosen member can give the contract back at any time before the points are given. It is then open for every member again.
- The Admin can’t do their own contract. Someone who leaves the community can still finish a contract that has started.
- Everyone allowed on the site sees open contracts. Later steps are seen only by the Admin and the chosen member.
- Points given this way count as members’ points (21.29), so they change how many points take ₹1 off.

**Not built yet:** messages that tell people it is their turn (the community’s page shows “Waiting for you”); a way to settle a disagreement about finished work, when the points simply stay promised; contracts between two members.

### 21.31 The Original Contract Inside a Community, and the Admin’s Credibility

*Added 2026-12-26 (2.239). Live on the private site only (Block 3). 41 rules in five parts. Where this differs from 21.22 to 21.30, this section holds. The contract of 21.30, used for one day, is replaced.*

**The contract is the one of Section 14.** A community uses the original VGC contract, with its pages and its flow. Every community has its own contracts. Points only; no tokens and no rupees.

| Step | Who | What happens |
| --- | --- | --- |
| Post a contract | The Admin or a member (the giver) | Seven short steps: kind of help, what is needed, points as a guide, dates, conditions, private notes. It can be saved as a draft |
| “I’m interested” | Any other member (the taker) | A few words. The two can chat, with pictures and files |
| Detailed proposal | The taker, when asked | The plan, the points and the date. The giver accepts it, declines it or asks for changes; every version is kept |
| Accepted | The giver | Only now are the points set aside. The terms are fixed; the giver can only give more time |
| Handed in | The taker | What was done, links, pictures, time spent |
| Points given | The giver | The points go to the taker’s wallet and the ledger gets one entry |
| Stars | Both | One to five, once each, shown on the member’s page |

- **Who pays.** The Admin’s contracts are paid from the Admin’s pool. A member’s contracts are paid from that member’s own wallet. Points that are set aside can’t be promised again.
- **Time.** Days are counted in universal time. Work can be handed in until the end of the day after its date, so every time zone has its whole day. After that the contract ends, the points are free again, and the member’s page says that the work was not handed in.
- **Two members disagree.** The giver asks the Admin to decide. Each of the two writes to the Admin separately. The Admin gives the taker any number of points up to 95% of those agreed; 5%, rounded down, goes to the Admin’s pool, and the rest stays with the giver. This is what VGC did in Section 14. For this reason the Admin can’t take a member’s contract.
- **Leaving.** Nobody can leave a community while a contract of theirs is running. Contracts that are only offered are taken back, and proposals that are only waiting are withdrawn.

**The Admin’s own contracts.** The Admin’s credibility is at stake, so every member sees everything about them:

- how many contracts the Admin has published, how many are done and how many points were given;
- who was chosen for each, the points agreed and the points paid;
- the reason, if the Admin gives fewer points than agreed. Nobody stands above the Admin in these contracts, so the Admin decides, and the reason is public to the members.

**The Admin may do a contract in person** (“I will do it myself”), while nobody else is chosen. This makes a second account unnecessary. The points of the budget are set aside; when the Admin hands in the work they go from the Admin’s pool to the Admin’s own wallet at once. Every member sees that the Admin chose himself or herself, what was handed in and what was paid. Nobody gives stars to themselves.

**How they look.** The Admin’s contracts stand in a gold tile of their own above the list, and are gold and first in every list.

**The ledger has three kinds of entry:**

| Entry | Who can read it |
| --- | --- |
| Open: the start of a community, reviewed work | Everyone |
| Open to members: anything paid from the Admin’s pool | Every member of the community. Others see only the code |
| Private: a contract between two members | The people in it. Others see only the code. When the Admin has decided it, the Admin too |

Each entry still has its code, tied to the one before it. **The time of every entry is universal (UTC)**, the same for everyone wherever they are; an opened entry also shows the reader’s own clock.

**Not built yet:** messages that tell people it is their turn (the community’s page shows “Waiting for you”); hours given back to the giver of a contract, which waits for the personal rates.

### 21.32 Contracts by Fixed Rules, and Points Sent Between Members

*Added 2026-12-26 (2.240). Live on the private site only (Block 3). 49 rules in six parts. Where this differs from 21.31, this section holds. In 21.31 the following no longer apply: the Admin deciding between two members, the 5% for it, fewer points than agreed, the contract ending by itself on the day after its date, and the Admin not being able to take a member’s contract.*

**The Admin has no role in a contract.** A contract is between two members: what they agree and what they do is theirs alone. Nobody reviews it, nobody decides it, and nobody can force either of them. An Admin can’t be an expert in every kind of work, so the rules are stated in advance and the system follows them. The Admin can’t read the talk of two other members either. The same rules hold when the Admin is the giver.

| What happens | What the system does with the points |
| --- | --- |
| A taker is chosen | They leave the giver’s wallet (or the Admin’s pool) at once and wait in **escrow**. Neither of the two can use them |
| The work is handed in and the giver says it is done | They go to the taker at once |
| The agreed day is over and nothing was handed in | The giver may take them back, or give more time. Until the giver does so, the taker can still hand in the work |
| The work is handed in and the giver doesn’t answer | They go to the taker by themselves, three full days after the agreed day |
| The work was handed in later than agreed, and the giver doesn’t answer | The same, three full days after the day it was handed in. *(A reading of the rule above, so that the giver always has three days to look.)* |
| The giver isn’t satisfied | They still go to the taker as above. The giver gives stars and writes why |

- **Stars and words are the protection.** The giver may rate from the moment the work is handed in. Before choosing a taker, a giver sees that member’s stars, the last words others wrote, and how often they did not hand in the work. Points that were taken back show on the taker’s page.
- **Known consequence.** A taker who hands in poor work gets the points. This follows from nobody deciding in between, and it is why a giver looks at the page of a member first.
- **Several takers.** The giver chooses one or as many as wanted, each with their own points, day and escrow. New applications stay open until the giver stops them. This holds for the Admin’s contracts too, and the Admin may also do one beside others.
- **The last day for proposals** only stops new people. Whoever is already in the contract carries on: chat, handing in, answering.
- **Days** are whole days of universal time (UTC). Next to each date the page says when that day ends on the reader’s own clock.
- **The rules are shown before anyone starts:** on the page of every contract, before a contract is posted, and as a part of its own in the fixed rules, each time with the four cases to try.

**The ledger** gets an entry each time points move: into escrow, to the taker, or back. From the Admin’s pool every member can read it; between two members only the two can, and others see the code.

**Points sent from one member to another** (as in Section 5.5). Any member can send points to another member of the same community, the Admin included, with an optional remark that both can read.

- They come from the sender’s own wallet, never from the Admin’s pool, and never from points in escrow.
- They arrive at once and can’t be brought back by anyone. For this reason the sender sees the name and the amount once more before sending. A second tap sends nothing more.
- Each transfer is a private entry in the ledger: the two can read it, others see only the code.
- Sending points to a member of another community is not possible.

**Not built yet:** as in 21.31.

### 21.33 The Agreed Day Is the Only Reference

*Added 2026-12-26 (2.241). Live on the private site only (Block 3). Still 49 rules in six parts. Where this differs from 21.32, this section holds. In 21.32 the row “The work was handed in later than agreed” no longer applies.*

**The three days count from the agreed day, never from the day the work came.** The giver knows from the taker’s proposal when to look, and need not open the app before that day. A taker who finishes a 15-day contract in 2 days hands it in early, but the giver’s three days still start only when the agreed day is over.

| When the work comes | What the system does |
| --- | --- |
| Before the agreed day | The giver may answer at any time. Without an answer, the points go to the taker three full days after the agreed day |
| Up to three days after the agreed day | The same moment holds: three full days after the agreed day. Neither side gets extra days. This is possible only while the giver has not taken the points back |
| Later than that | The work can’t be handed in any more. The giver takes the points back, or gives more time. More time sets a new agreed day, and everything counts from that one |

- *The last row is a reading of the rule, not the owner’s own words:* without it, work handed in after the three days would be paid at once, before the giver could look at it.
- Points that nobody handed in work for stay in escrow until the giver takes them back, as in 21.32.
- Both sides see the day on the contract itself, and the three days are stated when the taker hands in the work.

**The Admin takes a contract as a person, not as the Admin.** The Admin applies, is chosen and is rated like any other member, in their own name. The points go to the Admin’s own wallet, never to the Admin’s pool. The page says so before the Admin applies. When a member gives the contract and the Admin takes it, only the two can read the entry in the ledger, as with any two members.

### 21.34 Handed In by the Agreed Day, and More Time on Request

*Added 2026-12-26 (2.242). Live on the private site only (Block 3). 50 rules in six parts. Where this differs from 21.32 and 21.33, this section holds. In 21.33 the rows “Up to three days after the agreed day” and “Later than that” no longer apply. In 21.32 it no longer applies that a taker can hand in after the agreed day until the giver takes the points back, or that the giver can move the day alone.*

**The taker gives the day, and must hand in the work by the end of it.** The day is the one in the taker’s own accepted proposal, or a later one that both agreed to. When it is over (universal time), nothing can be handed in, and the giver can take the points back.

**The three days are for one case only:** the work was handed in by the agreed day, and the giver doesn’t answer. Then the points go to the taker three full days after the agreed day, however early the work came (21.33).

**More time**

| Step | Who | What happens |
| --- | --- | --- |
| Ask for a later day, and say why | Only the taker | The giver sees it on the contract, in the list of contracts and as something that waits for an answer |
| Agree | Only the giver | The day asked for becomes the agreed day. Everything counts from it, the three days too |
| Not agree | Only the giver | The agreed day stays. The taker sees the answer and may ask again |
| No answer | | The agreed day stays |

- The taker can ask before the agreed day is over, or after it as long as the giver has not taken the points back. Asking stops nothing: until the giver agrees, the old day holds.
- The giver can’t move the day without being asked, because the taker’s three days hang on it.
- If the taker asks for another day while the giver is looking at the first one, the giver can’t agree to the old one by mistake.
- Each question and each answer stands in the talk of the two, with its time.
- **The Admin’s own contract, done by the Admin in person:** giver and taker are the same person, so the Admin sets a later day directly. The day by which it must be handed in is just as strict.
- The form for the proposal says it before the taker writes the day: choose a day you can keep.

### 21.35 The Average Rate of a Community

*Added 2026-12-26 (2.243). Live on the private site only (Block 3).*

**Why.** Someone who wants to join must be able to judge a community. The number of members alone can be filled up with empty accounts. So every community shows its average rate first, in points per hour, and the number of members beside it, both in the list and on its own page. The page also shows the sum itself and leads to the rules about rates.

**The sum** is the community rate of 21.26: the points of all active members ÷ all their hours since joining.

| Counts | Doesn’t count |
| --- | --- |
| The wallets of all who are members now, the Admin’s own wallet among them | The Admin’s pool and the common pool |
| Points in escrow that came from a member’s wallet | Points in escrow that came from the Admin’s pool |
| The hours since each member joined; for the Admin, since the community started | Members who have left, with their points and hours |

- **An empty account adds hours and no points,** so it pulls the average down. Example: 63,000 points ÷ 1,500 hours = 42. Three empty accounts of 500 hours each make it 21.
- **Points sent from one member to another don’t change it,** so it can’t be raised by passing points around. An average of the single rates would jump as soon as a new account received a few points.
- **Hours since joining are a fixed fact.** Whoever leaves and comes back keeps the day they first joined, so leaving doesn’t help either.
- It is shown as a whole number, a half goes up, like every rate.

**Not built yet:** the clock of 6 months. Until it is there, every member counts as active; no account can be asleep before the end of June 2027, because the first community began on 26 December 2026. After that, sleeping and closed accounts leave the average and the number of members. Hours given back are not taken off yet either, because the program doesn’t give any back yet.

### 21.36 Work for Review and the Standard Table

*Added 2026-12-26 (2.244). Live on the private site only. It follows what the owner decided on 21 and 22 December 2026. What is Claude’s reading and not yet confirmed is marked “(reading)”.*

**The way of a work**

| Step | Who | What happens |
| --- | --- | --- |
| 1. Work | A member of the community | Names the work, says what they did and with what help (people or AI), how long it took, what should be looked at, and what **skill** it takes to judge it (a skill, not a name). A link or a picture is needed, up to 6 pictures. Any work can be submitted; there is no fixed list. |
| 2. Committee | The Admin | Chooses at least two people by that skill; there is no upper limit. The Admin can’t set or change the time. |
| 3. Time | The committee | Each one writes how much time the work is worth, and why. They judge the work, not the clock: more than the member said, less, or nothing. They can compare with the standard table, their own or another community’s. |
| 4. Points | The system | The moment all of the committee have written the same time, the points are given, one open row is added to the ledger and one line to the standard table. |

**The points** (whole minutes, 200 points a minute; every part of a point is dropped)

| Step | 80 minutes, 7 reviewers | 60 minutes, 2 reviewers |
| --- | --- | --- |
| 1. The member gets minutes × 200 | 16,000 | 12,000 |
| 2. 30% of that, new, into the Admin’s pool | 4,800 | 3,600 |
| 3. The committee together gets 1.2 × the member’s points | 19,200 | 14,400 |
| 4. A quarter of it comes out of the Admin’s pool; the rest is new | 4,800 | 3,600 |
| 5. 30% of the new part of the committee’s points, new, into the Admin’s pool | 4,320 | 3,240 |
| 6. Each reviewer gets an equal part; what can’t be shared goes into the Admin’s pool | 2,742 each, 6 left | 7,200 each |
| **The Admin’s pool has more** | **4,326** | **3,240** |

Nothing is taken from the member.

**Who sees what**

| What | Before it is decided | After |
| --- | --- | --- |
| The work, and who is on the committee | Everyone who can enter the site | The same |
| The time and the reason each reviewer wrote | The committee only | Everyone |
| Questions and answers | The member and the committee | The member and the committee |
| The row in the ledger and the line in the standard table | Not there yet | Everyone |

**The standard table** of a community is the record of its decisions. Nobody writes it by hand. Each line holds the work, the time given, the time the member said, who reviewed it and why. It can be searched, and leads to the tables of other communities. (Appendix A is the first table of the original VGC, with fixed kinds of work. It is not used here.)

**Rules in finer cases**
- All of the committee must write the same time before it is decided *(reading)*. Until then each one can change their answer.
- The Admin can sit on a committee as a person, with one answer like everyone else’s, and is paid into their own wallet *(reading, from what the owner said about contracts in 21.33)*.
- An Admin can’t submit their own work in their own community, because they would choose their own judges. They submit it in another one *(reading)*.
- Nobody can sit on the committee for their own work.
- The member can take the work back until the committee is chosen *(reading)*.
- A reviewer can step out before the decision. The Admin can take off only someone who hasn’t answered yet, so nobody is removed because of their answer *(reading)*. With fewer than two people nothing is decided.
- 0 minutes is a possible answer: nobody gets points, and the line stays in the standard table *(reading)*.
- Nobody can leave the community while a committee looks at their work or while they are on a committee *(reading)*. Work that still waits for a committee is taken back when its member leaves.
- A second tap on “Submit” doesn’t submit the work twice.

**Not built yet:** removing a work after its points were given (the points go back, with a fee); a reviewer who adds someone and shares their own part; messages when it is someone’s turn; a time limit for a committee.

**Checked** with test accounts and made-up members on the server: both examples above to the point, 0 minutes, different answers, stepping out, taking off, leaving, the second tap, and what an outsider sees. No real member has used it yet.

### 21.37 The Space for Work, and One Work with Many Lives in VGC INR

*Added 2026-12-26 (2.245). Live on the private site only. The owner asked for it “in your most creative way”; what is Claude’s reading and not yet confirmed is marked “(reading)”.*

**Settled by the owner:** a work waits until the whole committee writes the same time. There is no time limit.

**The idea**

A work belongs to the person who made it, not to a community. It lives in that person’s own space (the tab “Work”). From there it goes two ways, which never touch each other:

| Way | Layer | What it brings | Who decides |
| --- | --- | --- | --- |
| Review | A community (middle) | Points, for the time the work is worth | The committee of the community the member chose |
| VGC INR | Bottom | Rupees, for what people get from it | The maker sets each price |

A review sets no price, and a price moves no points.

**The space** shows what waits for this person in all communities (to choose a committee, or to say the time), then every work they made and where each one is. A work needs a name, what was done and with what help, and something to show: its own words, a link, or up to 6 pictures. A blog, a story or a recipe can be written there. What is being written is kept on the device until it is saved.

**Which community reviews it**

- The member chooses, each time. For every community they see how many people could review, how many works it has reviewed, and works like this one from its standard table.
- Points belong to the community that gives them. Whoever isn’t a member yet joins with the same button.
- One community has a work at a time *(reading)*. While it waits for a committee, the member can move it to another community or take it back.
- A community with fewer than two people who could review can still be chosen; the page says that the work would wait there until someone joins.
- **Nobody there can judge it:** the Admin sends it back with a reason, which the member reads *(reading)*. This is possible until the first reviewer has answered; after that the committee decides. The member then chooses another community.
- **After the points were given:** the member can take the work out by giving back all the points it earned. They are used up in the common pool, and no hours come back for them (decided 22 December 2026). The committee and the Admin’s pool keep theirs *(reading)*. The work leaves the standard table, the ledger gets one more open row, and another community can review it. The fee for removing covers real cost; for works that are only on the site there is none, so none is asked *(reading)*.
- While a community has a work, the work can’t be changed.

**What a work can become in VGC INR**

| Shelf | Example: a recipe | Example: a keychain | What the maker adds |
| --- | --- | --- | --- |
| Library | People read it | How it was made | A price, or free |
| Market | A jar, ready to eat | People buy one | How many pieces; a price of ₹1 or more |
| Sessions | Cook it together | They make their own | How long, where, a price for each person, or free |
| More | Cooked at their home | Made with their name on it | What it is, in the maker’s own words; a price, or free |

- One work can be on several shelves, and more than once on the same one (up to 12 things).
- A thing can be there **with or without a review** *(reading)*. A reviewed one shows a seal with the community and the time, which leads to the review. The seal shows no points beside the price.
- **Who reads what:** something free is open to everyone who can enter the site. Of something with a price, others see only the beginning (at most 300 letters, and never more than a third), and not its link. The maker, the Admin and the committee read all of it. Works that aren’t in VGC INR also show others only the beginning of their words.
- The maker can change a thing or take it off at any time.
- **Nothing can be bought yet.** Paying comes with the marketplace block.

**Not built yet:** paying; a fee for removing physical work; messages when it is someone’s turn; a reviewer who adds someone and shares their own part.

**Confirmed by the owner, 26 December 2026 (2.246):** review is optional. A thing can be in VGC INR with a price without a review; a reviewed one shows the seal. This settles the “(reading)” on that point above.

**Checked** with test accounts and made-up works on the server: moving, sending back, changing afterwards, taking out with the points and one point short, submitting again elsewhere, all four shelves, who reads what, and the second tap. The rows of the checks were removed. No real member has used it yet.

### 21.38 Work Is Made in VGC INR, in the Form of Its Sector

*Added 2026-12-26 (2.247). **Decided, not built yet.** Until it is built, the general form of 21.37 stays. What is Claude’s suggestion and not yet confirmed is marked “(reading)”.*

**Decided by the owner**

- The work that can be reviewed is so varied that it has to be made in the bottom layer, VGC INR. There each sector (blog, class and so on) has a form with the fields that suit it.
- From there the member can submit it for review. Review stays optional (2.246).
- Another community may have its own third layer, with its own forms. Its committee then gets the work in that community’s format. **The form fills itself in** from what is already known, and the member answers only what is missing.

**How it can work**

| Part | What it is |
| --- | --- |
| One number for each work *(reading)* | Kept in the top layer. The work keeps it in every community, so no two communities can give points for the same work. |
| One short first page *(reading)* | The same in all communities: name, maker, what was done and with what help, time, and a link to the work. |
| The community’s own questions | Filled in where the answer is known. The member answers the rest. |

- A community without a third layer can still review: it uses the first page and the link *(reading)*.
- A sector “Other work” takes what fits no other form, such as cleaning a school garden. Its price can stay empty *(reading)*.
- All communities on this site share the same VGC INR, so today none of them needs another format. The second part becomes useful when a community runs its own copy (21.22), which is not built yet.
- The review itself (choosing the community, the committee, the points, moving, sending back, taking out) stays as in 21.36 and 21.37.
- The forms come from the original VGC (blog, course, item), adapted.

### 21.39 Every Community Has Its Own VGC INR

*Added 2026-12-27 (2.248). Live on the private site only. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Where this differs from 21.37 and 21.38, this section holds.*

**Decided by the owner**

- The bottom layer belongs to a community too. Its points are its own, so the discount they give is paid by its own Admin, from the ₹ discount pool.
- Everyone can buy in it at the full price, members or not, like shopping without a discount code. Only members can use their points there as a discount.

| Who buys a ₹500 lamp in Kosmo Unlimited | Pays | From the Admin’s ₹ pool |
| --- | --- | --- |
| Someone from outside | ₹500 | ₹0 |
| A member who uses no points | ₹500 | ₹0 |
| A member who uses 3,000 points, when 100 points take ₹1 off | ₹470 | ₹30 |

The maker gets the same in all three cases.

**How it works on the site now**

- Every thing in VGC INR stands in one community. The maker chooses it, among the communities they are in as a member or as the Admin.
- One work can stand in several communities, each time as a thing of its own with its own price and its own number of pieces *(reading)*.
- The maker can move a thing to another community they are in *(reading)*.
- Whoever has things standing in a community moves them or takes them off before leaving it *(reading)*.
- The community that reviewed a work and the one where it stands can be two different ones. The seal names the first *(reading)*.
- The page VGC INR shows all communities together, or one at a time. Each thing names its community, and says who pays what. A community’s own page shows how many things stand there.
- The main account joins no community, so it can’t put things in VGC INR. It can look at everything.
- The fixed rules stay without rupees, as before. This is explained on the pages of VGC INR.

**Not built yet:** buying, using points as a discount, and what a sale brings back into the Admin’s ₹ pool.

**For linked communities, later** *(reading)*: the rupees come from the pool of the community that gave the points.

**Checked** with test accounts and made-up communities on the server: no community, one that isn’t there, one the maker isn’t in, two communities for one work, moving, leaving with and without things, a change that names no community, and somebody else’s thing. The rows of the checks were removed. No real member has used it yet.

### 21.40 The ₹ Pool Is the Admin’s Own Responsibility, and One Item in Several Communities

*Added 2026-12-27 (2.249). What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Where this differs from 21.20, 21.37 and 21.39, this section holds for the communities.*

**The ₹ discount pool** *(decided by the owner; the split is not built yet)*

- How much is in the pool is the sole responsibility of the community’s Admin, from their own intention. Nobody forces a refill. The “half and half” of 21.20 is no fixed rule for communities.
- The Admin chooses how what is left of a sale is split between the pool and themselves: 50-50, 60-40, 90-10 or any other way.
- Some Admins will give from their own money, because they want to help their members. Others will put in some at the beginning and let it run out, or will vanish. Both are possible, and it shows what the Admin wants.
- It stays as decided on 26 December 2026: rupees that are in the pool never come out except as discounts.

What is left of a ₹500 sale with ₹30 off is ₹57.69 (21.20):

| The Admin chooses | Into the pool | Kept |
| --- | --- | --- |
| 90% for the pool | ₹51.92 | ₹5.77 |
| Half and half | ₹28.84 | ₹28.85 |
| 40% for the pool | ₹23.07 | ₹34.62 |
| Nothing for the pool | ₹0 | ₹57.69 |

- When the pool is empty, points give no discount there until rupees come in again. They keep all their other uses *(reading)*.
- Every member can see the chosen split, the amount in the pool and when rupees were last added, so they can judge the Admin for themselves *(reading)*. The amount and every addition with its date can be seen today.
- A new split counts for later sales only *(reading)*.
- **Open:** whether VGC, which runs the platform, keeps a part of what is left, or all of it belongs to the community’s Admin.

**The middle layer, in the owner’s words:** it is the USB. On one side it joins work, through review, with points. On the other it joins real things, made by its members, with rupees. VGC gives the Admin a platform to reach people and bring them together.

**One item in several communities** *(live on the private site)*

- A seller can list one item in different communities, because they only want to sell. As with work for review, they are a member of each of them.
- On the form they tick one community or more. Whoever isn’t in one yet joins it with the same button.
- The item has one price and one number of pieces wherever it stands. What is sold in one community is gone in the others *(reading)*. This replaces “each time as a thing of its own” in 21.39.
- The Admin of the community that gave the points pays their discount.
- Before leaving a community, the seller takes it off their items, or takes the items off *(reading)*.

**Checked** with test accounts and made-up communities on the server: no community, one that isn’t there, one the seller isn’t in, two at once, the same one twice, taking one away, leaving before and after, and somebody else’s item. The rows of the checks were removed. No real member has used it yet.

### 21.41 Who Gives the Money Back, the Seller’s Share, and What Stays Private

*Added 2026-12-27 (2.250). What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Where this differs from 21.39 and 21.40, this section holds. Live on the private site; buying itself is not built.*

**The part of VGC**

- VGC, the platform, is only the marketplace. Every purchase is between one buyer and one seller. VGC gives both the opportunity and pays no refund itself. It is not like Amazon, where Amazon guarantees.
- Baroda.app is run by fixed rules that everyone sees. A community is run by a person. A buyer comes because of the Admin and the community, not because of VGC.
- By default the seller answers for everything: that it arrives, and that it is not faulty. How it reaches the buyer is always the seller’s job. This follows the consumer law of the country, India for now.
- Two things must hold everywhere on the platform: **clarity and trust**. Nobody may be in doubt: either someone takes the responsibility, or someone has an assurance.

**The Admin opens VGC INR with a promise**

A new community’s VGC INR is closed. It opens when the Admin has chosen who gives the money back if something doesn’t come, is broken or is not as described, and has confirmed that they stand by it.

| The Admin chooses | A buyer paid ₹500 and the jar arrives broken |
| --- | --- |
| The seller | The seller gives back ₹500 |
| The Admin | The Admin gives back ₹500 from their own money |
| Both, each a part (the Admin’s part from 1% to 99%) | With 30% for the Admin: ₹350 from the seller, ₹150 from the Admin |
| The seller, or else the Admin | The seller gives back ₹500. If the seller doesn’t within 7 days, the Admin does *(the 7 days are a reading)* |

- “Nobody” can’t be chosen, because by law the seller always answers for what they sell. An Admin can promise a buyer more than that, not less.
- The Admin’s part comes from their own money. The ₹ discount pool is never used for refunds *(reading; it follows from 21.29: rupees leave the pool only as discounts)*.
- Everyone can read the promise: on the community, on its shelves and on each thing, with or without points.
- The Admin can change it later. The change is written down for all to see. A thing that is there already, or was asked for before, keeps the promise it was asked under *(reading)*.

**The seller asks, the Admin answers**

As in the original VGC (21.19), where the Admin accepted a proposal, asked for a change or rejected it.

1. The seller fills in the form and chooses one or more communities. For each of them they say how the price is shared: 80-20, 50-50 or any other way, from 1% to 100% for the seller. The page shows it in rupees.
2. The Admin of each community answers: yes; another share, with a word if they like; or no, with the reason.
3. When the Admin asks for another share, the seller agrees, offers another one, or takes it back.
4. The thing stands in a community from the moment both agree there. Until then only the seller and that Admin can see it there.

- The share is between the seller and that Admin. Nobody else sees it, not even members. The server doesn’t send it to anyone else.
- The Admin can take a thing off later, with the reason.
- In their own community an Admin has nobody to ask.
- A free thing also needs the Admin’s yes, without a share. When it gets a price, every Admin is asked again *(reading)*.
- What a seller changes on a thing that is already there (its price above zero, name or description) needs no new yes; the Admin can take it off *(reading)*.
- There is no time limit for the Admin’s answer, as with work for review *(reading)*.

**Each community asks for its own details**

Like work, a thing can need different details in different communities. The Admin writes up to 5 questions of their own. A seller who lists the same thing in several communities fills in the common part once, and answers only what each community asks besides. Buyers see the answers.

**What is private about money** *(decided by the owner)*

| Everyone sees | Only the people concerned see |
| --- | --- |
| How many rupees are in the community’s discount pool now, also before joining | How a price is shared: the seller and that Admin |
| The price of a thing, and who gives the money back | What went in and out of the pool, with dates: its Admin |
| | How the Admin splits what is left of a sale between the pool and themselves: the Admin |

This replaces two things of 21.40: that members see the chosen split, and that they see every addition with its date. It also replaces the public list of pool changes of 21.29.

**No leaving in the middle** *(decided, comes with buying)*

As with contracts, a member can’t leave a community while something they bought or sold there is not yet delivered and settled. Today: a member can’t leave while a thing of theirs stands there. Requests that wait for an answer are taken back by themselves.

**What the law asks of the marketplace** *(for the payments block; from the research notes of December 2026, a lawyer should confirm)*

- That VGC pays no refunds fits a marketplace under the Consumer Protection (E-Commerce) Rules 2020. A marketplace still has duties of its own: show who the seller is and how refunds and delivery work, get the seller’s word that the description is true, name a person for complaints, answer within 48 hours and settle within a month. The seller may not refuse to take back what is faulty, late or not as described.
- The seller’s word is asked on the form since today (“What I wrote is true”). The person for complaints is on baroda.app/contact.
- From 1 January 2027 the seller’s name must stand on the invoice as large as the platform’s.
- With split payments at Cashfree a refund is taken from the seller’s and the platform’s balances in the parts that are set. When a balance is too small, the refund waits. So a promise needs a way to be paid before real money is used. What happens when a buyer goes to their bank is not in the pages found; ask Cashfree.

**Open:** whether VGC, the platform, keeps a part of a sale (as in 21.40); how a complaint about a thing starts and who says that it is faulty.

**Checked** with test accounts and made-up communities on the server (about 70 cases): opening without a choice, without consent and by someone else; asking a closed community; shares outside 1–100%; missing answers; the talk between seller and Admin in every order; who can see a share; changing the promise later; taking off, taking back and leaving; a free thing that gets a price. The rows of the checks were removed. No real member has used it yet. Kosmo Unlimited’s VGC INR stays closed until Wolfpack chooses.

### 21.42 The Seller Always Answers, and a Community With or Without a Marketplace

*Added 2026-12-27 (2.251). What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Where this differs from 21.41, this section holds. Live on the private site; buying itself is not built.*

**The law of VGC INR: the Admin never pays**

- Every sale is between one buyer and one seller, like a contract between a giver and a taker (21.32). The seller makes the profit, so the seller answers.
- When something doesn’t come, is faulty or is not as described, **the seller gives the money back. Always, for every item, in every community.** No Admin can change it, and there are no borderline cases.
- The Admin has no role in a problem with a product or a service. VGC, the platform, has none either.
- The law of the country holds between the buyer and the seller: in India, Indian law.

| Who | Does | Does not |
| --- | --- | --- |
| The seller | Describes it truthfully, sets the price, asks the buyer for what the delivery needs, delivers, gives the money back when something is wrong | |
| The Admin | Brings buyers and sellers together with their own and their community’s reputation; agrees on a share with each seller; pays members’ discounts from the ₹ pool | Deliver, pay refunds, decide between a buyer and a seller |
| VGC, the platform | Gives the place, keeps the rules the same for everyone | Sell, deliver, pay refunds |

This replaces from 21.41: the four choices of who pays a refund, the Admin’s promise and its changes, and the 7 days. What stays from 21.41: the seller asks each Admin with a share; the Admin says yes, asks for another share or says no; the share is private; up to 5 questions of the Admin’s own; the seller’s word that the description is true; no leaving in the middle.

Everyone can read it: one sentence stands on each thing with a price, on the shelves and on each community with a marketplace. The page “Who does what?” lets people try six cases (it never comes, it is broken, the link doesn’t open, a month is missing, someone uses points, can it be sold here) and shows who acts.

**The Admin says it when the community starts**

The form for starting a community asks for name, place and description, and now also: **do you want a marketplace?**

| | Yes, with a marketplace | No, points only |
| --- | --- | --- |
| The Admin also fills in | Rupees for the discount pool, and questions for sellers if they like | Nothing |
| Members can | Work, contracts, points, and buy and sell in the currency of the country (India: INR) | Work, contracts, points |
| Currency | Prices, the discount pool, VGC INR | **Does not exist there**: no shelves, no pool, no amounts; the server refuses rupees and things for sale |
| Shown as | The amount in its ₹ pool | “Points only” |

- Nobody has to approve what the Admin fills in. It is the Admin’s own version of a community, and everyone can read it.
- The server refuses a start without an answer, with a marketplace but without rupees, and with rupees but without a marketplace.
- A community with points only can open a marketplace later, under “Change your choices”, by putting rupees in the pool. An open one can’t be closed, because rupees leave the pool only as discounts (21.29) *(both are readings)*.
- The Admin can change the questions for sellers later. The change is written down for all to see and counts for what sellers add from then on.
- Kosmo Unlimited started before this question existed and has ₹10,000 in its pool. It counts as “not open yet”; Wolfpack opens it with one button.

**Delivery** *(decided, comes with the buying block)*

The seller knows what they sell, so delivery is always the seller’s job, and so is what they ask the buyer for (an address, a size, a date).

| What is sold | When it counts as delivered |
| --- | --- |
| A thing that is sent | The seller arranges the transport. Only when the parcel has reached the buyer can the seller mark it as delivered |
| Something digital | The seller gives an address (a link). The buyer opens it after buying and gets what they bought |
| A subscription | Every part of it, from the first to the last, has to come as promised |

**Open:** how a buyer says that something is wrong, and what happens when the seller doesn’t agree. The Admin and VGC don’t decide it (see above). As with contracts, a fixed rule that both know in advance is needed before real money is used.

**Checked** with test accounts and made-up communities on the server (25 cases): all refusals above, opening later, the questions, listing there afterwards and who can see the share. The rows of the checks were removed. The old columns for the refund choice stay in the database, empty and unused. No real member has used it yet.

### 21.43 The Members Decide About Rupees, the Whole Price Comes Back, and Four Ways to Ask for Something

*Added 2026-12-27 (2.252). What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Where this differs from 21.42, this section holds. Live on the private site; buying itself is not built.*

**From points only to a marketplace: 75% of all members**

People joined a community with points only because of that. So its Admin alone can’t change it.

- The Admin asks the members, with a reason if they like. Each one says yes or no. **75% of all who can vote must say yes**, rounded up; the Admin has one vote like everyone. Example: 12 people → 9 must say yes.
- No answer is not a yes. There is no last day *(reading)*.
- Who can vote: the Admin and everyone who was a member when the question was asked and still is. Nobody can be brought in afterwards to change the result *(reading)*.
- An answer can be changed until the vote is decided. Nobody sees who said what, not even the Admin *(reading)*.
- It ends by itself: at 75% yes the Admin may open the marketplace; as soon as 75% can’t be reached any more the community stays with points only. The Admin can take the question back and may ask again later *(reading)*.
- The result is written down for everyone. The server refuses to open a marketplace without it.
- It is a fixed rule, the same everywhere (rule 54, “votePct”).

This replaces in 21.42: “A community with points only can open a marketplace later… by putting rupees in the pool.” Going back from a marketplace to points only stays impossible.

**A refund is the whole price**

| Example | |
| --- | --- |
| The buyer paid | ₹500 |
| The seller got, with 80-20 | ₹400 |
| The Admin got | ₹100 |
| Something is wrong: the buyer gets back | **₹500, all of it from the seller** |
| So the seller loses | the thing, and ₹100 out of their own pocket |

- The Admin gives nothing back, because the Admin brought buyer and seller together and that work was done.
- The ₹100 is the penalty for the seller. It also stops a trick: a seller who buys their own thing to get the discount, and then cancels, loses money every time.

**Nothing, points, rupees or both**

Whoever puts something on the shelves chooses what they want for it: **nothing** (a gift), **points**, **rupees**, or **both** (the buyer then chooses one of them *(reading)*).

- In a community with points only the choice is nothing or points. The word rupee doesn’t appear there.
- A thing can stand in several communities. Where one of them has points only, its members see the points price alone.
- A thing in several communities has the same points price in each of them; each community’s points are its own *(reading)*.
- The same choice is meant for everything a member can offer: the library, groups, log sheets, paid sessions. The shelves have it now. The others get it when their blocks are built.

**Open:** what happens when the buyer simply changes their mind; a sale to a friend that is never cancelled; an Admin who buys or sells in their own community; how a buyer says that something is wrong (see 21.42).

**Checked** with test accounts and made-up communities on the server (more than 45 cases): who can ask and vote, 3 of 4 is enough and 2 of 4 isn’t, one no of three ends it, someone leaving during a vote, all four prices, a points price never shown as rupees and the other way round. The rows of the checks were removed. No real member has used it yet.

### 21.44 Who Can Join a Community

*Added 2026-12-27 (2.253). What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

The Admin chooses three things when the community starts, and can change each of them at any time under “Change your choices”. Every change is written down for everyone in it.

| Choice | One way | The other way |
| --- | --- | --- |
| Can everyone find it? | **On the list**: it stands in the list of communities | **Not on the list**: only people with the Admin’s own link find it. The link stands on the community’s page for the Admin, with a button to send it |
| Who can come in? | **Open**: anyone joins at once, and can look inside before joining | **Private**: people ask, with a few words if they like, and the Admin says yes or no to each |
| How many people? | **No limit** | **Only so many**, the Admin counted, 2 or more. When it is full, nobody new can join, and the page says so |

- The three are independent: a community can be on the list and private, or off the list and open.
- After a no, a person can ask again. Whoever asked can take it back. A yes when the community is full is refused until the Admin raises the number *(readings)*.
- A number lower than the people already in it sends nobody away. It only stops new ones *(reading)*.
- Two people who come at the same moment for the last place: one gets it.
- **What happens inside a private community, and in one that isn’t on the list, is for its members only** *(reading)*: works, the standard table, contracts, the ledger, the shelves and the talk. Outsiders see its front: name, place, description, Admin, number of members, average rate. So people outside can’t buy there. In an open community on the list, everyone can still look and buy at the full price (21.39).
- A thing that also stands in an open community is seen there as before; the private community isn’t named to outsiders.
- Members can put their work or things only in communities they are in, or can join at once.
- Communities that started before this, such as Kosmo Unlimited, are on the list, open and without a limit, as they were.

**The Admin’s own questions to sellers, explained**

*(added 2026-12-30, 2.283: they are not asked at the start any more, and each can be removed, see 21.72.)*

The owner couldn’t see what the “up to 5 questions” of 21.41 are for. The page now shows it on three examples to tap:

| Community | The Admin asks once | A seller answers, beside the thing |
| --- | --- | --- |
| Food | Is it vegetarian? Until when is it good? | Yes, no onion or garlic. Six months |
| Clothes | Which sizes are there? Can it be washed in a machine? | M, L and XL. No, by hand only |
| Lessons | From what age? Do I need my own instrument? | From 10 years. No, I bring two |

They stay optional, and an Admin can leave them empty.

**Checked** on the server (about 60 cases) with test accounts: the link, asking, yes, no, taking back, full, changes, what outsiders can and can’t read. The rows of the checks were removed. No real member has used it yet.

### 21.45 Where People Talk

*Added 2026-12-27 (2.254). It brings the groups of §7 back, now inside communities. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

A new button at the bottom, **Talk**, with four tabs. Each shows how much is new.

| Tab | What it is | Who writes |
| --- | --- | --- |
| **Admin** | What the Admin tells the community: the message of the day, pictures, a poll. Six faces to react with stand under each message. The vote of 21.43 stands here too | Only the Admin. Members react and vote |
| **Chat** | The general chat of the community, about anything | Every member |
| **Your groups** | All groups a member is in, from all their communities; invitations first | The people in the group |
| **Public groups** | The public groups of all their communities. Below them the private groups, where one can only ask | The people in the group |

- Whoever is in several communities chooses, with one tap, which community’s Admin tab and chat they see.
- Only members of a community read and write there. Whoever leaves a community also leaves its groups.
- A message can have words, up to 4 pictures, or a poll with 2 to 4 answers. Web addresses open.
- Polls and faces show numbers, never names. A vote can be changed. What the others chose is shown once one has voted too *(reading)*.
- Everyone can remove their own message. The Admin of a place can remove any message there: the Admin of the community in its chat, the Admin of a group in that group *(reading, close to §7)*.

**Groups, as in §7**

- Any member can start a group in a community they are in, and is its Admin. Name and kind stay; description and photo can be changed.
- **Public**: every member of the community can read it, and joins at once.
- **Private**: the name, the description and the number of people are visible to the community, what is said only to the group. One comes in by asking or by an invitation.
- Its Admin says yes or no, invites, takes people out (they come back only by invitation), and can make someone else Admin.
- An Admin who wants to leave first makes someone else Admin. Closing takes 24 hours and can be stopped until then; a group with nobody else in it closes at once.
- The Admin of the community can’t read a private group they aren’t in *(reading)*.

**Not built yet:** Co-Admins, comments under a message, moving pictures, videos and files (all in §7); messages by email or on the phone when something is new. New messages appear by themselves only while the page is open. **Before anyone outside the four can come in:** a way to report a message, and the protection of children who talk with adults.

**Checked** on the server (about 100 cases) with test accounts: who can read, write, react, vote and remove in each place, two taps on “send”, every step of a group, leaving a community. The rows of the checks were removed. No real member has used it yet.

### 21.46 The Vote Opens the Marketplace by Itself, or Closes for Good

*Added 2026-12-27 (2.255). It replaces the parts of 21.43 named below; the rest of 21.43 stays. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

A community with points only gets a marketplace in one way:

1. The Admin asks the members. Nobody else can start it.
2. Every member answers yes or no, the Admin too, and can change the answer.
3. As soon as **75% of all members** have said yes, the marketplace **opens by itself**. The Admin does nothing more.

| | Until now (21.43) | From now on |
| --- | --- | --- |
| Who opens it | The Admin, after the vote | It opens by itself |
| How long | Until 75% can’t be reached any more | No last day: it stays open |
| Who counts | Those who were members when it was asked | Everyone who is a member at that moment; who joins later can vote too *(reading of “total members”)* |
| The Admin changes their mind | Takes the question back, can ask again | **Closes it for good.** The community stays with points only, and the question can’t be asked again |

**Example.** A community has 12 members, so 9 must say yes. After four weeks there are 8. One more says yes, and at that moment VGC INR opens. Or the Admin closes the vote before; then everyone reads “The vote about a marketplace is closed for good”, and nothing changes.

- No answer is not a yes. When someone leaves, 75% is counted again from those who are still there; that too can be what opens it.
- The discount pool is empty at first, because how much is in it is the Admin’s own affair (21.40). Until the Admin adds rupees, members pay the full price *(reading)*.
- A marketplace that is open can’t be closed again (21.42).

**Confirmed by the owner (2.255):** things inside a private community are only for its members, so nobody from outside buys there (21.44).

**Checked** on the server with test accounts: asking, voting, changing an answer, a member who joins during the vote, opening at exactly 75%, opening because someone left, closing, and that nobody can ask or vote after that.

### 21.47 Everything the Original Groups Could Do

*Added 2026-12-27 (2.256). It adds to 21.45 and takes §7.5 and §7.8 as the measure. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

**What a message can carry.** The same in the Admin’s messages, in the general chat and in every group:

| | What it does |
| --- | --- |
| **Photo** | Up to 4. A tap makes it large |
| **GIF** | The address of one from GIPHY or Tenor, or one from the phone |
| **Video** | The address of a video on YouTube or Vimeo. It plays inside the chat after a tap. A video address written in the words plays too |
| **Link** | The address of a page, with a title and a few words if one wants |
| **File** | Word, Excel, PowerPoint, text or a picture, up to 10 MB |
| **Poll** | 2 to 4 answers |

- Words can stand with each of them. One message carries one of these at a time.
- **Comments** stand under a message, on a page of its own. They are words only. The Admin’s messages have faces and polls but no comments *(reading of “reactions and voting”, 21.45)*.
- **Tagging:** @ and the first letters show the people of that place. Whoever is tagged is told on the Talk page, and so is whoever gets a comment. It goes away once it is read.
- Long messages are folded; “See more” opens them.
- **Co-Admins** (§7.5): the Admin of a group chooses them. They let people in, invite, take people out, remove messages, and change photo and description. Only the Admin closes the group, hands it over, chooses Co-Admins, and invites someone again who was taken out.

**The groups of baroda.app**

- The 9 groups that are open there were copied: 3 public and 6 private, with their people and their Admins, 52 messages, 7 comments, faces and votes. The order and the dates are the original ones. A tenth group was closed by its own Admin and was not copied.
- They stand under “From baroda.app” and belong to no community yet *(reading)*. Everyone who can come to this site sees their names, as on baroda.app. A public group can be read and joined by everyone here, a private one only read by its own people.
- Nothing was changed on baroda.app. What is written there from now on does not come over by itself; the copy can be run again and then brings only what is new.

**Not brought back yet:** PDF and ZIP files (they need a setting at the service that keeps the files), sharing a thing from the shelves as a card, paid group sessions, messages by email or on the phone, complaints to VGC Admin about a group.

**Checked** on the server with test accounts (about 90 cases): every kind of thing and wrong addresses, comments, tags, Co-Admins, groups with and without a community. The copy was compared with the original in numbers, group by group, and is complete.

### 21.48 Five Percent of the Members Can Hide a Message

*Added 2026-12-27 (2.257). A new fixed rule, the same in every community. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

There are two ways for a message that does not belong in a community:

1. **The Admin removes it.** It is gone for everyone.
2. **The members report it,** for example when the Admin is not there or does nothing. When **5% of all members** have reported it, the system hides it by itself.

A hidden message is not gone. The Admin still sees it, and **only the Admin can show it again**.

| Members | Reports that hide a message |
| --- | --- |
| up to 20 | 1 |
| 21 to 40 | 2 |
| 100 | 5 |
| 1,000 | 50 |

A part of a person counts as a whole one. So in a small community one report is enough.

- Every message can be reported once by each member: chat, groups, comments, and what the Admin tells *(reading of “every post”)*. A report can be taken back as long as the message isn’t hidden.
- Nobody is told who reported *(reading)*.
- The writer still sees the own message, with the note that it is hidden *(reading)*.
- The Admin is told on the Talk page. When the Admin shows the message again, that decision stands, and further reports don’t hide it *(reading)*.
- In a public group the 5% are counted from the whole community, because everyone can read it. In a private group, and in the groups from baroda.app, they are counted from the people in the group, because nobody else can read it *(reading)*. There the Admin of the group decides, in a public group also the Admin of the community.
- A Co-Admin can remove a message but can’t show a hidden one again.

**Checked** on the server with test accounts: 1 and 2 reports among 26 people, taking a report back, who still sees it, who can show it again, comments, groups, and that the Admin is told.

### 21.49 The Writer Is Told When a Message Is Hidden

*Added 2026-12-27 (2.258). It adds to 21.48. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

When the members’ reports hide a message, its writer is told at once: **“Your message is hidden: members reported it”**, with the name of the place. A tap opens the message, and there it says that only the writer and the Admin still see it.

- The same holds for a comment, for a message in a group, and for what the Admin wrote.
- This notice stands before all others, and it stays in view until it is opened, in every tab of the Talk page *(reading)*. Before, notices stood above the messages, and a chat opens at the newest one, so they could be missed.
- The writer isn’t told who reported it, and not how many *(reading)*.
- When a message is removed by the Admin, the writer isn’t told yet.

**Corrected at the same time:** after removing a message, the app said by mistake that members had reported it.

**Checked** on the server with test accounts (18 cases): the writer, the Admin and the one who reported, a message, a comment, the Admin’s own message, opening it, showing it again and removing it.

### 21.50 When the Admin Goes Silent, the Members Choose an Admin

*Added 2026-12-27 (2.259). It adds to 21.22 (the Admin of a community), 21.36 (work for review) and 21.45. Where an earlier part says that only the Admin can do something, this now means the Admin of that moment, and nobody while a vote for an Admin runs. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

**The question (owner, 27 December 2026):** an Admin leaves, but the community is still active. Starting again elsewhere would be unfair to its members. The name of a community can never change, because every row of its ledger carries it. Its Admin can: each row says who was the Admin on that day, so a new Admin is simply one more row.

**1. What counts as silence**

- Only one thing: a work that a member submitted for review waits **30 days** without an answer from the Admin. An answer is choosing the committee (at least two people), or sending the work back.
- Not adding rupees to the discount pool is never silence. An Admin who answers in time can’t be voted out.
- If someone leaves a committee and fewer than two are left, the work waits for the Admin again, from that day *(reading)*.
- A new Admin starts with the full 30 days, also for work that waited before *(reading)*.

**2. The warning**

- The Admin sees how many days are left, on the home page, in “Your work”, on the page of the community and on the work itself. The one who submitted the work sees it too.
- **7 days before the end** an email goes to the Admin. When the vote opens, a second one *(reading: the emails)*.
- The site has no program that runs at night. The email goes out, and the vote opens and closes, when anyone next opens the site after that moment. The 7 days of the vote always count in full from its real opening.

**3. The vote**

- It lasts **7 days**. Each person has one vote and can change it until the end.
- **Stand:** “I want to be the Admin”, with a few words if they like. That is their own vote too. **Or choose** someone who stands. Nobody can be chosen who hasn’t said that they are willing.
- **Who can vote and stand:** the last Admin, and everyone who was a member before the work began to wait *(reading: so that nobody lets in friends for the vote)*. Someone who already runs another community can vote, but not stand, because a person can be the Admin of only one.
- Once the vote is open, an answer to the work comes too late. The last Admin can stay only by standing and winning.
- While it runs, **nobody acts as the Admin** *(reading of “contest election to reinstate his power”)*: nobody chooses a committee, answers sellers or people who want to join, changes the settings, adds rupees, writes the Admin’s messages or spends from the Admin’s pool. Everything between members goes on, and so do committees that have begun and what is already in escrow.
- Everyone sees who stands and how many have voted. How many votes each one has is shown only at the end. Who chose whom is never shown to anyone *(reading, as in the other votes)*.

**4. The end**

- **Whoever has the most votes is the Admin.** No share of the members is needed; one vote is enough if it is the only one.
- With the same number of votes, it is **whoever stood first** *(reading: a fixed rule known in advance, because nobody stands above a community to decide it)*.
  - *(added 27 December 2026: confirmed by the owner in his own words, "whoever stood first wins".)*
- If nobody stands, 7 more days begin, and then everyone who is a member by that day can vote and stand *(reading)*.
- The result stays on the page of the community for 14 days *(reading)*.

**5. What passes to the new Admin, and what doesn’t**

| Stays with the community, now in the new Admin’s hands | Stays with the last Admin |
| --- | --- |
| The name, the ledger, the standard table, the common pool | Their own wallet, with all its points |
| The Admin’s pool | The day they joined, so their personal rate stays the same |
| The discount pool: the rupees still leave it only as discounts | Contracts they gave from their own wallet |
| Contracts paid from the Admin’s pool, also those that are running | Drafts they had begun, now for their own wallet |
| What was agreed with each seller | Their place as a member |

- The ledger gets an open row, for example: *“The members chose Meera as the new Admin, with 5 of 9 votes. Until then it was Arun.”* Every row before it keeps the name of the Admin of that day.
- Money is private (21.41): the new Admin sees how much is in the discount pool, but not what the last Admin put in, and when *(reading)*.
- The new Admin’s own work that waited for a committee here goes back to them, because an Admin chooses the committees. Things they had offered to this community stand at once, because there is nobody left to ask *(reading)*.
- If the last Admin wins, everything stays as it was, and the 30 days begin anew.

**6. Told beforehand**

- **Whoever starts a community** reads it before accepting the rules: a card “If you go silent, your members choose an Admin”, where they can move the day from 1 to 37 and see what happens. The line they accept says it too.
- **Whoever joins** finds the same behind “What if the Admin goes silent?”. Whoever submits work reads it above the button.
- **The fixed rules** have three more, at the end of “Running a community”: *An Admin who goes silent can lose the place*, *The members choose the Admin*, *A new Admin gets the place, not the wallet*. There are 58 now.

**An example.** Meera’s community has 12 members, and Arun is the Admin. On 1 March Ravi submits a table he built. Arun doesn’t answer. On 24 March an email warns Arun: 7 days are left. On 31 March the vote opens. Meera stands, Kiran stands, and Arun comes back and stands too. After 7 days Meera has 5 votes, Arun 3, Kiran 1, and three people didn’t vote. Meera is the Admin. Arun keeps the points in their own wallet and is a member. Ravi’s table now waits for Meera, who has 30 days.

**Not built:** an Admin who wants to hand over by choice, and someone who stands in for an Admin on a journey.

**Checked** on the server with made-up communities: the clock and what stops it, an answer that comes too late, the warning, who can vote and stand, changing and taking back a vote, nobody standing, the same number of votes, the last Admin winning again, and everything that passes to a new Admin. The email was sent once to the test address of the mail provider. No real community has had such a vote yet, and no real work was waiting on that day.

### 21.51 Log Sheets: the Admin’s Own Item, With Free Widgets

*Added 2026-12-27 (2.260). It brings back the log sheets of the original VGC (2.139 and 2.141) with all their options, and adds widgets. In the original a member paid VGC Admin; here each community’s own Admin sells it. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

**The idea (owner, 27 December 2026):** a member wants to collect something in columns and rows: hours, a habit, attendance. For that they get a **log sheet**. What the columns add up to is shown in **widgets** on the member’s Home. Not every Admin can build something of value for their members, so every Admin has this one item from the first day, ready to sell.

**1. Two things, one price**

| | Log sheet | Widget |
| --- | --- | --- |
| What it is | Columns and rows, where people write | A picture of what the rows add up to |
| Price | What the Admin asks | **Always free**, as many as one likes (30 at most) |
| Who has it | The member who got it | That member, and whoever writes in the sheet |

- Writing in a sheet is free too. Only the one who gets the sheet pays, once.
- A member gets **as many sheets as they need**, one for each thing they want to write down. Each one is paid for separately.

**2. The Admin sells it, as their own item**

- It belongs to the third layer, VGC INR, and stands on the shelf “More” of the community, and on the community’s own page.
- The Admin asks for nothing, points, rupees or both, and can change the price or take the item off the shelf at any time. A community with points only never sees rupees.
- What is paid goes to **the Admin personally**: the points go into their own wallet, not into the Admin’s pool.
- The ledger gets a private row, for example: *“Vishal bought a log sheet from Wolfpack for 600 points.”*
- The Admin makes sheets for themselves for free.
- Rupees can’t be paid yet, as everywhere in VGC INR. If the Admin asks for both, a member can pay in points today; if only for rupees, nobody can get one until payments open.
- Only members of the community can get one for now, because the people on a sheet are members of that community *(reading)*.
- The price belongs to the place of the Admin: if the members choose a new Admin (21.50), sheets are sold by the new one from then on, at the same price until it is changed. Points paid before stay with the last Admin. While members are choosing an Admin, no sheet is sold *(reading)*.

**3. The sheet, with all options of the original**

- A name, and a few words about it. A first and a last day, at most 366 days, and the days of the week.
- **Any time**, or **rounds** that open and close at set times. A round that nobody signed shows as missed.
- How often one person can sign: once in each round, once a day, or as often as needed.
- Up to six columns: a number, one choice, several choices, yes or no, words, a day, a photo or file; also a heading or a picture between them. Without a column, people only sign.
- Who writes in it: only the member, people they add, or every member of the community.
- Who sees it: only those on it, or every member, like the paper on the door. **A private sheet is private from the Admin who sold it too.**
  *(added 2026-12-28, 2.277: there is a third choice, “each one sees only their own line”, see 21.66.)*
- Rows can be seen as a table with the sum of each number, day by day as in the original, and by person. Whoever got the sheet can strike a row out with a reason. It stays visible, crossed out, and no longer counts.
- Later one can change the name, the people, who sees it and who writes in it, and close it or open it again. Days, times and columns stay as they were bought.
- A member who has an open sheet in a community closes it before leaving *(reading)*.

**4. Widgets**

- Made from a column or from the signatures: a total, a goal, an average, the highest, day by day, split by a choice, how often each choice, days in a row, a calendar, rounds done and missed, how many signed, who signed how often, the latest words.
- Today, this week (from Monday), this month, or from the start; one’s own rows or everyone’s.
- The site suggests widgets that fit the columns, already filled with the real rows. One tap puts one on Home.
- **Seen only by whoever got the sheet and by those who write in it.** Each has their own. Whoever got the sheet can also put one on the Home of everyone they added; if it counts “only mine”, each of them sees their own number, and each can take it off *(reading)*.
- Someone who may no longer write in a sheet loses its widgets.
- They stand **at the top of Home**, because this is what members look at most. Above them is only what can’t wait: a round that is open now. Whoever has none sees an example that they can tap.

**5. To try before paying**

- The page of the log sheet has four examples: study hours, attendance, cleaning, a habit. Each tap writes a row, and the widgets move. Any of them can be the beginning of one’s own sheet.

**An example.** Wolfpack asks 600 points for a log sheet. Vishal gets one for his study hours, with the columns Subject and Hours. 600 points go from his wallet to Wolfpack’s. On Monday he writes “Maths, 2”, on Tuesday “English, 1.5”. His Home shows “3.5 of 12 hours this week”, “2 days in a row” and how much of it was Maths. Later he needs a sheet for his class of ten, and gets a second one. The ten sign for free, and each of them sees their own days on their own Home. Wolfpack sees neither the subjects nor the hours.

**Checked** on the server with made-up people: price, buying once and with the same request twice, too few points, an old price, every wrong form, signing in and out of rounds, missing answers, who sees what, all kinds of widgets against the same rows, striking out, adding and removing people, closing, leaving. No real log sheet has been bought on the private site yet. The two sheets on baroda.app were not touched.

### 21.52 The Library: Blogs, Likes, Volumes

*Added 2026-12-27 (2.261). It brings back the Library and the blogs of the original VGC (2.106, 2.107, 2.140 and the parts before them) with their options, in the new framework of communities. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

**The idea (owner, 27 December 2026):** the whole framework of the blogs comes here, with the blogs and what belongs to them. Nothing is published by the move. Each owner decides about each blog: a review for points, a place in the Library, both, or neither.

**1. The old blogs**

- 186 blogs of baroda.app were copied with their titles, words, pictures, shelves, tags, likes, dislikes, comments and readers. **Only the owner sees them.** The originals on baroda.app stay as they are.
- Each one shows what it was there: published, a draft or taken down, the points it got there, and what it cost in tokens. Points got there stay there; none came along.
- The 48 blogs that their writers had abandoned stay behind *(reading)*.
- A blog that was sold on baroda.app still says who wrote it and who owns it.

**2. Writing a blog**

- A blog needs a title and words, nothing else. Unsaved words are kept on the phone until they are saved.
- “Saved” is not “published”. A new blog is private, as the old ones.

**3. A review gives the points**

- A blog is sent to a community like any other work (21.36). Its **review committee** decides the time, and so the points. An Admin alone gives nothing.
- The writer can also say how long a blog like this *should* take, as in the original. The committee sees that, the time it did take, and the points it already got on baroda.app *(reading)*.
- Only the one who wrote a blog gets points for it. Whoever bought it can’t send it to a review *(reading)*.

**4. A place in the Library**

- The owner chooses the main shelf and the sub-shelf, and if they like a sector, tags and a line about it. Comments can be open or closed. All of it can be changed at any time.
- Then the communities, and what they want for it: **nothing, points, rupees or both** (21.43). The Admin of each community is asked, as for everything in VGC INR (21.41).
- Blogs that cost tokens in the original now cost **rupees**. One token was ₹10, so 5 tokens are suggested as ₹50; the owner can change it.
- Whoever hasn’t paid reads the beginning. Paying with points opens all of it at once and for good, and every point goes to the owner. The ledger row is private to the two. Rupees can’t be paid yet, as everywhere in VGC INR.
- Whoever paid keeps reading, even when the blog leaves the shelf. After the first sale its words can’t be changed and it can’t be thrown away *(reading)*.
- Each community has its own Library; all of them together stand in one place, with shelves, new ones, the most read, an index of authors and tags, and a search. A community with points only is a place of its own, without rupees.

**5. Likes and dislikes give points**

| First answer of a member | The reader gets | The blog’s owner gets |
| --- | --- | --- |
| Like | **10** | 5 |
| Dislike | **10** | 2 |

- The reader’s 10 and 10 are the owner’s decision. The 5 and 2 for the one who owns the blog are the numbers that the program of the original used *(reading)*.
- **Each Admin can change all four numbers for their community, and 0 switches one off.** They are shown on the community’s page and before one joins a private one, and every change is written down there.
- The points come out of the **Admin’s pool**, so every member can read the rows. If the pool has too few, the answer still counts and nobody gets points *(reading)*.
- Once for each reader and blog. Changing one’s mind is allowed and gives nothing new.
- Only members who can read the whole blog can answer, and never on their own. If the Admin answers, the owner gets their part, but the Admin gets none, because the pool is the Admin’s *(reading)*.

**6. Comments, saving, reports**

- Members comment, and take back their own comments. Everyone can save a blog for later.
- Members can report a blog: spam, offensive, misleading, copied, or something else in their own words. The rule of the chats counts here too (21.48): when **5% of the members** report it, it is hidden in that community by itself, and only the Admin can show it again. The owner is told, and reads why, but never who said it *(reading: the same 5% for blogs)*.

**7. Volumes**

- A volume is a book made of one’s own blogs, with a cover, an order and one price. Whoever buys it also reads the chapters that come later.
- A blog must stand in the Library before it can be a chapter, and is in one volume at most. After the first sale the price stays and no chapter is taken out; more can be added.
- Volumes are not reviewed; their blogs are, one by one *(reading)*.

**8. Selling the blog itself**

- Not the right to read it, but the blog. Its owner offers it to a member, or a member asks for it, inside a community both are in. Nothing is paid until the other one says yes. For now with points; rupees when payments open.
- Then it comes off all shelves, and the new owner decides what happens with it. The writer stays named and keeps the points they earned with it.
- Not while a community reviews it, and not while it is a chapter.

**9. What the owner hears**

- A new comment, a sale, an offer, an answer, hidden or shown again: under “New” in “Your blogs”, and as a number on Home.

**An example.** Vishal opens an old blog that cost 5 tokens. He sends it to Kosmo Unlimited, and the committee says it is worth 1 hour: 12,000 points. Then he puts it in the Library there for ₹50 or 600 points. Sneha pays 600 points; they go to Vishal, and she reads all of it. She likes it: 10 points for her and 5 for him, from Wolfpack’s pool. Wolfpack thinks likes shouldn’t give points and sets them to 0. From then on people can still like a blog, but nobody gets points for it.

**Left out, and why:** tickets for more reviews (nobody waits in a queue any more); giving a blog up to VGC Admin (one takes it off the shelf or throws it away); blogs inside courses and sessions (they come with the classes); pages for people without an account (the site is private; a link can be copied).

**Checked** on the server with made-up people: writing, shelves, both kinds of price, votes with a full and an almost empty pool, switching them off, comments, reports up to 5% and back, buying once and with the same request twice, an old price, volumes and their chapters, selling, leaving. All 186 copies were compared with their originals: the same words, and none of them published. No real blog has been put in the Library, reviewed or bought there yet.

### 21.53 The Academy: Seminars, Workshops, Courses, Coaching and Tests

*Added 2026-12-27 (2.263). It brings back the education part of the original VGC (section 12 and its later changes, 2.72 to 2.100) in the new framework of communities. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

**The idea (owner, 27 December 2026):** build it as proposed, but not under the name “classes”, which sounds as if it were for children only. Professional seminars belong here too, so the words must be wide.

**1. The names**

- The whole part is called **the Academy** *(reading)*, beside the Library and the Market.
- Whoever offers something picks what it is, or writes their own word:

| Family | What it can be |
| --- | --- |
| Listen and discuss | seminar, webinar, lecture, talk, panel discussion, conference, meetup |
| Learn by doing | workshop, masterclass, training, bootcamp, demonstration |
| Step by step | course, class, tuition, exam preparation, certificate programme |
| One to one, or a few | coaching, mentoring, consultation, study circle |
| Tests | quiz, test, exam, assessment, practice paper, certification test, challenge, skill check |

- The pages use the words that go with it: a seminar has a speaker and attendees, a workshop a facilitator and participants, a class a teacher and students, coaching a coach and clients. Where one word must fit all, it is **host**, **participant** and **session**.

**2. A programme is a window; its sessions are what people book**

- A programme has a name, what people take home, more about it, pictures, a shelf and tags. It has **no price**.
- The **Admin of each community** is asked once whether it may stand there (21.41). The Admin doesn’t judge what is taught, and has no part in what happens between host and participants. After that the host adds dates freely.
- A **session** has its day and time, a place (online, in person or both), a number of seats and its own price: **nothing, points, rupees or both**. Rupees can’t be paid yet, as everywhere in VGC INR.
- The host’s own blogs and tests can come with a seat, and are then free for whoever has one.
- Once a date is there, its day, place, seats and price stay as they are, because people book exactly this. What it covers can be changed until it starts. The host can always cancel, and must say why.
- Followers of a host hear of every new date.

**3. A seat and its points**

- The host chooses: seats go to whoever is first, or the host says yes to each. Then the host answers **within 24 hours**; if not, the points go back.
- The points of a seat are **held**: nobody can spend them. They go to the host **2 days after** the session, all of them.
- They go back by themselves, without anyone deciding, when:
  - the host says no or doesn’t answer in 24 hours,
  - the host cancels,
  - the host never starts it before its planned end,
  - within the 2 days **more than half** of the people with a seat say that it did not take place *(reading)*. Someone who showed their code at the door can’t say that.
- Someone who can’t come, or wasn’t happy, asks the host for the points back. The host may give them back, for one person or for all. Nobody else decides.
- Members of its communities pay with points. A free seat is open to everyone who can see it.

**4. The day itself**

- The host starts it, at the earliest one hour before. Whoever has a seat can open the link from one hour before; opening it counts as being there.
- In person, each seat has a code of 4 numbers to show at the door. The host can also tick people off in the list.
- It ends when the host ends it, or 4 hours after its planned end.
- For people with a seat: what to bring, links and slides, updates and homework from the host, and questions with the host’s answers.
- Afterwards participants give the host stars and words, and the host gives each participant stars. Stars give no points.

**5. Tests**

- The nine kinds of questions of the original: one right option, several right options, true or false, exact words, a number, gaps, matching, order, and a written answer. Pictures, model answers and explanations as before.
- The maker says how many minutes there are, when it opens and when the answers come out, or leaves it open at any time.
- **Marks only**, or **points to win**. For points, the maker puts them up from their own wallet: the points of the test times the number of people who can win. Everyone wins what they score, rounded down. **What a person doesn’t win goes back to the maker at once**, and places nobody used go back when the test is taken off.
- A test can cost something too. That price is held until the person begins.
- Everyone takes a test **once**. What is written is kept while writing, and handed in by itself when the time is over.
- The maker marks written answers. What isn’t marked **3 days** after the answers come out counts as right *(reading)*, so nobody waits for ever.
- When the answers are out, everyone who took it sees the best, with ranks. Someone who takes it later can still win points, but has no rank.
- The maker can open another round, once all papers of the last one are marked. Once someone has taken it, the questions stay; a copy can be changed.

**6. What it shares with the rest**

- A programme or a test can also be sent to a committee for review (21.36), and earns points for the work of making it.
- Members can save, follow and report. The 5% rule counts here too *(reading)*.
- What waits for someone stands on Home, in “Your work” and in the Academy: a session that is on or starts soon, seats to answer, papers to mark, stars to give.
- Each community has its own Academy; all of them together stand in one place. A community with points only is a place of its own, without rupees.

**7. The old courses and tests**

- 7 courses and 9 tests of baroda.app were copied to the people who made them. **Only they see them.** Cancelled ones stay behind *(reading)*. No student’s name, seat, paper or mark was copied, and no points came along.
- An old course shows the sessions it had, and each can be used again with a new date.

**An example.** Sneha offers a seminar, “Tax for shop owners”, in Kosmo Unlimited, with 12 seats for 600 points each. Vishal takes a seat: 600 of his points are held. The seminar takes place on Monday; on Wednesday the 600 points are Sneha’s. If she cancels, or simply never starts it, he has his 600 points back without asking anyone. She adds a skill check worth 100 points for up to 10 people, and puts up 1,000 points. Vishal gets 82: these 82 points are his, and 18 go back to Sneha.

**Left out, and why:** tokens and the share of VGC; the approval of each course by VGC Admin and their decision about complaints (fixed rules take their place); a price for a whole course (the owner took it away in 2.93); a picture code to scan at the door (4 numbers do the same); pages for people without an account (the site is private).

**Checked** on the server with made-up people: every way a seat can end, more than half and exactly half saying it did not take place, codes, stars both ways, all nine kinds of questions, papers on time and late, unmarked answers after 3 days, a second round, one test in two communities, a paid test, tests and blogs that come with a seat, leaving a community. The points added up every time. All pages were looked at on a small phone, a phone and a computer with made-up data. No real person has offered, booked or taken anything yet.

### 21.54 The Marketplace: One Thing or a Shop, Four Ways to Pay, Fixed Days

*Added 2026-12-28 (2.264). It brings back the marketplace of the original VGC (section 6 and its later changes) in the new framework of communities. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

**What the owner decided (28 December 2026)**

- The entire framework of the original comes back. The differences: it belongs to a community; the seller names the price in rupees; the buyer pays through Cashfree, which splits the money as the seller and the Admin agreed.
- A problem with a thing or a service is between buyer and seller. The seller settles it from their own pocket. VGC takes a share of the sale and gives a discount through points, nothing more.
- Who has no points pays the full price.
- Whatever anyone sells, also the Admin as a member: nothing, points, rupees or both. Only contracts are in points alone (0 is allowed), never in rupees.
- Nobody but buyer and seller holds a deposit.

**1. What can be sold**

| How it is paid | What it can be | Examples |
| --- | --- | --- |
| Once | a thing to keep, a thing to borrow, a digital thing, access for always, a job, a pass, a ticket | birthday cake, camera for 3 days, exam notes as a PDF, AC repair, 7-day gym trial, day trek |
| Subscription | it comes again and again; each period is paid ahead | milk every morning, daily car wash |
| Agreement | a signed paper for a fixed time, with a payment on every date | shop or home for 11 months, car on lease |
| By use | a pack of uses, or each use by itself | 10 dance classes, computer by the hour |

- Someone sells **one thing**, or opens **a shop** with its own name, front, logo, opening hours and sections. In a shop everything is paid in the same way.
- The form goes step by step, shows examples at every step and keeps a draft. At the end the seller sees it as a buyer will.
- The Admin of each community is asked once, for the thing or for the whole shop, as everywhere in VGC INR (21.41). What is added to a shop later stands where the shop stands, with the share agreed for the shop *(reading)*.
- The seller writes the questions a buyer must answer (an address, a size). Only the seller reads the answers.

**2. Paying**

- Rupees: everyone can buy at the full price. Members can use points as a discount (21.29, 21.39). The rupees taken off come from the Admin’s pool; the points used go to the common pool once the seller is paid.
- Points: only members. All of them go to the maker.
- Several things of one seller can go into one cart. The discount of each is worked out from what the ones before it left in the pool.
- If the discount became smaller since the buyer looked, the order isn’t taken quietly: the buyer is told and looks again.
- **Until payments open, an order in rupees is practice**: every step can be tried, but no rupees and no points move, nothing leaves the pool and no stock goes down. The pages say so. Orders in points are real.

**3. The fixed days** *(reading)*

The owner’s rule (28 December): “We need to design the system with rules, and the entire thing will work as per the rule, predefined rule.” These are the days:

| What | How long | If nothing happens |
| --- | --- | --- |
| The seller says yes, and by which day it comes | 7 days, or until the day it must come if that is sooner | everything goes back to the buyer |
| It comes | 30 days at most, as the seller promised | the buyer can cancel at once; 7 days after the last day it goes back by itself |
| The buyer looks at it | 3 days after it came | the seller is paid |
| Something is wrong: the seller answers | 3 days | everything goes back to the buyer |
| The seller puts it right | once, within 7 days | the buyer can say it is still wrong; then only the whole price is left |
| A thing must go back first | 7 days to send it, 7 days for the seller to say it came | not sent: the seller is paid; not answered: the buyer has the money back |

- There is **no “I refuse” button** for the seller. They put it right, or give back the whole price, also the part the Admin got.
- Nobody judges. So that this isn’t misused, each side sees the other’s record: how often they sold or bought well, and how often money went back.
- Until everything is over, what was paid waits. A payment in rupees waits 45 days at most.

**4. What comes again and again** *(reading, except where the owner said it)*

- **Subscription:** the next payment shows 3 days before. Not paid 7 days after it is due, it ends. Either side can stop it, and what is paid runs to its end. The seller is paid 3 days after each period. Groups with a fixed number of places meet with a code of 4 numbers.
- **Agreement:** the seller adds the paper, both sign, then the first payment is due. A payment may be late by 1 day (weekly), 2 days (every two weeks) or 7 days (monthly). It ends earlier only if both want it. The deposit goes from hand to hand; VGC only shows what both marked. Both can keep photos from the beginning and the end.
- **By use:** a pack has a code the buyer says when they use it. A use written down without the code can be struck out by the buyer within 3 days. Where each use is paid by itself, the seller writes it down, the buyer pays, and it starts.

**5. Around it**

- Every order has its own page: where it is, what comes next and until when, what both agreed on, all payments. What was agreed stays as it was, also if the seller changes the thing later.
- Buyer and seller write to each other there. Nobody else can read it.
- Afterwards the buyer gives stars, and the seller can answer.
- What waits for someone stands on Home, in their own space and in the Marketplace, with the last day.
- Finding: words, kind, way to pay, price, stars, one community or all of them. 5% of the members can hide a thing by reporting it, as with blogs (21.52).
- In a community with points only, no rupee sign appears anywhere, also not on what someone sells elsewhere.

**6. The Admin’s record of the discount pool** (owner: “that is for admin of the community only”)

Per thing: how many rupees it took from the pool, how often and for how many points. It doesn’t say who bought it. Practice orders are marked as practice.

**An example.** Sneha sells a birthday cake for ₹500 in Kosmo Unlimited; she keeps 80%. Ravi orders it and uses points worth ₹108, so he pays ₹392. Sneha says yes and brings it on Tuesday. Ravi says nothing until Friday: Sneha gets ₹400, the Admin ₹100. Of this ₹500, ₹108 came from the pool. Had the cake been broken, Ravi would have said so by Friday. Sneha brings a new one within 7 days, or he has his ₹392 and his points back, and the pool its ₹108.

**7. The Academy, confirmed** (the owner’s answers to 21.53): the name is fine; hiding at 5% is fine; that cancelled courses were not copied is fine. “More than half say it did not take place” and “3 days to mark” must be fixed rules, known in advance: “We will look into it.” They stay as they are until then.

**Left out, and why:** tokens; VGC Admin as the judge of complaints (fixed days take the place); deposits held by VGC; the invoice of VGC and the seller’s bill (they belong to the payments part).

**Checked** on the server with made-up people: all ten ways of selling, every end an order can have, several things in one purchase, points and practice, and rupees that really move in a made-up community. The sums were right to the paisa. All pages were looked at on a phone, some also on a computer, with made-up data. No real person has sold or bought anything yet.

### 21.55 Where the Money Goes When Points Are Used

*Added 2026-12-28 (2.265). The owner’s own example. Where this differs from 21.54, this section holds. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

**The example**

| At the start | |
| --- | --- |
| Rupees in the discount pool of the community | ₹100 |
| Points that count: the wallets of all members, the Admin’s own wallet among them, and the common pool; not the Admin’s pool (the 30%) | 1,00,000 |
| Points of the buyer | 2,200 |
| Price | ₹400 |

1. The buyer sees ₹400 and writes at checkout how many points to use: 2,000. 2,000 × ₹100 ÷ 1,00,000 = **₹2 off**. The buyer pays **₹398** by UPI.
2. The payment service (such as Cashfree) handles the ₹398: it splits them between the seller and the Admin and takes its own fee.
3. At the same time the system moves 2,000 points out of the buyer’s wallet and ₹2 out of the discount pool into **escrow**.
4. **The Admin releases the escrow,** depending on the kind of marketplace and the understanding with the seller. Then the 2,000 points go to the common pool on behalf of the buyer, and the ₹2 go to the seller.

| | Before | Paid | Released |
| --- | --- | --- | --- |
| The buyer’s points | 2,200 | 200 | 200 |
| Escrow | 0 | 2,000 points and ₹2 | 0 |
| Discount pool | ₹100 | ₹98 | ₹98 |
| Points that count | 1,00,000 | 98,000 | 1,00,000 |
| **Points for ₹1** | **1,000** | **1,000** | **1,020.4** |
| The seller, with 80% | 0 | ₹318.40 | ₹320.40 |
| The Admin, with 20% | 0 | ₹79.60 | ₹79.60 |

**What this changes in 21.54**

- **The rate doesn’t move while a discount waits.** Before, the rupees left at once and the points still counted. Now both leave together. After the release the points count again in the common pool and the rupees are gone, so ₹1 takes a few more points from then on.
- **The split is of what the buyer pays,** ₹398 and not ₹400. The discount goes wholly to the seller.
- **The Admin releases, not the clock.** The Admin sees what waits: the thing, the seller, how the order stands, the points and the rupees; not who bought it. The seller and the buyer see on the order whether it waits or was released, and the seller gets a notice.
- **Several things in one purchase have the same rate,** because each one takes its points and its rupees out together.
- **Rupees the buyer pays are not held by VGC.** They are split when they are paid *(reading: in the example only the points and the ₹2 wait)*. The fixed days of 21.54 stay: until they are over the buyer can say that something is wrong, and the seller gives the whole price back from their own pocket.
- A **price in points** is as before: the points wait until the thing has come and then go to the maker by themselves. The Admin has no part in it.

**When something goes back**

- Everything returns the way it came: ₹398 to the buyer, 2,000 points to the buyer, ₹2 to the discount pool.
- This also holds when the Admin had released already *(reading)*: the points come out of the common pool again, and the seller gives back the ₹2 too. So the seller always answers for the whole ₹400 (21.43).
- The Admin can’t release before the seller has said yes to the order, or while the buyer says that something is wrong *(reading)*. The Admin decides when the discount is released, and still has no part in a problem between buyer and seller (21.42).

**Open**

- What happens when the Admin forgets to release.
- From whose part the payment service’s fee is taken: the seller’s, the Admin’s or both. It is needed when payments are built.
- How the ₹2 reach the seller in real money: they never pass through the payment of this buyer.

**On the site:** “Where does the money go?” on the page with the fixed days shows this example in three steps, with a slider for the points. “Release a discount” stands on the Admin’s page of the discount pool.

**Checked** on the server with made-up people and exactly these numbers, with rupees that really move there and as practice: before, paid, released, back before and after the release, only a part delivered before and after the release, two things in one purchase, and that nobody but the Admin can release.

### 21.56 The Admin Sends the Discount, the Seller Confirms It

*Added 2026-12-28 (2.266). It replaces how the escrow is released in 21.55; the numbers and the split there stay as they are. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

**Why.** The ₹2 of a discount are not a part of what the buyer pays, so the payment service can’t give them to the seller. The Admin has to send them. A button that only marks them as released moves no money. An automatic release after 7 days was discussed and **rejected by the owner** for the same reason.

**The rule,** taken from the student fee book of the original (20.1): *the person who receives the money is the one who confirms that it arrived.*

**The steps, with the example of 21.55**

1. The buyer has the cake and has no problem with it: the order is settled. The Admin sees “Send ₹2 to Sneha”, with the seller’s UPI ID.
2. The Admin sends the ₹2 with their own UPI app, or gives them in cash, writes down the reference number of the payment, and presses “I have sent it”. **Nothing is released yet.** The points and the ₹2 stay in escrow, and the rate stays.
3. The seller looks in their account and presses “I got it”.
4. Only now the 2,000 points go to the common pool on behalf of the buyer. It is final.

| | What the Admin sees | What the seller sees | Escrow |
| --- | --- | --- | --- |
| The order still runs | Not to send yet | When the order is settled, the Admin sends it | 2,000 points and ₹2 |
| Settled | Send ₹2 to Sneha, by the seventh day | The Admin sends it by that day | the same |
| “I have sent it” | Until Sneha says that it came | Did ₹2 arrive? | the same |
| “It did not arrive” | It did not arrive, with the reference: send it again | The Admin has to send it again | the same |
| “I got it” | It came | You got the ₹2 | empty |

**Details**

- **Before an order is settled nothing can be sent.** So when an order goes back, no discount is on its way: the points return to the buyer and the rupees to the pool. The case “it goes back after the release” of 21.55 can’t happen any more.
- **7 days.** They begin when the order is settled. After them the Admin has a reminder on Home, on the community and on the page of the discount pool, and the seller sees that it is late. Nothing is marked as paid by itself, and nobody is punished *(reading)*.
- **Several discounts in one payment.** Everything one seller has to get in one community is one sum. The sum must be the one the page showed; when something has changed in between, the Admin sees the new sum first.
- **The reference number** is needed for UPI and not for cash *(reading)*. The seller finds the payment by it.
- **The seller’s UPI ID.** The seller gives it for this. Only an Admin who owes them a discount sees it. Without one, the seller is asked for it, and the Admin can pay in cash.
- **A mistake.** The Admin can take back “I have sent it” as long as the seller has not answered.
- **When the Admin is the seller** there is nobody to send it to. The Admin releases it with one button *(reading)*.
- **Private.** The payment is between the Admin and the seller. The buyer sees only whether their points still wait or are in the common pool. The Admin doesn’t see who bought it.
- **VGC doesn’t touch this money.** It goes from the Admin to the seller. VGC keeps the record: how much, when, how, the reference, and the answer.
- **Practice orders** go through the same steps, and the page says that no money is to be sent.

**On the site.** For the Admin: “Send it to the seller”, “You have sent it”, “Not to send yet” and “It came” on the page of the discount pool, with a button that opens the UPI app with the seller and the sum filled in, the UPI ID to copy, and a QR code. For the seller: the question on Home, on the page with all orders and on the order itself. “Where does the money go?” has four steps now: before, Ravi pays, the Admin sends, it arrived.

**Open**

- What happens when an Admin does not send it for weeks. Until now the seller sees that it is late, and that is all.
- What happens when the seller never answers. The points then stay in escrow.
- From whose part the payment service’s fee is taken (as in 21.55).

**Checked** on the server with made-up people, with rupees that really move there and as practice: too early, the wrong sum, the wrong person, no reference, sent twice, did not arrive, sent again, taken back by the Admin, cash, two orders in one payment, late, a problem, everything back, only a part delivered, and what the Admin sells themselves. The sums of points and rupees are right at every step.

### 21.57 When the Admin or the Seller Doesn’t Answer About a Discount

*Added 2026-12-28 (2.267). The owner’s answer to the two open cases of 21.56. Where the two differ, this section holds. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. **Decided, not built yet.** Until it is built, the private site works as in 21.56.*

*(added 2026-12-28, 2.274: it is built and live on the private site. How it works in detail stands in 21.63.)*

**1. The Admin doesn’t send it**

- A discount that waits to be sent is like a submitted work that waits for an answer: *“if there is a payment request and the admin is not processing, the 30 days clock starts”.* So there are two kinds of silence now, and the rest of 21.50 is the same for both: the warning 7 days before the end, the vote of 7 days, the most votes win.
- The 30 days begin when the order is settled, because from then on the Admin can send it *(reading)*. The reminder after 7 days stays.
- The answer that stops the clock is “I have sent it”.

**2. The seller doesn’t answer**

- After “I have sent it” the seller has **24 hours** to say that it came. After that it is **acknowledged by itself**: the points go to the common pool.
- Why this is not the automatic release that was rejected in 21.56: there, nobody had sent the money. Here the Admin has said that they sent it, and the seller was told.
- So the seller must really be told: an email goes out at that moment, besides the notice on the site *(reading: today there is only the notice)*.

**3. The money did not come**

- The seller can **raise an issue** with the Admin, *“there is no time limit to it”*, also after the 24 hours. The two can write to each other about it. It takes the place of “It did not arrive”.
- An issue raised within the 24 hours stops them: it isn’t acknowledged by itself while the two are talking *(reading)*.
- An issue that the Admin doesn’t answer counts as silence too, with the same 30 days *(reading)*. Otherwise an Admin could press “I have sent it” without sending anything.
- The buyer has no part in this. Their points stay where they are.

**An example.** Wolfpack presses “I have sent it” for ₹2 on Monday at 10. Sneha gets the message. She does nothing, and on Tuesday at 10 it counts as received. On Friday she looks in her account and the ₹2 are not there. She raises an issue. Wolfpack finds that the payment failed and sends it again.

**Open**

- When the members choose a new Admin, the discount pool passes to the new Admin (21.50), but the real rupees are in the bank account of the last one. Who then pays what the sellers are still owed has to be decided before real payments begin.
  - *(added 2026-12-28, 2.268: decided by the owner.)* **The new Admin pays.** Whoever takes over an established community enjoys what comes with it, and also bears its liabilities: *“whatever are the liabilities, the books and accounting, all everything … it is now you who needs to address”.*
  - What passes over: the discounts that sellers are still owed, the issues they raised, the works without an answer, and the discount pool. So the new Admin also pays the discounts that members take from the pool later, although the last Admin put that number there *(reading: it follows from “everything”)*.
  - The new Admin has the full **30 days** for all of it, counted from the day they were chosen, as in 21.50.
  - Told beforehand: whoever wants to stand sees first how much the sellers are still owed, how much is in the discount pool, and how many works and issues are open *(reading, from 21.50: rules are told before someone starts)*. No other member sees these sums, because money is private (21.41).
  - What the last Admin and the new one settle between themselves is their own matter *(reading)*.

  **An example.** Arun went silent. ₹110 are owed to Sneha, and ₹98 are in the discount pool. Meera sees both numbers before she stands. She wins. Within 30 days she sends Sneha the ₹110 from her own account, and from now on the discounts from the ₹98 are hers to pay too.

### 21.58 One Person, Several Communities

*Added 2026-12-28 (2.269). It replaces, in 21.50, “a person can be the Admin of only one”. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live on the private site.*

- A member can start as many communities as they like. There is no number that is the most *(reading)*.
- Each one stands alone, as before: its own name, members, ledger, pools, rules for joining and marketplace. Each starts with its own 10,000 points in the Admin’s pool; they count only there.
- The 30 days for an answer (21.50, 21.57) run in each community by themselves. Whoever takes on more than they can look after loses the one they neglect, and keeps the others.
- Someone who already runs a community can stand when the members of another one choose their Admin.
- What an Admin has to send to sellers is shown for each community apart.
- **Checked** on the server with made-up people: two communities of one person, a name that is taken, what is owed in both, standing for a third one, and becoming its Admin.

### 21.59 How the Site Should Feel

*Added 2026-12-28 (2.270). The owner’s philosophy for the pages, in his words where they are in quotation marks. **In discussion, not built.** Until it is, the pages stay as they are.*

**The idea:** *“Don’t bombard with endless possibilities. It’s super overwhelming … Instead, guide them like a form.”* Many members come because an Admin or a member invited them. They are not technical, and they have joined one community.

| Page | What it is for |
| --- | --- |
| **Home** | *“the page which feels new by those activities in which the member is already engaged”.* A log sheet, a work in review, an order, a session: only when the member has one. No examples and no advertising of features. Things from all communities, each under its community. |
| **Explore** | What the community has for the member and what they can do: library, marketplace, academy, common pool, how their points grow. *“things that he can do, the features that he need to explore, understand, and then start using”*, at their leisure. |
| **Chat** | *“a standalone”.* One goes there and starts to talk. |
| **Profile** | The member. |

- **Several communities.** In Explore and in Chat one can *“just flip”* from one community to another. Whoever is in only one doesn’t see this *(reading)*. The choice is the same in both *(reading)*.
- **A simple member** starts with one question: *“Do you want to be the part of this community?”* Then few things at a time, in sections.
- **A maker,** such as a seller or someone who starts a community, is different: *“they should know the entire picture, with examples and all”*, so that they see what belongs in each field.
- On the first day nothing is going on yet, so Home would be empty. It shows the community and one next step, such as saying hello *(reading)*.

### 21.60 The Pages: Home, Chat, Explore, Profile

*Added 2026-12-28 (2.271). The owner approved the sketches of 21.59 (“Yes it’s looks better let’s see it in use”) and named the order of the tabs: “home, chat, explore, and then profile”. **Live on the private site.** Where an earlier part names the tabs Home, Work, Talk and Profile, this part applies. What is marked “(reading)” is a detail the owner has not confirmed.*

**Home** is what is going on for this person, and nothing else.

1. **Waits for you:** what only they can move on, the most urgent first: a session that has begun, a log sheet that is open now, an election or a vote, an order, money to send or to confirm, a contract, a work to look at, people who want to come in. Four at first, the others behind one button *(reading)*.
2. **Each community they are in,** under its name: their points there, what their work gave them in the last 7 days (decided works and finished contracts) *(reading)*, their widgets, works in review, contracts, orders on their way, sessions, new messages. A line is there only when there is something behind it.
3. **Your own things:** what they made, wrote, sell or teach, as numbers, only when there are any.

On the first day it shows the community, how many people are there, and one next step: say hello in the chat. An Admin who is alone is shown the link to invite people. There are no examples of widgets or of features on Home any more.

**Explore** asks *What would you like to do?* and has a few big doors: read, learn, buy, earn points, see how your points grow, keep track of something. A door with nothing behind it is not shown *(reading)*. Below them: about this community, other communities, and one quiet line for makers.

- **Earn points** goes in three short steps, from “Have you made or done something useful?” to what happens with it, with an example.
- **I want to sell, teach, write or start a community** opens the whole path of each, step by step, with one worked example, before the form.

**Chat** opens in the chat of the community. The Admin’s messages, your groups and public groups are beside it. It was called Talk.

**Several communities.** In Explore and in Chat the name of the community stands on top; a tap on it lists the others, with what is new in each. The choice is the same in both and is kept on the device. Whoever is in one community only sees its name. On Home all communities are together.

**An invitation** is the link of a community. It shows who invites, what the community is, how many people are in it, and asks *Do you want to be a part of it?* with *Yes, I want to join* and *Not now*. *What does joining mean?* tells the rules, which 21.50 and later parts want people to know before they join. *Look inside first* is there unless the community is private. Everyone who opens a community they are not in sees the same page *(reading)*. The Admin of a listed community has the link too.

**Profile:** your communities, what you made, your orders, your log sheets, the fixed rules, your account.

**Changed on the way:** someone who is the Admin of several communities now sees the discounts to send in all of them; before, only those of the first.

### 21.61 The Way In: a Community’s Landing Page

*Added 2026-12-28 (2.272). The owner: “They got a link on their whatsapp or a qr code they scanned on an advertisment … So, the new visitor should go to the landing page that the owner of the community should have created … Or join this community concent is part of sign up process. So member starts seeing vgc from that community’s member perceptive.” **Live on the private site.** The invitation page of 21.60 becomes this page. What is marked “(reading)” is a detail the owner has not confirmed.*

**The page.** Each community has one address, `/c/{number}-{name}`. Anyone can open it, without an account. The Admin makes it with the rich editor of the original: a picture on top (optional), then words, pictures and videos. Name, place, description, Admin and number of members come on it by themselves. A community without a page of its own shows those, and who invites.

**Who opens it**

| Who | What the page asks |
|---|---|
| Someone new | **Join**, then a sign-up form that says: with this account you also become a member of this community |
| Someone with an account, signed out | **I already have an account**, sign in, back to the same page |
| Someone signed in, not a member | **Do you want to be a part of it?** Yes, not now, or look inside first |
| A member | Open the community |
| Its Admin | Open the community, or change the page |

1. Whoever makes an account on this page is asked once only. When their email address is confirmed they are a member, and their Home shows that community.
2. A private community: the same, but they ask to come in, and the Admin says yes or no. Until then Home says that nobody has answered yet.
3. A community that is not on the list: its page opens only with the Admin’s link. Without the right end of the link the page says that the link doesn’t work.
4. A community that is full says so.
5. “What does joining mean?” stands on the page, with all fixed rules, before anyone joins (21.48).
6. The page shows no points, no money and no names of members *(reading)*.

**For the Admin.** On the community’s page, *Invite people*: make the landing page, see it, change it, send the link, and save the **QR code** for a poster or an advertisement. Three examples to start from (a place to learn, a shop or a service, a group of people); the words of an example can’t be saved unchanged *(reading)*. What is not saved yet is kept on the device. *See it as a visitor* shows the page before it is saved. Members can send the link of a listed community too *(reading)*.

**In WhatsApp** the link shows the name, the description and the picture of the community. Search engines don’t list these pages while the site is private.

**New people: a switch, off.** Until the owner says so, only the four people of the private site come in. Others can read a landing page, and “Join” says that new people can come in soon; no account is made. When it is on, whoever joined a community through its link, or asked to, is let into the site, with a confirmed email address.

**Before it is switched on:** people under 18. The original’s approval by an adult’s member ID is its own next step; the mails of the original lead to baroda.app.

### 21.62 Deleting a Community or a Group

*Added 2026-12-28 (2.273). The owner: “if a member is alone in his community, the admin is alone in his community, he should be able to, just delete the community.” And: “For groups that you copied from Baroda.app, vishal is not able to delete his own group.” **Live on the private site.** The rule is the original’s (7.5): “Admin is the only member: may delete the group directly without the 24-hour hold.”*

**A community**

| Who is in it | What the Admin can do |
|---|---|
| Only the Admin | Delete it, at once. It can’t be undone, so the Admin writes its name first *(reading)* |
| Anyone else | Nothing here. A community with members is not deleted; its Admin can’t end it for others |

1. **Nobody else may lose anything by it** *(reading)*. While something with another person is unfinished, the server says no and says what comes first: a contract with someone, an order that is not done, a discount that a seller still has to get or confirm (21.56), points held for someone’s session or test.
2. **Gone:** its landing page, the Admin’s messages, its chat and groups, who was in it, who asked to come in, and all its points, also those of people who left earlier *(reading)*.
3. **Kept for whoever they belong to:** works, blogs, log sheets with what is in them (closed), orders and reviews. Where these name the community they say “(deleted)”. A work reviewed there is free again for another community, without those points.
4. **The discount pool.** The rupees were always with the Admin and never with VGC, so nothing is paid out: the Admin is free to use them again. This is the only way they stop being for discounts *(reading; 21.40 says that rupees in the pool never come out)*. **Confirmed by the owner on 28 December 2026: “Yes that’s right.”** In every other case 21.40 stays as it is.
5. **The name is free again** *(reading)*. So a mistake in the name can be put right while one is alone: delete, and start again.
6. The ledger stays on the server and nobody can open it.
7. Whoever joins at the same moment comes first: the community then has a member and is not deleted.

**A group**

1. Whoever runs a group finds *Manage* at the top of it, and *Delete this group* there. Before, the button stood behind the number of people and said “Close”.
2. Alone in it: deleted at once. With others: 24 hours later, so that everyone can save what they need; until then the Admin can change their mind (7.5).
3. Deleted means erased, with everything said in it (7.5: “permanently removed”). Before this change such a group was only hidden.
4. The groups copied from baroda.app follow the same rule. The old group on baroda.app is not touched.

### 21.63 The Two Rules of 21.57, Built

*Added 2026-12-28 (2.274). The owner, to the two rules as they stand in 21.57: “Yes, build these two rules now”. **Live on the private site.** This section says how they work in detail; the rules themselves are in 21.57. What is Claude’s suggestion and not yet confirmed is marked “(reading)”.*

**What the Admin has to answer within 30 days**

| What waits | Since when | What stops the clock |
|---|---|---|
| A submitted work (21.50) | It was submitted | Choosing the reviewers, or sending it back |
| A discount for a seller | The order was settled | “I have sent it” |
| A seller who wrote that something is wrong | They wrote it | An answer in the chat, or sending it once more |

1. The oldest of them counts. Everything else is as in 21.50: an email 7 days before the end, then the vote of 7 days.
2. The Admin sees the day of the vote on the page as soon as a discount is late (after 7 days, 21.56).
3. Taking back “I have sent it” wins no time: the discount waits since the day the order was settled.
4. When the vote opens because of a discount, the members read only that something the Admin had to do waited 30 days. That it was about money is told to the last Admin only, because money is private (21.41) *(reading)*.

**The 24 hours of the seller**

1. When the Admin presses “I have sent it”, the seller gets an email. On the site they see until when they can look, with day and hour.
2. “I got it” ends it at once. Saying nothing for 24 hours ends it too: it counts as received, and the points go to the common pool. Both pages then say that it was so.
3. “Something is wrong” stops the 24 hours.

**Something is wrong**

1. The seller writes in their own words what is wrong: about one payment, also long after it counted as received, or about a discount that was not sent yet. There is one open issue for one payment.
2. It has its own page: what was written, the payment with its day, its reference and where it went, whose turn it is and until when, and a chat of the two. Nobody else can read it. A new Admin can, because they take it over *(reading)*.
3. An answer in the chat stops the Admin’s clock. When the seller writes again, it starts again, with 30 days.
4. It is over when
   - the seller says that all is well now; or
   - the Admin sends it once more. That is a new payment, with its own 24 hours; or
   - the seller doesn’t write for 30 days after the Admin’s answer *(reading)*. They can write again at any time.
5. Points that already went to the common pool stay there, and they go there only once, however often a payment is sent again *(reading)*. The buyer has no part in it.

**A new Admin takes over what is open**

1. Before someone stands, they see what they would take over: what sellers are owed now and how many sellers that is, what may follow from orders that still run, the discount pool, the works without an answer, and the sellers who wrote. Only those who can stand get these sums, and only when they press “I want to be the Admin”.
2. In a community with points only there are no sums (21.42).
3. From the day they are chosen they have the full 30 days for all of it. The 24 hours of a seller go on as they were.
4. If the new Admin is a seller themselves, what they were owed is on their own list to release, and what they wrote to the last Admin is closed *(reading)*.
5. While the vote runs, nobody has to answer, so no clock runs out.

**Practice.** Rupee orders are practice until the payments block. With them everything above can be tried, but they never open a vote and never send a warning: nobody loses a community over rupees that don’t exist *(reading)*.

**Deleting (21.62).** While a seller still waits for an answer, the community can’t be deleted.

**An example.** Wolfpack presses “I have sent it” for ₹110 on Monday at 10. Sneha gets an email and reads: “Without a word from you, it counts as received after tomorrow, 10:00 am.” On Tuesday at 9 she writes: “I looked in my bank account, and it is not there.” The 24 hours stop, and Wolfpack has 30 days to answer. Wolfpack writes the same day that the bank gave it back, and sends it once more. Sneha presses “I got it”. If Wolfpack had said nothing for 30 days, the members would choose an Admin, and whoever stood would first read: “₹110, 1 seller waits for it”.

**Known limit.** An Admin who always answers in the chat but never really pays is not caught by this rule: an answer stops the clock, whatever it says. VGC can’t see bank accounts, so it can’t know who is right. The seller can take their things out of that community at any time (21.41).

*(added 2026-12-28.)* **Confirmed by the owner the same day: “All five are fine.”** That is: practice orders never open a vote; an answer in the chat stops the Admin’s clock, and a new message of the seller starts it again; the three ways in which an issue ends; a new Admin can read the chat; the members are not told that it was about money.

### 21.64 What People Come For: Two Kinds of Community

*Added 2026-12-28 (2.275). The owner about Explore (21.60): “the order or the feel is not that great”. **In discussion, not built.** Point 2 is decided; the rest is Claude’s suggestion, shown to the owner as a sketch.*

1. **Why.** Communities are not all alike. In some, members share what they can do and earn points. Others are *“INR focused”*, such as a private tuition: most things there are made by the Admin, and the parents *“are not the creators … their motto is not to earn points here”*. In such a community the lectures, notes, tests, the place to pay the fees and the attendance come first, not the points.
2. **Decided: the Admin chooses what people come for,** when they start the community, and can change it later. *(“Yes, Admin chooses at the start and can change it later.”)*
   - People come to **learn or buy**; or
   - people come to **share and earn points**.
3. The choice decides only what stands first in Explore. Nothing is blocked: a parent can still earn points or sell something. The size of the discount pool can’t decide it, because it is private (21.41).
4. Explore shows the things themselves, with pictures and dates, as the original did with live and upcoming courses, instead of doors with words.
5. What a community has to offer, in the owner’s list: log sheets with widgets, blogs, courses, the marketplace, contracts, and the points. The view of the points has to be *“really very pleasing to look at”*.
6. Work is so different that no single form fits all of it. So what can be handed in for a review is what the site supports: a blog, a course, a thing on the marketplace *(as Claude understood the owner; to be confirmed)*.

**Missing for a tuition:** a parent can’t see only their own child’s attendance yet, because a log sheet is open to those on it or to every member (21.51). Fees in rupees wait for real payments.

*(added 2026-12-28, 2.277: the first of the two is built, see 21.66.)*

*(added 2026-12-28, 2.276: the owner said yes to all of it, point 6 included, and it is built and live on the private site. How it works stands in 21.65.)*

### 21.65 Explore With the Real Things (Built)

*Added 2026-12-28 (2.276). The owner, to the five points that were put to him: “Yes, build Explore this way on new.baroda.app”. **Live on the private site.** What is Claude’s suggestion and was not among the five points is marked “(reading)”.*

**What people come for**

1. Whoever starts a community answers one question: **“What do people come here for?”** The answers are **to learn or buy** and **to share and earn points**, each with an example. It has to be answered. The Admin can change it at any time under “Change your choices”, and every change is written down for everyone to see.
2. Communities that existed before have no answer. Their Admin sees the question on top of Explore and answers it with one tap. Until then the order is the one of sharing. Nobody else answers it for them.
3. The answer decides only what stands first in Explore. It gives no right and takes none away.

**Explore**

| People come to learn or buy | People come to share and earn points |
| --- | --- |
| The next lesson, large, with its picture, day, place and a button for the seat; then two more dates | One’s points, with the line of how they grew |
| Fees: what is paid again and again for a service (a subscription, an agreement, by the hour) | Contracts open now, those of the Admin first |
| More to learn: courses that have no date yet | Make something, earn points: write, teach, sell |
| Notes and chapters | Coming up: the next two dates |
| Test yourself | New from the members: the six newest of everything, with ways to all of it |
| For sale | Shops |

4. What is empty is not shown. Sold out, hidden and closed things are not shown either. In a community with points only no rupees appear.
5. Where people come to learn, points and contracts stand behind “About (the community)”. Its Admin also has the three buttons to add something; the others have one quiet line for it. *(reading)*
6. A visitor who looks into a community sees the same page without the points and without the buttons to make something. *(reading)*

**The points**

7. The card shows what one has here, how much more or less that is than a week ago, and the line. On the page of points a finger on the line shows what one had on that day, and a table lists the days.
8. For this the system notes each day on which a person’s points changed (table `community_point_days`, from 28 December 2026). Only the person themselves can see it. No member had points before that day, so nothing is missing.
9. Below the number stands what it means in time: 12,000 points are as much as one hour of honest work. *(reading)*

**What can be reviewed**

10. The open form for “any work” is gone, on the pages and on the server. What a member made is a **blog**, a **course or test** in the Academy, or a **thing or service on the marketplace**; the button “Get it reviewed, for points” stands on its own page. A work that was handed in before stays as it is and can be opened and changed as before.
11. The fixed rule “Any work can be submitted” therefore reads: **“What you made can be reviewed.** A blog, a course, a test, or a thing or service you offer in the marketplace: the button for it stands on its own page. You say how long it took, what should be looked at, and what skill it takes to judge it. The Admin chooses the committee by that.” The number of rules stays the same. *(This changes the wording of the rule in 21.36 for new works; the earlier text stays there as the history.)*
12. In a community with points only the marketplace works with points, so everything above holds there too.

**Not part of it, to be talked about next:** a parent who sees only their own child’s attendance.

*(added 2026-12-30, 2.281: what this chapter shows of one’s own community stands on Home now, and Explore shows only other communities, see 21.70.)*

### 21.66 Log Sheets: Each One Sees Only Their Own Line

*Added 2026-12-28 (2.277). The owner, to the proposal made after 21.65: “Yes, build the third choice for log sheets”. It adds to 21.51. **Live on the private site.** What is Claude’s suggestion and not yet confirmed is marked “(reading)”.*

**Why.** A log sheet was open either to everyone on it or to every member. A parent on the attendance sheet of a tuition therefore saw the other children too.

**Who can see it? Three choices now**

| Choice | Who sees what |
| --- | --- |
| Only we | Everyone on the sheet sees every line |
| **Each one sees only their own line** | Each person sees what they wrote. The one whose sheet it is sees everyone’s |
| Every member | Every member sees every line, like the paper on the door |

**An example.** Vishal has a sheet “Class attendance” with twelve parents on it. Meena’s mother opens it and sees Meena’s days. She doesn’t see the other children, their names, or how many there are. Vishal sees all twelve.

1. The other lines are **not sent to the phone at all**. The server leaves them out, with the names of the people and the number of lines.
2. It holds for widgets too. A widget that adds up “everyone’s” shows such a person their own number. The widgets “how many signed” and “who signed” are only for the one whose sheet it is.
3. Before writing, everyone reads: “Only you and Vishal see what you write here.” If a line is struck out, only its writer and the one whose sheet it is see the reason.
4. As with every private sheet, the Admin of the community doesn’t see it, unless it is the Admin’s own sheet (21.51).
5. **It can’t be undone behind people’s backs.** Once someone else has written in such a sheet, it can’t be opened to more eyes, because they wrote for one person alone. The other way is always possible: a sheet that everyone sees can be changed to this at any time, and from then on nobody sees the old lines of others either. *(reading)*
6. It also works for a sheet in which every member can write, not only people who were added. *(reading)*
7. The example “Attendance” begins with this choice. *(reading)*

**Not decided:** in a log sheet each person signs for themselves. The one whose sheet it is can’t write a line for someone else, for example mark that Meena was there.

*Note, 28 December 2026: decided the same day and built, see 21.67.*

**Checked** on the server with made-up people: a parent gets only their own lines and nobody’s name, the planner gets all, a member who is not on the sheet gets nothing, widgets show only one’s own number, the sheet can’t be opened after others have written, a sheet opened to all can be closed in this way later.

### 21.67 Log Sheets: Mark Who Was There

*Added 2026-12-28 (2.278). To the question “Should I build it so that Vishal can mark who was there?” the owner said: “Yes.” It adds to 21.51 and 21.66, and brings back the class register of the original (2.110) for log sheets. **Live on the private site.** What is Claude’s suggestion and not yet confirmed is marked “(reading)”.*

**Why.** Each person signed for themselves. So “Meena’s days” were the days on which her mother signed, not the days on which Vishal saw Meena in class.

**An example.** Vishal has the sheet “Class attendance” with four parents on it. On Monday at 9 the class begins, and his Home says “Class attendance: mark who was there”. He taps Asha, Meena and Kabir, then **“Save: 3 of 4 were there”**. Meena’s mother opens her Home and reads “There on Mon, 28 Dec · 7 times so far”. If she has put the calendar on her Home, Monday is filled in there. Ravi’s father opens the sheet and reads “Not there”.

**Who writes in it? Four choices now**

| Choice | What it means |
| --- | --- |
| Only me | For one’s own numbers |
| **Only me, about people I add** | One marks who was there. They see it, but don’t sign. For a class |
| Me and people I add | Each one signs for themselves. A team, a family |
| Every member | Everyone in the community can sign |

1. Only the one whose sheet it is can write a line for others. It is about people who are on the sheet, and where every member can sign, about any member.
2. **Today or a day before.** A round can be marked once it has begun, and also after it is over. A day to come can’t be marked. *(reading)*
3. **Each line says who marked it and when**, for example “Marked by Vishal, 25 Dec, 10:20”. *(reading)*
4. **Not marked is not the same as not there.** As long as Vishal has not marked a day, everyone reads “Not marked yet”. Only when he has marked it does it say “Not there” for the others. If nobody came, he taps “Nobody was there”. *(reading)*
5. **Whoever comes to the sheet later was not absent before.** Each marked day keeps who was on the sheet that day. *(reading)*
6. People who are marked are not asked to sign: nothing about it stands under “Waits for you” on their Home. What waits is only for the one who marks. *(reading)*
7. A wrong mark is struck out with a reason, as every line (21.51). It stays to be seen and doesn’t count. If it was the only line of that day, the day counts as not marked yet.
8. If the sheet has columns, such as the marks of a test, they are filled in once for all who are chosen. Different marks are written one person at a time.
9. **Where each one signs for themselves**, the one whose sheet it is can now also mark someone who forgot. Who has signed already keeps their own line.
10. Who writes in it can be changed later under “Manage”. The example “Attendance” begins with “Only me, about people I add” and “Each one sees only their own line”. *(reading)*

**Checked** on the server with made-up people: a parent can’t mark or sign, nobody gets two lines, someone who is not on the sheet or has left the community can’t be marked, a day to come and a round that has not begun are refused, a parent gets nothing about the others, someone who came later has no “not there” before.

### 21.68 The door is open: new members, and a parent’s yes under 18

The owner, 28 December 2026: “I think you can now let new members log in.” Until then only four people could come in at new.baroda.app (21.22). This ends the waiting of 21.61 (“new people can’t come in yet”).

**How an adult comes in**

1. They open the page of a community (21.61), or new.baroda.app itself, and make an account: name, email, password, date of birth.
2. They get an email with a button, “Yes, this is my address”. One press is enough. The page where they made the account goes on by itself, also when the button was pressed on another device. The original sends a long code that has to be copied; that stays so on baroda.app. *(reading)*
3. Who came through the page of a community is then in that community, or has asked its Admin where each new person needs a yes. Who came without one begins with “Find a community”.

Someone who has an account from baroda.app uses the same one. The button works once, for 24 hours, and only in the newest email. Whoever is suspended can’t come in.

**Under 18** *(as in the original, 2.1.2: approval by an adult, whose Member ID the child gives)*

| Step | Who | What |
| --- | --- | --- |
| 1 | Asha, 13 | Opens the page of Learn Maths, types her name, email and date of birth. The page asks for the Member ID of a parent or guardian. There is no account yet |
| 2 | Meena, her mother | Has an account and is over 18. She gets an email, and it stands on her Home under “Waits for you”. If she has none yet, she makes one first; her Member ID stands on her Profile page |
| 3 | Meena | Reads what a yes means and says yes or no. She has 7 days |
| 4 | Asha | Gets an email to choose a password, and is in Learn Maths |

- What a yes means is said before it is given: the child reads and writes in the chat of the community and in open groups, where adults are too; in a purchase or a contract there is also a chat with only the other person; the parent answers for what the child does.
- A no deletes what the child typed. There is no account then.
- The parent has to be over 18 and to have confirmed their own address. The original doesn’t check the age of the parent. *(reading)*
- Under Profile a parent has “Your children”: in which communities each child is, and who runs them. *(reading)*

**What nobody under 18 can do** *(readings: one fixed rule, known in advance, the same in every community)*

1. Be in a private group, or start one. In open groups everyone in the community can read along. Whoever was in a copied private group already stays in it.
2. Start a community, or stand as its Admin. An Admin answers for money and for people.

**The groups copied from baroda.app** (21.44) belong to no community, and people have written in them, also children. As long as four people could come in, all four could open the open ones. Now they are there only for whoever is in them or invited. For everyone else it is as if they weren’t there. Only the four can be invited into them, as before. *(reading)*

**Emails** of this site lead to this site: confirming, the parent’s yes, a new password. The original’s own emails still lead to baroda.app.

**Open**

- Whether someone under 18 may buy or sell for rupees. As long as rupees are practice, nothing real can happen. It has to be decided with the payments, because every seller must be registered with the payment company.
- The Terms and the Privacy Policy that a new member agrees to describe the version at baroda.app. They have to be written for the new VGC.

**Checked** on the server with made-up people, all deleted afterwards: a wrong, a too young and an unconfirmed parent are refused, asking twice is refused, someone else can’t answer for the parent, a yes makes the account and joins the community, a no leaves nothing, a child can’t come into a private group or start a community, a stranger doesn’t see the old groups. The button in the email and the link for a new password were pressed on the real site.

### 21.69 The original VGC at old.baroda.app

The owner, 29 December 2026: “Yes, build the original at old.baroda.app this way”, after “set up the original one too in its own glory days” and “similarly old.baroda.app can exist”.

**What it is.** The VGC as it was on 20 December 2026, before the rupee model: tokens, points, the rate between them, contracts, gaming, elections, loans, investment, donations, the marketplace, courses, blogs, groups. Its rules are the earlier chapters of this document as they stood in 2.213. It is for the owner to look at and to try. It is not a third version for members.

**Its own of everything**

| | baroda.app | new.baroda.app | old.baroda.app |
| --- | --- | --- | --- |
| Accounts | the members | the same accounts | a copy, made on 30 December 2026 |
| Wallets, tokens, points, records | its own | its own | a copy, made on 30 December 2026 |
| Who can sign in | everyone | everyone | VGC Admin and Vishal |

Example: Vishal sends 100 points to Sneha at old.baroda.app. In the copy his points go down and hers go up. Sneha’s real wallet doesn’t move and she hears nothing of it.

- The copy is not kept up to date. What happens at baroda.app after that day is not there, and a password changed on one side stays the old one on the other.
- Its own clocks run (contracts, elections, orders), but only inside the copy.
- Joining, signing up a child, the emailed link for a new password and the public payment form are closed.
- The one email that can still go out is VGC Admin’s own sign-in code, to VGC Admin. *(reading)*
- Deleting an uploaded file there only makes the copy forget it, so that a file the live sites use can’t be lost. *(reading)*
- Search engines are told not to list it.
- All three sites share the speed of the one server.

### 21.70 Home Is the Community One Is In

*Added 2026-12-30 (2.281). The owner compared the three addresses and likes old.baroda.app most, for “the design, the UI, the simplicity”: there one sees at once that one can write blogs, that the system puts them on shelves, and that there are contracts, a marketplace, log sheets, points to send. He wants the same for whoever comes to a community by its link: “because he is a user, he is not an explorer at the moment”. It adds to 21.59, 21.60, 21.65 and 21.61. What is Claude’s suggestion is marked “(reading)”. **Live on the private site.***

1. **Home** shows one community: on top who one is there (name, points, how much the points take off, members), then its parts as large tiles with one line each: Library, Contracts, Marketplace, Academy, Log sheets, Send points. Under them what is going on, and the ways to what is new, to invite someone and to read about the community.
2. A tile says what this person can do there. Example: where only the Admin writes, the Library says “Read blogs”; where everyone does, “Read and write blogs”.
3. Whoever is in several communities changes between them at the top of Home. Whoever is in one sees nothing of others there.
4. **Explore** shows only communities one is not in, and the way to start one. *(This changes 21.65: what Explore showed of one’s own community stands on Home now, under “What is new here” or “What comes next”. The order of 21.65 stays.)*
5. The pages of one’s community light up “Home” at the bottom, not “Explore”. *(reading)*
6. **Writing comes first.** The page to write a blog has “Put it in the Library” and “Save it only for me”. After the first one says what the blog is about, and it stands on the right shelf by itself. A review for points stands below, marked “if you like”; a blog doesn’t need it.
7. Contracts are between giver and taker, sales between seller and buyer, as before. No review comes in between.
8. **The link and the QR code** of a listed community can be shared by every member, not only by the Admin. For a community that is not on the list only the Admin shares them. *(reading)*
9. Whoever opens the link sees the tiles of that community before joining, exactly those a new member would have, and comes to its Home after joining.

*In the long run what is at new.baroda.app is to stand at baroda.app, the address that Cashfree has approved (the owner, 30 December 2026). The day is not decided.*

### 21.71 The Admin Designs the Community

*Added 2026-12-30 (2.282). The owner: “what features the admin would like to… keep on for his community”, and “who can write blogs in his community, who can post items on marketplace, be it individual… or be it as a shop… If there are contracts, then who can be buyers, who can be sellers”. **Live on the private site.***

| Part | What the Admin says about it |
| --- | --- |
| Library | on or off; who can write blogs |
| Contracts | on or off; who can give work; who can take work |
| Marketplace | on or off; who can sell single things; who can open a shop |
| Academy | on or off; who can teach |
| Log sheets | on or off; who can have a log sheet |

1. For each “who” there are three answers: **everyone**, **only the Admin**, or **people the Admin chooses** from the members. The Admin can always do it, where the part is on.
2. As long as the Admin says nothing, everything is on and for everyone. Nothing changed for the communities that existed on 30 December 2026.
3. The page shows on top what the members will see on Home, and changes with every tap. It can start from an example: everything, a tuition, a bazaar, a writers’ club. After starting a community this page comes by itself; later it is under “Design your community”.
4. **Switched off** means: nothing new begins there and it is no longer listed. Contracts, orders, lessons and log sheets that run go on to their end. Nothing is deleted, and switched on again it is all back. *(reading)*
5. **The Marketplace can be switched off only while the Admin is alone** in the community, because the members’ points are worth something in it (21.42 said that an open one can’t be closed at all; being alone is the only exception). In a community with points only, rupees still need the vote of 75% (21.43). *(reading)*
6. A change of “who” counts for what begins after it. Example: Sneha sells a cake, then the Admin says “only me”. The cake stays on sale; a second one she can’t add. *(reading)*
7. Every change is written down for everyone (21.44). That people were chosen can be read there; who they are only the Admin sees. *(reading)*
8. Whoever may not do something reads why, for example “Here only Vishal, the Admin, can write blogs.” The rule is checked on the server, not only on the page.
9. While the members choose a new Admin (21.50), “only the Admin” means nobody. A new Admin finds the design as it is and can change it.

### 21.72 Questions to Sellers

*Added 2026-12-30 (2.283). It adds to 21.41 and 21.44. **Live on the private site.***

1. The questions are not asked any more when a community is started. A community begins with none.
2. The Admin finds them on the page of the community, on the page of the design and in the Marketplace, under “Questions to sellers”. Each one can be changed or removed at any time, or all at once.
3. While a question stands, everyone who puts something on sale answers it. A new question counts for what is put on sale after it. Answers that were given stay beside the thing, also when the question is gone. *(reading)*

### 21.73 A Part of the Admin’s Share for the Discount Pool

*Added 2026-12-30 (2.284). The owner compares the Admin to a pilot who reads many gauges before acting, and asks for one more: which percentage of the net profit from the split goes into the ₹ discount pool. It adds to 21.29, 21.40 and 21.56. **Live on the private site.***

1. The Admin sets two whole numbers: **what they put aside for tax and costs** (0 to 99%), and **how much of the rest goes into the pool** (0 to 100%). VGC can’t know the tax of a person, so the first number is the Admin’s own. *(reading)*
2. Both begin at 0: nothing goes in by itself until the Admin wants it. They can be changed at any time and count for sales that end after the change.

| Example: a sale of ₹400, the seller keeps 80% | ₹ |
| --- | --- |
| The Admin’s share, 20% | 80.00 |
| For tax and costs, 30% of it | 24.00 |
| Left | 56.00 |
| Into the pool, 20% of what is left | 11.20 |
| Stays with the Admin, besides the ₹24 | 44.80 |

3. It is reckoned when the sale is over and stays: after the days for problems (21.54), not at the payment. If money goes back, nothing goes in. The sum is rounded down to the paisa.
4. No money moves by this. It stays in the Admin’s account and the pool grows by the sum, as if they had added it themselves. What is in the pool can’t be taken out again; it leaves only as discounts (21.29).
5. What the Admin sells themselves brings no share, so nothing goes in from it. *(reading)*
6. **Practice orders move nothing.** Until real payments run, the page shows the reckoning with the practice sales of the last 30 days, or with ₹1,000 as an example.
7. The page also shows what 1,000 points take off now, and what they would take off after one more month like this.
8. Only the Admin sees this page and these numbers (21.41). The members see how much is in the pool, as before. A new Admin begins at 0. *(reading)*

*Note, 2026-12-30 (2.285): point 3 said that nothing goes in if money goes back. That did not fit 21.43, where the seller gives back the whole price and the Admin’s share stays with the Admin. So the percentage counts for every sale whose days are over, also when the order went back. If the Admin has changed since the payment, nothing goes in, because the share went to the last one.*

### 21.74 The Admin’s INR Wallet

*Added 2026-12-30 (2.285). The owner: “To give a better understanding to admin he there should be an inr wallet that shows his earnings. You know share of revenue he is getting. It will be easy for him to compare and verify it with his bank statement.” The look is the original’s: its wallet card, and under it the passbook by day. **Live on the private site.***

1. **It is a record, not a purse.** VGC holds no money (21.42). The Admin’s share goes straight to their own bank account, and the wallet lists what should be there. Nothing can be paid in or taken out.
2. **One month at a time,** like a bank statement, with the days by the clock of India. On top stands the Admin’s share of all sales of that month.
3. A line for every sale: the thing, the order number and the Admin’s share. A tap shows how it was made.

| Example: order 49, a chocolate cake for ₹400 | ₹ |
| --- | --- |
| Points take off | 2.00 |
| The buyer paid | 398.00 |
| The seller’s part, 80% | 318.40 |
| The Admin’s part, 20% | 79.60 |

4. The bank account of a person is one, so the wallet is one for all their communities, with a choice between them. What else passes through the same account is there too, on lines of its own: what they sold themselves, discounts they sent to sellers with the reference number (21.56), discounts they got, and what they gave back as a seller. *(reading)*
5. A discount given in cash is shown, and doesn’t count for the bank. One that the seller says never came is crossed out and doesn’t count. *(reading)*
6. The share stands there from the moment the buyer pays, and it stays, also if the order goes back later (21.43).
7. Every payment keeps who the Admin was at that moment. So a former Admin still finds what they earned, and a new one doesn’t see it.
8. **Only that person sees it** (21.41). Who bought something is not said, also not to the Admin.
9. The card on Home shows an Admin their share of this month in that community. The wallet opens from there, from the community’s page and from Profile. Members who are no Admin don’t have it on their pages. *(reading)*
10. **Practice sales are marked as practice and never added to real money.**
11. *To come with the real payments:* the bank will often show several sales as one sum, a working day later, and with a reference of the payment company. Then the lines are to be grouped as they arrive, with that reference and the fee taken off. Whose part the fee comes from is still open.

**Note (2.286, 2026-12-30):** sellers have this wallet too, see §21.75. Its headline is now everything a person earned: the share as an Admin, the part as a seller and the discounts got, less what was given back.

### 21.75 The INR Wallet for Sellers, and the Expense Log

**Who:** the wallet of §21.74 is there for whoever looks after a community with a marketplace, sells something for rupees, or once did. The expense log is there for every member. Both are seen only by the person themself; an Admin does not see a member’s.

**The wallet of a seller.** Each sale stands with the seller’s part and how it was made, each discount got from an Admin with the way and the reference, and each refund on a line of its own. The headline is what was earned; below it stands what should be in the bank. Cash is named apart, because it is on no bank statement. If more was given back than earned, the number is below zero and the page says so. A refund is always the whole price (§21.43), so it is larger than the part the seller had got; the wallet shows both.

*Example:* a cake for ₹400, the seller keeps 80%. +₹320. The order goes back: −₹400. The seller is ₹80 behind, and the Admin’s ₹80 stay.

**The expense log** (§10, brought back with its options):

| Asked | Choices |
| --- | --- |
| Amount, day of payment | 1 paisa to ₹1,00,00,000; not a day still to come |
| For my work here, or personal | new |
| What it was for | the 15 kinds of §10.4, each with its exact ones. New under Office & Business: Materials / Ingredients, Goods Bought to Sell, Packing, Rent of a Shop / Room |
| How it was paid | the 10 ways of §10.3, with the app, bank or service, and the reference; both optional |
| Something to remember | optional |

An expense is **pending** until its writer marks it as settled, for example when a friend has paid their half back. Pending: it can be changed and deleted, and deleted means erased. Settled: it stays as it is for good, after a confirmation.

**To look at:** month by month, or between two days; search in all words; filters for kind, way to pay, work or personal, pending or settled. The overview shows pending and settled, what it was for, how it was paid, and month by month.

**What is left.** Under the wallet stands what was spent for one’s work in that month, and what is left. Personal expenses stay out. With practice sales it says “would be left, if these sales were real”. For one community alone nothing is taken off, because expenses are for all of a person’s work together. Nothing here moves money, and no expense changes a share, a percentage or the pool.

*Example:* earned ₹320 with a cake, flour and box ₹120. ₹200 is left.

**Not brought back:** the ledger of the platform’s own outflows (§10.7). It showed what VGC paid out of the money it held; here VGC holds none, and money is private.

**Entrances:** the wallet from the card on Home, from Profile and from the orders one sells; the log from the wallet and from Profile.

**Open:** the form for the deletion of an account (`process_erasure`) does not yet erase expenses; the person can delete the pending ones, not the settled ones. A photo of the bill is not offered, because uploaded pictures can be opened by anyone who has the address.

### 21.76 The Expense Log Is Only a Record

**Why:** in the original (§10, since August 2026) every personal expense was taken out of the member’s INR wallet at once, and refused with “Insufficient inr balance” when there was too little. The owner’s mother wanted to write down her expenses and could not, because her wallet was empty. His words: “the expense is more like a record, you know, like an entry. Like at the end of the month, you can see where you have spent… It just track expense. It doesn’t do any deduction or anything.”

1. **No expense is ever refused for want of money.** The log asks no wallet, no pool and no points. Someone with nothing at all can write down any amount up to ₹1,00,00,000. Only what is missing is asked for: amount, category, subcategory, date.
2. **What is written down:** amount, category, subcategory, a remark (optional), the date and the time (optional; the present moment is filled in, by the clock of the person’s own phone), and how it was paid. The words Category, Subcategory and Remark stand on the page.
3. **Just an entry** is the normal case. This replaces the question of §21.75 whether an expense was for one’s work or personal, which everyone had to answer.
4. **Take it off in the INR wallet?** Only whoever has an INR wallet (§21.74, §21.75) is asked, at the end of the page, and “No, just an entry” is chosen at first. With “yes” the wallet shows what is left of the earnings after it. Even then no money moves, and nothing is refused: if more is taken off than was earned, the wallet says so. The owner: “in the expense tracker itself, we can give an option like if the deduction is to be made from the INR balance or not, or it’s just an entry.” When the page is opened from the wallet, “yes” is chosen at first, and it can be changed. *(reading)*
5. **At the end of the month:** Overview, “Where it went”: every category with its sum and its part of the whole; a tap opens its subcategories. All categories are shown, none are put together as “others”.
6. Whoever has no INR wallet reads nothing about wallets in the log.

*Example:* a member without any rupees in VGC buys vegetables for ₹450. Food & Dining, Groceries / Vegetables, today 6:30 pm. It is saved. At the end of December: Food & Dining ₹892, 34% of everything; in it Groceries ₹830 and Beverages ₹62.

### 21.77 The VGC in Communities Stands at baroda.app

**Why:** the version with rupees only was made so that Cashfree could look at it. The owner on 30 December 2026: “Now what I want is flip the addresses of Baroda.app and new.baroda.app so that people can now start using it officially. Then we will integrate cashfree too after this flip… as things are really sorted and vgc hold no money we can actually replace baroda.app with new.baroda.app… as nature of business is still a marketplace.” Done the same day.

| Address | What stands there |
| --- | --- |
| baroda.app (also www.baroda.app, vadodara.app, www.vadodara.app) | The VGC in communities, for everyone |
| new.baroda.app | The earlier VGC: rupees only, made for Cashfree. VGC Admin’s own tools are here too |
| old.baroda.app | The original with tokens and points (§21.69), for VGC Admin and Vishal |

Where an earlier section of §21 says “new.baroda.app” or “the private site” for the VGC in communities, it means baroda.app from this day on.

1. **One account for both.** Name, email address and password are the same. Each address asks for the sign-in once.
2. **Nothing was moved from one version to the other.** On that day the earlier VGC had no open orders, no student fees and no rents, only one paused subscription between Vishal and Wolfpack, and 12 things on sale, 3 shops and 4 courses. They stay there. Whoever wants them in a community puts them up there.
3. **Links that were already sent keep working.** Invitation links of new.baroda.app lead to the same page at baroda.app. Links to single things of the earlier VGC (`/s/…`) lead to new.baroda.app. On the earlier VGC a line says where the VGC is now, with a button.
4. **A visitor without an account** sees at baroda.app: what VGC is, the communities that can be joined (only listed ones, never private or deleted ones, at most 24), prices, how it works, contact, Terms, Privacy, Refunds and the fixed rules. Whoever is signed in goes straight to Home. Single things on sale need a free account. *(reading)*
5. **Terms, Privacy, Refunds and Prices are new**, because the old ones described the earlier VGC. They say what §21.55 to §21.68 say: the seller gives the money back, always the whole price; the days are fixed; points can’t be bought and never become money; VGC takes no part of a sale at present; under 18 only with a parent’s yes.
6. **Only the public pages can be found by search engines.** Everything inside, and the earlier VGC, is kept out.
7. **The deletion of an account** by VGC Admin now also covers the communities: the expense log, widgets, saved things, drafts nobody else has seen, answers given to sellers in finished orders, the UPI ID, and the memberships. Where something with another person is unfinished, the community is named and the person stays in it until it is done. This closes the open point of §21.75.
8. **The way back:** the two addresses can be changed back in a minute; no data was changed for the move.

**Payments** are still practice. They become real only with Cashfree’s keys and the steps in the plan for it.
**What must never come in at this address without Cashfree’s yes,** because it would change the nature of the business: selling points for money, gaming, investment, lending, donations.

*Example:* a mother opens the link of Learn Maths that Vishal sent her in December, with new.baroda.app in it. She arrives at the same page at baroda.app, taps “Join Learn Maths” and signs up.

### 21.78 The Public Pages After the Owner’s Look, and the Payment Company’s Fee

*Added 2026-12-30 (2.289). On the day of the move the owner read baroda.app as a visitor, from Contact back to Home, and said what he saw. It changes points 4 and 5 of 21.77 and closes an open point of 21.55 and 21.74. What is Claude’s suggestion and not yet confirmed is marked “(reading)”. Live at baroda.app.*

**The pages**

1. **Home is a letter.** The owner: a list of courses, things and blogs would soon be cluttered, and choosing some of them would offend the others. So nothing that somebody offers stands there. The letter welcomes the reader, says what people can do together (a marketplace, teaching, writing, tests, contracts, points as a thank-you for good work, talking, and what they think of next), and leads to two buttons: join a community, or start one.
2. **The communities that can be joined have their own page,** `/join`, behind the first button. Everyone is on it, as before: only listed ones, at most 24. The order is mixed anew every few minutes, so that nobody is always first. *(reading)*
3. **WhatsApp comes first on Contact,** on the same number, and stands at the foot of every page. The owner: the people who will use this are used to WhatsApp and not to email. Complaints and questions about personal details can come by WhatsApp too.
4. **About:** the line that the owner also teaches and sells is gone, here and in the Terms, because the roles are clear without it. New in the table: the members of a community, who “take part in what the community has to offer, under the leadership of its Admin”.
5. **How VGC may earn later** is not written anywhere: the owner wishes it so. Prices says at present that VGC takes nothing, and any change will stand there before anyone is charged.

**Prices**

6. **Taxes may apply,** depending on what is sold and who sells it. The seller works them out and puts them into the price, so the price a buyer sees is what they pay.
7. The list of what members sell shows three things that look different: the kind, examples, and how it is priced.
8. **Points give a discount because a certain number of them takes ₹1 off.** Each community has its own number, shown before the order. How the number comes about is not explained there. Example: 100 points take ₹1 off, so 2,000 points take ₹20 off, and a cake for ₹400 costs ₹380.

**Whose part the payment company’s fee comes from** *(reading; the owner asked Claude to settle it)*

The question of the owner: Ravi is the Admin of a community and sells something there. The money is divided between Ravi and the seller, but the payment company charges the holder of the account, who is Vishal Gorana.

9. **The fee comes out of the Admin’s part.** So the seller’s percentage is what the seller gets. The Admin counts it among their costs, like the discounts and their own taxes.
10. If the Admin’s part is smaller than the fee, the rest comes out of the seller’s part. A seller may keep up to 100%.
11. An Admin who sells something in their own community gets both parts, and the fee comes out of what they get. So Ravi pays it, not Vishal.
12. **How:** of each payment, exactly the fee stays with the account of the platform, and the payment company takes it from there. The seller and the Admin get the rest. So the platform neither pays nor earns anything. The buyer never pays the fee on top.

| A cake for ₹400, the seller gets 80% | Without points | With 2,000 points |
| --- | --- | --- |
| The buyer pays | ₹400 | ₹380 |
| The seller gets | ₹320 | ₹304, and ₹20 from the Admin |
| The Admin’s part | ₹80 | ₹76 |
| Of this the fee, about ₹2.50 of every ₹100 paid | about ₹10 | about ₹10 |

13. It stands where a seller and an Admin agree on their split, before either of them says yes; in “Who does what?”; and in the INR wallet, because a little less arrives in the bank than the share shows.
14. **Not chosen: the payment goes to an account or a UPI ID of the Admin.** Then the seller’s part would lie with the Admin, who would have to pass it on by hand, and nobody could see whether the buyer has paid. *(reading)*

**Open:** Cashfree has to confirm that the platform’s part may be exactly the fee, and who answers when a buyer’s bank takes a payment back after it was divided: by their pages it is taken from the balance of the platform first.

*Note, 2026-12-30: point 9 is confirmed. The owner: “Yes, the fee comes out of the Admin's part.” Points 10 and 11 were explained to him in the same message, and he had nothing against them.*

### 21.79 Three Types of Communities, and a Clock for Each

*Added 2026-12-30 (2.290). The owner: “Let me fix some community rules. You see there can be 3 types of communities.” His reason: in a community that works with rupees only, everyone stays at 0 points per hour, so after six months they would all be closed: “I think for such communities, leaving vgc is not acceptable for sure.” He said yes to the proposal the same day (“Yes I agree with your all thoughts”). It changes what 21.23 and the fixed rules said about losing the account, and takes the place of the question “What do people come here for?” of 21.65. What Claude decided while building is marked “(reading)”. Live at baroda.app.*

**The three types**

| | Points only | Rupees only | Points and rupees |
| --- | --- | --- | --- |
| Things are | free, or cost points | free, or cost rupees | free, or cost points or rupees |
| Points take a part off a price | no | no | yes |
| Contracts and reviewed work | yes | no: a job is bought as a service | yes |
| Common pool | yes | no | yes |
| First on Home | reviewed work and contracts | lessons, things for sale, notes | your own points and what they bring in the common pool |
| Clock of six months | runs | never | runs |

1. The Admin chooses the type at the start. Nothing is chosen beforehand, and each type has an example and says who can stay.
2. In a community with rupees only, the word “points” appears nowhere: no wallet, no ledger, no pools, no discount, no sending. Its addresses for these lead to its own page. A test there gives marks.
3. A thing can stand in several communities. In each it has only what that community knows: its price in rupees in one, its price in points in another. A thing that would have no price in a community can’t be put there.
4. The type stands on the page of the community, on its landing page and in the list, so people know it before they join.

**The clock**

5. It counts for each community by itself: points in the wallet there ÷ the hours since joining there, rounded. When that is 0, 4,380 hours begin, half a year. Anything that lifts it above 0 stops the clock, also a gift. The next time it starts from the beginning.
6. A new member starts at 0, so the first points have to come within six months. This is said before anyone joins.
7. Two emails only: when it starts, with the day it ends, and 7 days before that day. In the last 30 days a line stands on Home too.
8. **Whoever runs out of time loses the place in that community only. The VGC account and all other communities stay.** The points left there are shared equally among the members whose own rate is above 0. What can’t be shared equally goes to the Admin’s pool.
9. Whoever comes back starts fresh, with 0 points and the full six months. *(reading)*
10. A contract, an order, a seat or a subscription that still runs goes to its end first. *(reading)*
11. The Admin of a community has no clock there. *(reading)*
12. With points and rupees, someone who only buys is also out after six months at 0. The form and the vote say so. So a tuition is better off with rupees only.

> **Example.** Meena’s mother pays for a tuition in a community with rupees only. She never earns a point there, and she stays for years. She also joined a community with points and rupees and did nothing there: after six months at 0 she is out of that one. The tuition and her account stay as they are.

**Changing the type**

| From | To | How |
| --- | --- | --- |
| Points only | Points and rupees | 75% of all members say yes (21.46) |
| Rupees only | Points and rupees | 75% of all members say yes. Everyone’s clock starts that day with the full six months, and the hours count from that day |
| Points and rupees | Rupees only | The Admin alone, but only while nobody there would lose a point: nobody has any, no contract is open, no work waits for its review, nothing that was paid with points still runs, and nothing there costs only points. The page says what is in the way |

13. Both votes work like the one of 21.46: they open by themselves at 75%, or the Admin closes them for good.
14. When a community becomes rupees only, what is left in the ₹ discount pool is the Admin’s own again. It never left their account. *(reading)*
15. A community that existed before counts as before: points only without a marketplace in rupees, both with one.

**In the server:** `communities.no_points` and `points_from`; `community_members.zero_at`, `clock_next`, `clock_step`, `clock_out_at`. `community_clock_set` winds the clock after every change of a wallet, `community_clock_tick` does what time does whenever someone looks at Home or at the community, and `community_clock_end` ends the place. `POST communities/{id}/rupees_only` with `look` says what is in the way.

**Not built yet:** hours given back (a contract, using up points) are not counted, and points can’t be stored in the common pool. Both come with the common pool view.

### 21.80 The Common Pool, for Use

*Added 2026-12-30 (2.291). The owner on 28 December: “It’s a modified PTS basically”, “only in points, which it shows depositor. How much points they deposited and how much they will get in hand, if they withdraw it right now.” On 30 December: “Ok go ahead and build the common pool feature for communities as we have discussed.” The rules are those he fixed on 21 and 22 December (the page “The common pool” of the fixed rules); none of them changed. What Claude decided while building is marked “(reading)”. Live at baroda.app.*

**Where it is.** Every community with points has one, also a community with points only. With rupees only there is none. It has a tile on Home (“Common pool: You get 16,982 now”), a card on the page about points, a line on the community’s page, and its own page.

**The page of the pool**

1. On top: what one would get now for everything one has stored, and what one put in.
2. The pool itself: all points in it, how many of them members have stored, how many were used up. Everyone in the community sees these three numbers. What one person has stored, only that person sees.
3. Every deposit on its own, with its day and what it would bring now, and a button to take it out.
4. A graph of what 100 stored points were worth: 7 days, 30 days, or all. It is level until the next change, as the rate graph of the original PTS page. It goes up when points are used up and down when points are stored, and never falls below 100.
5. What one did here before, with the row of the ledger, and the Admin’s words when they said no.

**Storing**

6. 2.5% are shared equally among the other active members, and what can’t be shared equally goes to the Admin’s pool. The rest stands under a code of its own and leaves the wallet.
7. Before the yes, the page says: how many are shared, how one’s points per hour change, what one would get by taking them straight out again, and how many are always one’s own. If the points per hour fall to 0, it says that six months begin.
8. A code is taken out whole, at any time. It brings the stored points × all points in the pool ÷ all stored points, less 2.5% for the others again.

**Using up**

9. 24 hours come back for 12,000 points, rounded to the nearest whole hour. So it begins with 251 points. The points leave the wallet only when the Admin says yes, and never come back.
10. The Admin sees with each question: the wallet and the points per hour before and after, since when the member is here, how many works were reviewed, and how much was used up before. Not what the member has stored. They answer yes or no, and can say why. *(what is shown: reading)*
11. One question at a time. The member can take it back until it is answered.
12. At least one hour always counts. Whoever would get back more hours than have passed gets all but one, and the page says so before. *(reading)*
13. Below 500 points per hour, using up lowers the rate instead of raising it. The page says so.
14. Points used for a discount go into the pool as before, but give no hours back: they already took something off a price. *(reading)*

**Contracts**

15. When a contract is fulfilled, its giver gets hours back, so that their points per hour stay about the same: points given × own hours ÷ points in the wallet before. This was in the fixed rules from the start and now really happens. The contract’s page says how many hours it was, only to the giver.

**A place that sleeps**

16. Whoever is at 0 points per hour for six months loses the place (21.79). With points stored, the place sleeps instead: the wallet is shared out, the stored points stay under their code.
17. Taking them out wakes it, and so do points that someone sends. The hours then begin anew. Home and the community’s page say so to the one it is about, and the members see it when they send points.

**The Admin**

18. The Admin can neither store nor use up, also not from the own wallet. What someone had stored before becoming Admin they can take out. *(second sentence: reading)*

**When someone goes**

19. Whoever leaves on their own keeps what they stored; to take it out, they join again. *(reading)*
20. When an account is deleted, its stored points count as used up, so they belong to everyone who stores. *(reading)*
21. A community can’t be deleted while someone’s place there sleeps with stored points. *(reading)*

> **Example.** Asha has 20,000 points and stores 10,000. 250 are shared with the others, 9,750 stand under her code. The pool then holds 1,33,750 points, 89,750 of them stored. Leela uses up 12,000 with the Admin’s yes, and 24 hours come back to her. The pool holds 1,45,750. Asha takes hers out: 9,750 × 1,45,750 ÷ 89,750 = 15,833. 395 are shared, and 15,438 arrive in her wallet.

**Checked on the server** with made-up members in a community that erased itself: the example to the last point, also with 40 members sharing; very large numbers; an empty pool; a second tap on every button; every refusal; sleeping and waking; a change of the Admin; a deleted account. All points together stayed the same each time, and the chain of the ledger had no break.

### 21.81 One Flow After a Blog, a Place of One’s Own, and the Link of a Thing

*Added 2026-12-31 (2.292). The owner deleted both communities on purpose, to see “what all things can take place and where they lead to”. He found: “Member may end up spending hours writing a blog but at the end feels bit disappointed as that blog or any item can't be shared with others as it is not linked to a community”; “a warning would have been better”; “These 4 things should be a single flow and not seperate paths”; Profile has “too many tiles and they are not very decorative or appealing”. To Claude’s sketch he said: “Yes, build all four parts including the link but even as an independent member without a community sharing is fine but then selling that involves money or/and points need will be same as what happens when it's a part of a community. Only the member is by default admin of his own unlisted community.” What Claude decided while building is marked “(reading)”. Live at baroda.app.*

**A place of one’s own**

1. Every member over 18 has a small community of their own, with themselves as its Admin. It is made the first time they need one: when they put something there. Until then it is only shown as a choice, “Your own place”. *(when it is made: reading)*
2. It is on no list, open to whoever has its link, and has points and rupees. All rules are those of any community. Its Admin’s pool begins with 10,000 points, as everywhere.
3. What its member sells there needs nobody’s yes, and there is no share to agree on, because the Admin and the seller are the same person.
4. While nobody else is in it, it does not appear in Chat, and Home shows the member’s own things instead of an empty community. In the lists it stands after every other community. *(reading)*
5. Nobody reviews there while its member is alone, because a committee needs others. *(follows from the rules)*
6. It is called “Asha’s place”. Its Admin can give it a real name once; from then on the name stays, as in every community, and it can go on the list. Everything in it stays, and the ledger says what it was called before. *(reading)* The fixed rule about names says so now.
7. Someone under 18 has none, because they can’t run a community. What they choose is kept until they join one.
8. When an account is deleted, its own place goes with it. If others are in it, it stays, without the person’s name in its name.

**Where may it go? One page after a blog**

9. After a blog is saved, one page opens with four switches: people read it, members review it, sell it as a thing, teach from it. As many as one likes. “People read it” is on from the start.
10. The community is asked once, for all four. One can also choose one that one joins with this.
11. Reading (shelf, price or free, a line about it, tags, comments) and the review (how long it took, what to look at, who can judge) are filled in right there. Selling and teaching have longer forms, which open next, one after the other, with the title filled in.
12. One button publishes everything: “Publish: 3 of 4”. Or “Not yet, keep it for me”: the choices are kept with the blog, and it shows as ready on Home and on Profile.
13. Where a community does not let a member write, sell or teach, that switch says who can.
14. A review can’t be in a community where the writer is the Admin. Then another community reviews it, or the wish is kept until there is one.
15. What it does already stands there as done, with a way to change it.
16. Volumes, and works from before, keep their own pages. *(reading)*

**Told before, not after**

17. Whoever is in no community with others reads this before writing, selling or teaching: what works now, and what comes only with a community.

**The link of a thing**

18. A blog, a volume, a thing on sale, a shop, a course and a test each have a link at baroda.app/r/…. Its maker finds it on the page of the thing.
19. It opens without an account. What is free to read is there in full. Of a paid text one sees the beginning; of everything else what it is, what it costs, its pictures and its next dates.
20. Never shown: who bought or read it, a phone number, an email address, an address or the link of a lesson. The maker’s name is not shown if they are under 18.
21. In a private community only its members can open it; the link then says only that. What is not on the list opens only with the complete link, which carries a key.
22. In an open community on the list, an account is enough to buy, at the full price (21.39). To like and to comment, and in every place that is not on the list, one joins it first, through its own page with the rules. After signing up or joining one comes back to the thing.
23. WhatsApp shows its title, a line and its picture. Search engines are asked not to list it. *(second sentence: reading)*
24. Each page has a way to tell VGC that something is wrong with it.

**Profile**

25. On top the photo, the name and the Member ID. Then four coloured tiles with real numbers: what you made, the expenses of this month, your orders, communities.
26. The INR wallet, log sheets and children stand below them, only for those who have them.
27. Settings (password, delete my data, sign out) and About VGC (fixed rules, prices, terms, contact) are one line each.

**Home without a community**

28. What is ready to go out, the four newest things one made, this month’s expenses, and one quiet line to find a community.

> **Example.** Asha is in no community. She writes “How I learned to swim at forty” and reads before it that whoever gets her link can read it. After saving, she switches on “People read it”, chooses the shelf and leaves it free, and switches on “Members review it”: two hours. She taps Publish. Her blog now stands in Asha’s place, and she sends its link to five friends, who read it without an account. The review waits. A week later she joins a community and submits it there with what she had chosen.

**Checked on the server** with made-up members, each time undone at the end: the place is made once and not twice; refused are a second name, a list without a name, and a place for someone under 18; others don’t see it; the ledger has no break after it gets its name; choices are kept and removed; a link without its key, or with a wrong one, shows nothing; a paid blog shows only its beginning; a deleted account takes its place with it. On the pages: the whole way from the four switches to the form for selling, as a visitor, as a member, and as someone under 18.

### 21.82 Young Members in Your Care

*Added 2026-12-31 (2.293). The owner: “I think you might need to use a better vocabulary instead of your children where existing members act as parent or guardian for helping members below 18 to get registered.” Live at baroda.app.*

Whoever says yes for a member under 18 can be a guardian, not only a parent. So the words of 21.68 change. The rules don’t: the adult is over 18 and has confirmed their address, has 7 days to answer, and answers for what the young member does.

| Where | Before | Now |
| --- | --- | --- |
| Profile, and the page itself | Your children | Young members in your care |
| Under it, while someone waits | Asha waits for your yes | Asha waits for your approval |
| On the page | – | You said yes for these members as their parent or guardian. Until they are 18, you see here which communities they are in |
| Subject of the email to the adult | Asha asks for your yes on VGC | Asha asks for your approval on VGC |
| Terms | what the child does | what the young member does |
| Privacy | Children; a parent sees… | Members under 18; the parent or guardian sees… |

“Parent or guardian” stands wherever the adult is meant, as in the original (2.1.2). Examples about a family, such as Meena’s mother and the attendance sheet, stay as they are.

### 21.83 The Seller Sets How Long a Delivery Takes

*Added 2026-12-31 (2.294). The owner, after trying to sell something: “There is a 30 days cap … there can be some products, where you have to actually take an order and then manufacture it, then ship it, and in shipment there can be delays because the distance is too much … So every single time it is not possible to meet this strict 30 days thing … he should fill in the approximate, or say on the safe side, maximum number of days a product may take to be delivered once an order is placed … The seller needs to do calculation on his own, and … he specified that number instead of the strict 30 days policy.” What Claude decided while building is marked “(reading)”. Live at baroda.app.*

This replaces “It comes: 30 days at most” in the table of 21.54. The original had the same idea with 1 to 90 days (2.20). The earlier version at new.baroda.app keeps its 30 days (21.10).

1. For everything that is delivered or done once (a thing to keep, a thing to borrow, a digital thing, access for always, a job), the seller must say how many days it takes at most, from the order until the buyer has it. Without this number it can’t be put on sale.
2. The number is the seller’s own: 1 to 365. *(a year at most: reading)*
3. The form says what to count: buying the material, making it, packing, the way there, and some days for delays. It shows on which day someone who orders today has it.
4. The buyer reads “It comes within 35 days” on the page of the thing, and “With you by Thu, 4 Feb at the latest” before ordering. *(the second line: reading)*
5. When the seller says yes to an order, they name the day. It can be sooner than the number says, never later.
6. The rest stays: when the promised day is over and nothing came, the buyer can cancel at once; 7 days later it goes back by itself, and the whole price comes back.
7. If the seller changes the number later, orders that run already keep theirs.
8. The day of a ticket stays within 30 days of the order, and a pass within 31.

**Real rupees: still open**

The payment company holds a payment for 45 days at most. After that the money goes to VGC and not to the seller (21.10). That is where the 30 days came from. Points and free things don’t need the limit. As long as orders in rupees are practice, nothing can go wrong. When real payments begin, the server refuses a payment in rupees at the order for something that takes longer than 30 days, until it is decided how it is paid instead.

> **Example.** Meena carves chairs after they are ordered: 20 days to make one, 10 on the way, 5 to be safe. She writes 35. Ravi reads on 31 December that it is with him by 4 February at the latest, and orders. Meena says yes and names 30 January. On 31 January nothing has come: Ravi can wait, or cancel and get everything back.

**Checked on the server** with test members, undone at the end: no number and 366 days are refused; an order over 60 days runs with points; a day later than the listing is refused; a real payment that has waited 50 days can’t be “put right” any more, a practice order can.

### 21.84 Two Prices: an Advance With the Order, the Rest When It Is Ready

*Added 2026-12-31 (2.295). The owner, asked how something that takes longer than 30 days is paid: “Meena needs to specify how much is the down payment she wants for the job to start, because without money, it is she who is vulnerable. Okay, and we need to protect our creators, because buyers, they keep changing sites, so she needs to decide. Okay, if the product is going to take longer, she may keep an upfront advance sort of thing, or part A of the thing, and part B comes when the product is ready … she should be able to put two prices. So buyer pays once when he is placing the order, and second when the product is ready, to be shipped or to be delivered or whatever.” What Claude decided while building is marked “(reading)”. Live at baroda.app.*

**The seller’s choice**

1. For everything that is delivered or done once, the seller chooses when the buyer pays: all of it with the order, or in two parts. In two parts they write two prices: with the order, and when it is ready. The page shows both together. It works in rupees, in points, and with both.
2. How big the advance is, is the seller’s own decision. There is no upper limit; each part is at least ₹1 or 1 point. *(Confirmed by the owner on 2026-12-31: “No limit, the seller decides how much she wants.”)*
3. A price in rupees for something that takes longer than 30 days is always in two parts, because the payment company holds a payment for 45 days at most (21.10). With points the seller is free. *(reading)*
4. The buyer sees both amounts on the page of the thing and before paying.

**What happens**

| When | What follows |
|---|---|
| The order | The buyer pays the advance. Until the seller says yes (7 days at most), the buyer can cancel and gets it back. |
| The seller says yes | They begin. From now on the advance is safe for them. |
| The buyer changes their mind after that | They can stop until they have paid the rest. The advance stays with the seller, and nothing more is due. *(reading)* |
| It is ready | The seller says so and shows it with a picture, a link or a few words. The buyer has 7 days to pay the rest. *(7 days: reading)* |
| The rest is not paid in 7 days | The order is over, and the advance stays with the seller. *(reading)* |
| The rest is paid | Now it is sent or handed over. The promised day moves by the days the seller waited for the payment, but is never more than 30 days after the payment. *(reading)* |
| The seller can’t do it after all, or the promised day is over before it was ready | Everything goes back, the advance too. *(reading)* |
| It came, and something is wrong | As before (21.54), and the whole price goes back: both parts. |

5. Nothing can be sent before the rest is paid.
6. Points for a discount are used when the rest is paid. The advance is always paid in full. *(reading)*
7. If the seller can bring only a part of what was ordered, both prices become smaller, as long as it isn’t ready yet.
8. An advance in points waits like every price in points (21.55): after the yes the buyer can’t take it back, but the seller gets it into their wallet together with the rest, or when the buyer stops. *(reading)*
9. An advance in rupees is divided between the seller and the Admin like every payment in rupees (21.55). With real payments it goes to the seller when they say yes.

**Before real rupees begin**

Orders in rupees are practice for now. When paying is built, two things belong to it: the seller’s yes must send the advance on at the payment company, so that it doesn’t wait longer than 45 days; and when an advance has to come back later, it comes from the seller, as every refund does.

A correction to 2.264 on the way: an order that didn’t come goes back by itself 7 days after the **promised** day, as the pages always said. The server had counted from the last day the listing allows.

> **Example.** Meena carves a chair in 50 days. She writes ₹300 with the order and ₹700 when it is ready. Ravi orders on 1 January and pays ₹300. Meena says yes and names 20 February.
> - Ravi finds another chair on 10 January and stops: the ₹300 stay with Meena.
> - Or the chair is ready on 15 February: Meena shows a picture, Ravi pays ₹700 within 7 days, and she sends it.
> - Or the wood breaks, and Meena can’t do it: Ravi gets his ₹300 back.

**Checked on the server** with test members, undone at the end: every row of the table, in points; in practice rupees the good way, a discount on the rest, a payment five days after it was ready, and a buyer who stops; 60 of 90 points when only two of three pieces come; the pieces that were not sold can be sold again.

### 21.85 The Buyer Can Pay Everything With the Order

*Added 2026-12-31 (2.296). The owner, about 21.84: “Even buyer can have a choice to pay everything upfront itself.” What Claude decided while building is marked “(reading)”. Live at baroda.app.*

1. When something is paid in two parts, the buyer is asked while ordering: “When do you want to pay?” In two parts, or everything now. In two parts is chosen at first. *(reading)*
2. Everything now is still two payments, the advance and the rest, made at the same moment. So all rules of 21.84 stay, and the buyer loses nothing by paying early. *(reading)*
3. The seller doesn’t have to say that it is ready and doesn’t wait for a payment. They prepare it and send it.
4. Points for a discount can be used at once. They take something off the rest, never off the advance, as in 21.84. *(reading)*
5. With several things in one purchase the choice counts for all of them that are paid in two parts. *(reading)*

| When everything was paid with the order | What follows |
|---|---|
| The buyer cancels before the seller’s yes | Everything comes back. |
| The buyer stops after the yes, before it is sent | The advance stays with the seller, and the rest comes back. *(reading)* |
| It is on its way or has come | The buyer can’t stop it any more. If something is wrong, 21.54 counts, for the whole price. |
| The seller can’t do it, or it is late | Everything comes back. |
| The seller can bring only a part of what was ordered | Both payments become smaller, and the difference comes back. |

6. **More than 30 days, in rupees.** The payment company holds a payment for 45 days at most. So with real payments both parts go to the seller when they say yes, and if the seller can’t do it, they give everything back. The buyer reads this before choosing. Orders in rupees are practice for now. *(reading)*

> **Example.** Meena’s chair costs ₹1,000: ₹300 with the order and ₹700 when it is ready. Ravi pays the ₹1,000 at once.
> - Meena says yes, carves it and sends it. Ravi has nothing more to pay.
> - Or Ravi stops while she is still carving: ₹300 stay with Meena, and ₹700 come back to him.
> - Or the wood breaks, and Meena can’t do it: ₹1,000 come back to him.

**Checked on the server** with test members, undone at the end: every row of the table and the good way, in points; in practice rupees with a discount on the rest, the good way and a buyer who stops; paying in two parts works as before, and for something with one price the choice changes nothing.

### 21.86 The Seller Splits the Price in Percent

*Added 2026-12-31 (2.297). The owner: “for any item, the seller can split part one and part two in percentage of the original payment rather than in the numbers. Like what percentage out of the 100% needs upfront, and the remaining part goes in the second thing.” Live at baroda.app.*

1. The seller writes one price, as for everything else. With “In two parts” a slider appears: how many percent of the price come with the order, from 1% to 99%. The rest comes when it is ready. This takes the place of the two price fields in 21.84, point 1.
2. Both amounts stand above the slider and change with it, so nobody has to calculate. The slider begins at 30%. *(reading)*
3. With a price in rupees and one in points, the same percentage counts for both. *(reading)*
4. The advance is rounded down, to the paisa or to the whole point, and each part is at least ₹1 or 1 point. So the price is at least ₹2 or 2 points. *(reading)*
5. The buyer sees the amounts, not the percentage. *(reading)*
6. What was put up for sale before keeps its amounts until the seller changes it. Then the slider stands at the nearest percentage.

> **Example.** Meena writes ₹1,000 and moves the slider to 30%: ₹300 with the order, ₹700 when it is ready. At 50% it would be ₹500 and ₹500. If she raises the price to ₹1,200 and leaves the slider at 30%, it becomes ₹360 and ₹840 by itself.

### 21.87 Who Opens the Link of a Thing Signs In First

*Added 2026-12-31 (2.298). The owner: a member can put a bicycle on VGC, write their own QR code or UPI ID into the description and send the link. The buyer needs no account to see it, and the two trade past VGC: “VGC is just a window then … and we don’t want that to happen.” So: “when a member shares a link … to view the content of the link, a member must log in his account … if you want to see something, you must log in. Then only you can see the content. As simple as that. However, if you are a community and the link is being shared as a community, at that time you can see, because the landing page should always be visible regardless of the member is logging or not … Either we make money as a platform, in the long run, or we make users.” What Claude decided while building is marked “(reading)”. Live at baroda.app. This changes 21.81, points 19 and 23.*

1. The link of a blog, a volume, a thing on sale, a shop, a course or a test shows its content only to someone who is signed in. It makes no difference whether it is free or has a price.
2. Before that one sees what kind of thing it is, its title and the name of its maker, with two buttons: “Make my free account” and “I already have an account”. *(reading)* If it stands in a community, that community is named there, with the way to its page.
3. No picture, price or description is shown, and the server doesn’t give them out either. A title or a name with a phone number, a web address or a UPI ID in it is left out. *(reading)*
4. After signing in, or after making an account and confirming the email address, one is on the page of the thing.
5. WhatsApp shows the title, the name and the sign of VGC, no longer the picture: a QR code could be in it. The maker is told to send a photo along if they like. *(reading)*
6. The landing page of a community stays open to everyone, without an account.
7. A place of one’s own (21.81) is one person and not a community yet. Its page can still be opened with its link, but what its owner wrote and showed there comes after signing in. Once it has a real name, it is a community, and its page is open to all. *(reading)*
8. Two people who both have an account may still agree between themselves. That is accepted for now: they have come to VGC. *(owner: “what we need is people to sign up and get registered with VGC”)*

> **Example.** Vishal sells his bicycle and sends the link to Ravi. In WhatsApp Ravi sees “Bicycle, by Vishal”. He taps it, makes his free account, confirms his email address, and the bicycle opens with its photos and its price. Without an account he sees no more than the title.

**Checked on the server** with a made-up seller, undone at the end: a QR code in the photo and a UPI ID in the description never leave the server before signing in; a phone number or a UPI ID in the title hides the title; a maker under 18 is not named; a private community says only that; without its key a link says nothing. On the live site a real link was opened without an account. On the pages with made-up data: signing in leads back to the thing.

### 21.88 Three Parts of a Payment, by Design

*Added 2026-12-31 (2.299). The owner: “in the long run … like to maintain the app, storage space … there will be expenses that needs to be paid in INR … by the time we will register VGC also … as a licensed thing, and then we can charge, right now making community is free, but then in future it won’t be free … any payment that goes through cash free, that payment will be splitted in three parts actually. One goes to the VGC, that is the registered entity. The second goes to the admin of the community. And the third goes to the seller who is selling something in a community … That is by design. However, at the moment, VGC is not charging anything, and the split looks like it is only in two parts.” Nothing of this is built yet, and nothing changes for members now.*

1. Every payment in rupees has three parts: the seller’s, the Admin’s and VGC’s. VGC’s part is 0% now.
2. In a place of one’s own the seller and the Admin are the same person, so there are two: that person and VGC. *(follows from 21.81)*
3. When real payments are built, all three parts are there from the first day, so that later only a number changes. A changed number counts for orders made after it. *(second sentence: reading)*
4. Starting a community is free now and is to cost something once VGC is registered. The gap the owner named: someone who sells from their own place, without a community, would pay nothing. VGC’s part of each payment closes it, because it counts there too.
5. The public pages stay as they are until then (21.78): they say what is true today, that VGC keeps nothing of a sale.

**Open, for the time when VGC is registered:** how large VGC’s part is; whether it comes out of the Admin’s part, the seller’s or both; what starting a community costs, and whether that counts for communities that exist already. Everyone is told before anything changes.

### 21.89 What Stands in a Community Opens for Everyone

*Added 2026-12-31 (2.300), some hours after 21.87. The owner: “whenever there is a selling, be it a blog or whatever … can be in points … rupee, whatever … If that thing belongs to a community, the page should be openable, like the content of the page can be viewed. But if that page belongs only to the individual and it is not linked to any community in VGC, then what you have said is fine.” What Claude decided while building is marked “(reading)”. Live at baroda.app. 21.87 now counts only for things that stand in nobody’s community.*

| Where the thing stands | Who sees its page |
|---|---|
| In a community | Everyone who has the link, also without an account |
| In a private community | Only its members, as before (21.61) |
| Only in the maker’s own place | Its title and maker for everyone, the rest after signing in (21.87) |

1. It makes no difference whether it is free or is sold for points, for rupees or for both, nor what it is: a blog, a volume, a thing, a shop, a course or a test.
2. What a paid text shows is still only its beginning. The address of a session and the phone number or email address of its maker are never shown, and a maker under 18 is not named. *(as in 21.81)*
3. To buy, to take a place or to take a test one needs an account; to like or comment one joins the community. *(as in 21.81)*
4. WhatsApp shows the picture and the first words again when the thing stands in a community. *(reading)*
5. A thing that stands in a community and in its maker’s own place counts as the community’s. *(reading)*
6. A community that is not on the list still needs its own link, the one with the key. *(reading)*
7. Whoever gives their own place a real name has a community (21.81), and what stands there opens for everyone from then on, also while they are alone in it. *(follows from 21.87, point 7)*

> **Example.** Meena puts her birthday cake into Kosmo Unlimited and sends the link to Ravi, who has no account. He sees the photo, ₹400 and what Meena wrote, and makes an account when he wants to buy. Vishal sells his bicycle only from his own place. Ravi sees “Bicycle, by Vishal”, and the photo and the price after signing in.

**Checked on the server** with a made-up seller, undone at the end: the same bicycle only in the own place, in a named community that is not on the list (with and without its key), in one on the list, in a private one, and in a community and the own place together. On the live site a real thing in an own place still tells only its title and maker. There was no community on the live site that day, so the open page was seen only with made-up data.

### 21.90 Sign Out on Profile, No Settings Page

*Added 2026-12-31 (2.301). The owner: “Sign out button should be on profile page as it was and not part of setting page. Also setting page is actually doing nothing other than change password as edit profile is already accessible from profile page itself.” Live at baroda.app. This changes 21.81, point 27.*

1. “Sign out” stands at the end of Profile.
2. The Settings page is gone. Its old address leads to Profile.
3. “Change password” and “Delete my data” are one line each on Profile, as they were before 21.81. “About VGC” stays a line of its own.
4. “Edit profile” is only the pencil on the card at the top. The email address, which only Settings still showed, stands on that card again. *(reading)*

### 21.91 A Description Is Drawn on the Page of a Link, Never Printed as Code

*Added 2026-12-31 (2.302). The owner opened the link of his bicycle (21.81): “it was very unpleasant as the page is full of some unrendered thing.” Live at baroda.app.*

1. The full description of a thing, of a shop and of a test is drawn on the page of its link as on its page inside: headings, lists, pictures, and an HTML block as the small page it is.
2. Until then it was printed as it is stored, so an HTML block filled the page with code. An empty description showed its empty code too; now it shows nothing.
3. Who sees the description at all stays as in 21.89.

### 21.92 Buying Straight from a Link, Without Joining

*Added 2026-12-31 (2.303). The owner looked at the link of his bicycle (21.81) twice. Not signed in, it asks for an account: “So that’s right.” Signed in, it showed the bicycle, then led to the seller’s place, which had to be joined before the button to choose how many and to buy appeared: “This is not a good experience.” Live at baroda.app.*

1. Whoever is signed in and opens the link of a thing comes straight to its own page. There they choose how many and buy, or put it in the cart. A course opens with its dates, a test with its page, a blog with all of it that is free.
2. They pay the full price in rupees and join nothing. This holds for a member’s own place and for a community that is not on the list. For a community on the list it was so already (21.39).
3. Joining stays for what belongs to members: points, for paying and for a discount, likes and comments.
4. A private community stays for its members only, also with the link.
5. The link is what lets someone in. The server keeps that this person has it, so that the page opens again without the link. When the community gets a new link, the old one lets nobody in any more. Nobody is shown who opened a link, not the Admin either. The rows go with the account and with the community. The privacy page says so.
6. What someone sees only by a link is in no list, neither in the Marketplace nor in the Academy. So there is no “Save” on it, and “Copy link” copies the complete link.
7. Its maker, who opens their own link, sees it as others do and reads: “This is yours. Other people can buy it here.”
8. On the page of a thing, buying now stands right under the price, and for a buyer the description is open instead of folded.
9. What this replaces: point 22 of 21.81 asked people to join every place that is not on the list first. That was a reading of the assistant, not a wish of the owner.

**Checked on the server** with a made-up seller and buyer, undone at the end: no link, a wrong one, the right one, opened twice, a new key, a named community not on the list, a private one, one on the list, a thing taken off; paying in rupees works, paying in points is refused until one joins, and the Marketplace doesn’t list it. **On screen** with made-up answers of the server: from the link to the order in three taps. Nobody has bought from a link with a real account yet.

### 21.93 Unpublish, and Send It Back to Your Blogs

*Added 2026-12-31 (2.304). The owner, about a blog of Vishal’s: “when [he] is trying to unpublish it or send it back to my blog, right now he is not able to do that.” Live at baroda.app.*

**What was wrong.** Two things. A blog in the Library could be taken off, but only on its page there, under the comments, and it was called “Take it off”. And whoever chose “teach from it” got a second page with the same name in the Academy; that page could only be thrown away, “gone for good”, and nothing said that the blog itself was still in Your blogs.

1. **Unpublish** stands on the page of one’s own blog, in the card “The Library”, and on its page in the Library right under the title. Volumes have it too.
2. Before it happens, the page says what follows: it leaves the Library, only its writer sees it, it is back in Your blogs with its likes and comments, and it can be published again. Whoever paid for it can still read it. Links that were sent stop working; published again, it has a new link.
3. A page in the Academy that is published has **Unpublish** under its title. Dates still to come have to be cancelled first, as before (21.53).
4. A page in the Academy that nobody else sees has **Send it back to your blogs**. When the blog it was made from is still there, only the page in the Academy goes, and the writer lands on the blog. Otherwise the page itself becomes a blog that only its writer sees.
5. When people booked a date of it, the page stays for them, and nobody new sees it. Courses of the earlier VGC stay in the Academy with their lessons.
6. From now on a page in the Academy remembers which blog it was made from. For older pages it is the writer’s blog with the same name.
7. “Throw it away” stays for a page without a blog. With its blog there, sending it back is the same thing, so there is only one button.

**Checked on the server** with made-up works of a test member, undone at the end: made from a blog, an older one found by its name, one without a blog, someone else’s, twice, while it is published, after a date was held, with only a cancelled date; publishing, unpublishing and publishing again. **On screen** with made-up answers of the server, all four ways. Vishal’s own page was only read, not changed: he sends it back himself.

### 21.94 Home for a Member without a Community, and the Same Way in Every Feature

*Added 2026-12-31 (2.305). The owner: “What a member can do once he has signed up … but he didn’t get any link to a community, or he has not started a community … he should see the tiles of these features in a very attractive and decorative way. Once in the feature, he can choose whether he wants to post something … and what he wants in return. And does he want it to be a part of a community?” Live at baroda.app.*

**What was wrong.** Home of such a member had one button and otherwise nearly nothing. The Library, the Academy and the Marketplace showed only their own empty place, and the notice before writing led away to the list of communities.

1. **Home** of whoever is in no community with others asks “What would you like to do today?” and shows five large tiles: **Blogs, Marketplace, Sessions, Test papers** and **Expense tracker** (with what was spent this month). Things that wait stand above them, what one made stands below.
2. What needs other people stands apart, under **“Together there is more”**: points for work, contracts, chat and groups, log sheets, a common pool. From there one starts a community or finds one. Members in a community keep their Home as it was.
3. **Inside each feature** the first card shows the same three steps: you make it; you say what you want in return (nothing, points or rupees); you choose where it goes. Below it stands what others have put there, from all communities together.
4. **“Where does it go?”** has three answers: **only to people with my link** (one’s own place, 21.81), **into my own community**, or **into a community that is there** (one joins with it, and answers what its Admin asks). When no community is on the list, the third says so, and that it can be moved there later.
5. **Into my own community:** the thing is saved first. Then the page asks for the name of the community, where it is and whether it stands on the list. The thing is the first one in it. “Not now” leaves it with the link only. So nothing that was written gets lost.
6. For someone without a community the price is asked **before** the place, in blogs, volumes, tests and things for sale. A session gets its price with its days, as before. For members of a community the order stays.
7. With a price only in points and no community with others, the page says that only members can pay with points, and that rupees or free works for everyone else with the link.
8. **Under 18** there is no own place and no own community (21.81): their tiles are the same, and the third step is a community they join.

**No change on the server.** Checked on screen as a new member with and without a community on the list, with an own place, under 18, as a member of a community (nothing changes there), on a narrow phone and on a computer.

### 21.95 Articles, Live Sessions, Tests & Quizzes: Three Features, Each Complete in Itself

*Added 2026-12-31 (2.306). The owner: “Everything about blog stays in the blog … Similarly, session should also be a standalone … it’s all either online or offline thing that you are conducting … Blog is something that once written it stays there, whereas session is … something that you conduct, and the third one, the test, should also be like blog and this session … the current academy, what we have, should be actually be placed like this.” He left the words to Claude. Live at baroda.app.*

| Feature | What it is | Its four parts |
|---|---|---|
| **Articles** (earlier: Blogs) | Something written, which stays | Library · Your articles · Saved · Bought |
| **Live Sessions** (earlier: in the Academy) | Something one conducts, online or in person | What’s on · You host · Saved · Your seats |
| **Tests & Quizzes** (earlier: in the Academy) | Questions one sets, and others answer | Take one · Your papers · Saved · Your results |

1. **The word “Academy” is no longer used** for members. A poem, a story or a guide is still called that; “article” is the word for all of them together. On the tile the word “blog” stays, because people know it.
2. **Each page holds everything about its feature.** What waits (a seat somebody asks for, a paper to mark) and what is new stand in the part they belong to, with a number on it. “I have seen it” on the one page does not touch the news of the other.
3. **You host** shows the next dates, everything one offers, who came, and the points from sessions. **Your papers** shows the tests one has set and their own points. Before, both were one sum.
4. **The Admin** has one switch for Live Sessions and one for Tests & Quizzes, and says for each who may do it: everyone, only the Admin, or chosen people. What an Admin had said about the Academy before counts for both, until they change one of them. Each change is written down for all members, as before.
5. A community that switches tests off keeps its sessions, and the other way round. What runs already goes on to its end.
6. **Own colours:** sessions pink, tests amber, articles violet, marketplace green, everywhere the same.
7. “Take it off” on one’s own test is now called **“Unpublish”**, as with articles and sessions (21.93).
8. **Links sent before keep working:** pages of sessions and tests keep their address, and the old address of the Academy leads to the right one of the two.

**Server:** part `tests` and deed `test` in the design of a community; sums and news apart. Checked on the server with a made-up community, undone at the end: an older design counts for both; one switched off without the other; a test refused where tests are off, a session refused where only the Admin may hold them; news seen apart; points apart. Checked on screen: with and without things there, as a member, as the Admin, under 18, in communities with only rupees and only points, on a narrow phone and on a computer.

### 21.96 The Marketplace and Contracts, Each in Four Parts

*Added 2026-12-31 (2.307). The owner: “the browse window is where buyers will be browsing, searching, filtering … there should be a second tab within the marketplace that shows … if you want to post your item, and then there should be a third tab that handles … orders for the seller, and … the fourth one … is your previous order for the buyers … Similarly, for contracts … there are givers and takers … by vocabulary it can be improved.” He left the words to be chosen.*

| Feature | Its four parts |
|---|---|
| **Marketplace** | Browse · Your items · Sales · Purchases |
| **Contracts** | Find work · You hire · Applied · Your work |

1. **Browse** is only for buying: search, shelves, shops, filters, saved things, the cart. Nothing of one’s own work as a seller stands there.
2. **Your items** is where one puts something on sale (one thing, a shop, or something in one’s shop) and sees all that one has on sale.
3. **Sales** holds the orders one has to answer, the discounts that come from the Admin, the INR wallet, and what runs and what is over. **Purchases** holds what one ordered, what one has to say by which day, and what is over.
4. What waits stands in the part it belongs to, with a number on it. “I have seen it” in the one part does not touch the news of the others.
5. **The client** is who needs something done and gives the points (in earlier parts of this document: the giver). **The contractor** is who does it and gets the points (earlier: the taker). Every rule of contracts (21.32 and after) stays exactly as it is; only the two words change. The first of the fixed rules explains both.
6. **Find work** shows what is open, with search, the kinds of work, and the order (closes first, most points, fewest points). **You hire** shows one’s own contracts by what they need: waits for you, being done, open for proposals, not published yet, over. **Applied** shows where one asked or sent a proposal. **Your work** shows what one does now and what one did.
7. Whoever is not a member of a community sees only Find work there.
8. **Own colours:** marketplace green, contracts blue, everywhere the same.
9. An item that was taken off has a button “Put it on sale again” on the page of the work.
10. **Links sent before keep working:** the old page of orders leads to Sales or Purchases, whichever waits.

**Server:** news of the Marketplace can be seen per part (`library_news`, `trade/seen` with `of`); the sentences of contracts say client and contractor; the letter to a seller leads to Sales. Checked on the server with made-up rows, undone at the end: news seen apart, and everything at once without a part, as before. Checked on screen with made-up members: full and empty, without a community, with a young member in one’s care, the Admin, someone from outside, a community where only chosen people may do contracts, points only and rupees only, a small phone, a computer.

### 21.97 The Button Wallet, and What Someone Alone Has

*Added 2026-12-31 (2.308). The owner: “expense, INR, and points … these three things are related with finance. So I think there should be one more tab about finance … a proper navigation button.” And: “when a member is operating in his individual capacity … certain features he just can’t access … Point ecosystem exists only for communities … the log sheet and the widgets, that is also for communities only.” He left the name of the button to be chosen.*

**A. The button Wallet** (Home · Chat · Explore · **Wallet** · Profile)

| What stands there | For whom |
|---|---|
| **Your points** | Whoever is in at least one community with points. In several, one chooses on the card whose points stand there, and that choice stays |
| **INR wallet** | Whoever has sold something for rupees, or has a share in such a sale as an Admin. Not for whoever only buys, and not for an Admin without any sale |
| **Expense log** | Everyone. A tile below the two wallets. Where there is no wallet it stands alone, large |

1. Someone in communities with rupees only never sees a points wallet. As soon as they are in one with points too, it is there.
2. The points card shows what the points take off when buying, what is stored in the common pool, what waits in escrow, and until when a place is open, each only when there is something to show. The Admin also reads there what they look after.
3. Practice is never added to real money. While payments are practice, the INR wallet says so.
4. Whoever is in no community reads there that points come with one.
5. INR wallet and expense log are no longer on Profile. Profile has three tiles: what you made, your orders, communities.

**B. Someone alone, in no community**

| They have | They don’t have |
|---|---|
| Articles, things to sell, live sessions, tests: free or for rupees | Points of any kind, a price in points |
| A link for each thing, to send | A discount by points |
| Private groups | A common chat, messages of an Admin |
| The expense log | Contracts, reviews for points, a common pool |
| Orders, and the INR wallet once they sold something | Log sheets and widgets |

1. **Every link stands by itself.** Whoever buys the first article of a member is not told that there is a second one. Nothing on the page leads to the other things of that member, there is nobody to follow, and what is new is not announced. In a community its members find everything by themselves.
2. **The own place** (21.81) is no community. Only its owner sees it. It has no points, no contracts, no chat, no log sheets, no landing page, and nobody can join it, also not with its key.
3. **With a name it becomes a community.** The owner then chooses what counts there: points and rupees, or rupees only. With points the Admin gets the 10,000 points that every new community gets. What stands there stays, and its links keep working.
4. **Private groups without a community.** Any member over 18 can start one. It is always private. People come in by invitation, by their Member ID (such as VGC51); nobody is shown a list of who is on VGC. Until they say yes only their Member ID stands there, not their name. To a Member ID that can’t be invited the answer is always the same sentence, whatever the reason. Under 18 there is none, as before.
5. **The common chat** is only in communities: what one writes there every member can read without being invited, until it is hidden after reports (21.48).

**The two places that were there already** (their owners’ own, both with 0 points and nothing running) follow the same rule since this day. One line in the ledger of each says so. Nobody lost anything.

**Checked on the server** with made-up rows, undone at the end: an own place without points, contracts, chat, log sheets and landing page; naming with and without points; private groups by Member ID with every refusal; no INR wallet before a sale, for a buyer, or for an Admin without a share; the right sum for a seller and for an Admin with a share; no message to followers for a thing that stands only behind a link. **On screen** with made-up members: in no community, in an own place, a buyer in a community with rupees only, points only, several communities, a seller, an Admin, a sleeping place, under 18, a small phone, a computer.

**Not decided yet:** whether someone alone may have a shop, which is one link that shows several things. Until then shops stay as they are.

### 21.98 Selling on One’s Own, With a Link for Each Thing

*Added 2027-01-01 (2.309). The question was whether a shop should be only for communities. The owner: “No, I don’t think. Stuff can be even for individual … if someone is in a community or starts a community, okay, but there are very few people. So he feels disappointed that he’s not getting sales … even as individual he can post his item and … share the link to the item … people need to sign up first to see the product listing and its details and place an order.” And: “individual seller, without a community, will have share link to each of his products individually. Whereas in community products will be listed on marketplace of the community thereby can be seen by all members of the community.”*

| | On one’s own | In a community |
|---|---|---|
| Who finds it | Whoever got its link | Every member, on the Marketplace |
| Before signing in | Its name and who sells it, nothing more | The whole page |
| After signing in | The listing with its details, and the order. Nobody has to join anything | The same |
| What counts | Rupees, or free | What counts there: points, rupees or both |
| Whose is the price | All of it the seller’s (the fee of the payment company and a later share of VGC aside) | Shared with the Admin, as agreed |

1. **Everyone over 18 has this choice**, also a member of a community and an Admin. Before this day whoever was Admin of any community had no place of their own.
2. **Where it is chosen.** Every form asks “Where does it go?”. The communities one is in stand first, then **“On my own, with a link”**. Both can be chosen for the same thing. This holds for articles, live sessions and tests too.
3. **Each thing has its own link**, and it leads to nothing else of its seller: no “from the shop”, no list of other things, nobody to follow. The seller sees all of them under “Your items”.
4. **A shop on one’s own** is possible as well. It has a link that shows everything in it, and each thing in it still has a link of its own for people who should see only that.
5. **Where a community doesn’t let someone sell**, the page says who can, and offers selling on one’s own at the same place.
6. **A community with points only** shows no rupees, as before. What someone sells on their own beside it stands behind one line, “2 things on your own”, seen only by them.
7. **One thing in both places.** The link of its maker opens where the reader can really buy: for a thing that costs rupees and stands in a community with points only, that is the maker’s own place.
8. **Words.** A person’s own place is never called a community there. Its maker reads “Only with its link”; a buyer reads nothing about it.
9. Under 18 there is no own place, as before.

**Checked on the server** with made-up things of a test member, undone at the end: an Admin of a small community also gets a place of their own; a shop with two things; what a visitor sees before and after signing in; an order without joining; which place a link opens, in six cases. **On screen** with made-up members: an Admin, a member, a member who may not sell there, a community with points only, someone alone, a buyer, a visitor, under 18, a small phone; one product put on sale from the first step to the last, three times. Not checked: a real member’s sale.

### 21.99 Edit, Draft and Delete; Fixed Rules That Fit the Type

*Added 2027-01-01 (2.310). Three messages of the owner on one day.*

**A. A thing on the Marketplace.** *“There is an item, a kid’s bicycle … there’s no way to edit it, delete it, save it as draft.”* The bicycle had been taken off sale the day before. A thing off sale had no buttons, and it didn’t stand under “Your items” either. Nothing was lost.

1. **On top of one’s own thing** stand the words people look for: **Edit**, **Unpublish**, **Delete**. The same words are now used for articles, live sessions and tests.
2. **Unpublish** makes it a **draft**: “Draft. Only you see it”. Everything written stays, and its link opens for nobody else. Orders that run go on.
3. **Put it on sale** shows what people will see, asks for the seller’s promise again, and puts it back.
4. **Save as draft** stands in the form itself, as soon as the thing has a name. A draft may be half filled. Drafts stand under “Your items” in a part of their own. At most 100.
5. **Delete** is for good, after one question. While an order of it runs it is refused, with the number of orders, as in the original. Orders that are done stay in the lists of buyer and seller. While a community looks at the work, it has to be taken back from them first.
6. **A shop** has Edit and Delete too; deleting it deletes the things in it.
7. What is only unpublished no longer keeps a member from leaving a community.

**B. A place of one’s own.** *“I’m not able to delete that community … see the reason why it is happening, so that if it’s a bug you can fix it.”* It was a mistake of VGC: the page asked to type the name exactly, and VGC itself had written the name with a curved ’, which phones don’t type. The button could never be pressed.

1. **An own place asks once, without typing.** The page says what goes (the place, and the links of what stands only there) and what stays (what was made, articles, orders). A new one is made by itself when its owner next sends something with a link.
2. **A community** still asks for its name, but only letters and numbers are compared.
3. The line about the own place on Home is shown only while something stands there.

**C. The fixed rules.** *“If it’s a rupee only community, how does the point concern him? … keep 3 copies of fixed rules, like depending on which type of community is selected. Based on that, the rules are shown.”*

| Type | Rules | What is in them |
|---|---|---|
| Points only | 68 | The book of VGC Points, and what is special without rupees |
| Rupees only | 19 | Your place here (4), Buying and selling (8), Running a community (7). The word “points” appears nowhere |
| Points and rupees | 70 | The book of VGC Points, buying and selling, running a community |

1. **While starting a community** the rules appear only after the type is chosen: “I accept the fixed rules for rupees only”, “Read the 19 fixed rules”. Choosing another type takes the tick away, because other rules are accepted then.
2. **A member, and a visitor on the page of a community,** read the rules of that community’s type.
3. The general book of VGC Points (62 rules) stays as it is.
4. **An open point.** The rule about an Admin who goes silent counts from work and discounts that wait for them, and both exist only with points. A community with rupees only has no such rule, and its book doesn’t promise one.

**Checked on the server** with made-up things of test members, undone at the end: a draft without a name refused; saved twice, still one; seen, changed and deleted by nobody else; on sale with the same number; unpublished and back; deleting refused while an order runs; a shop with two things and a draft; own place deleted while things stood in it, and those things on sale again in the new one; leaving a community with something unpublished; an account with a draft erased. **On screen** with made-up members: a thing on sale and off sale, all questions, a half-filled draft, the form, a shop, deleting an own place, the start form with each type, every part of the rules for rupees only, a small phone. Not checked: the real bicycle and the real place; both are left to their owner.

### 21.100 Tiles on the Page of a Community; Questions Only Where There Are Sellers

*Added 2027-01-01 (2.311). The owner, looking at a community of his own: “There are 4 tiles at the moment … sandwiched between attractive tiles on top and bottom, whereas these are very simple tiles. Can something be done about them?” And: “when a community has selected that only the admin is going to post items on the marketplace, then questions for seller looks misfit there … it should stay hidden.”*

1. **“How your community works”** is the heading of the Admin’s settings, and they are colour tiles like those of Home. **Design your community** stands first across the whole width and shows a small sign for each part: filled when it is on, dashed when it is off. Below it: the part for the discount pool (only with points and rupees), questions to sellers (see 3), the type, and “Change your choices”.
2. **The same look** for the ways on from there (chat, common pool, contracts, ledger, fixed rules), for members too, and for “More you can set” on the page of the design. Where something waits, the tile carries the number. With an odd number the last tile takes the whole width.
3. **Questions to sellers** are there only while someone besides the Admin can put something on the Marketplace: single things or a shop, everyone or chosen people. If both are “Only me”, or the Marketplace is off:
   - the tile is not shown, on both pages, and its page leads back to the community;
   - nobody is asked anything when putting something on sale, also not the Admin;
   - questions that were there are kept. When the Admin lets others sell again, they are back.
   On the page of the design the tile comes and goes with each tap, before saving.
4. **Whose things they are.** Where only the Admin writes, teaches or sets tests, the cards say “by you” instead of “by its members”.

**Checked on the server** with a made-up community of a test member, undone at the end: questions while everyone sells; none while only the Admin sells, for the Admin and for a member; changing them refused then; the Admin sells without answers; back when single things are open to everyone, and then asked again. **On screen** with made-up communities of all three types, as Admin and as member, from “Only me” to “Everyone” and on to the two questions that were kept, and on a small phone.

*The same day the owner had his own place “Vishal Gorana’s place” deleted (see 21.99 B), after confirming it. It was empty.*

### 21.101 Explore Keeps What One Can Do on One’s Own

*Added 2027-01-01 (2.312). The owner, after a member had joined his community: “the tiles which were there on her home, they all just disappeared and taken over by [the] community, and that is fine. That is how it was supposed to be. However, under explore, I think this tiles should go … I don’t want member to lose their own creativity … original things that they could have done without joining a community, all those things should also be there under explore if they want to do it.” This changes 21.70 point 4, where Explore showed only other communities.*

1. **“On your own”** stands first in Explore for everyone who is in a community, its Admin too: the same five tiles as on Home of someone alone (Articles, Marketplace, Live Sessions, Tests & Quizzes, Expense log). Below them “What you send with a link”, once there is something. Then the other communities, as before. Someone who is in no community has the tiles on Home and not twice *(reading)*.
2. **Behind each tile it is about the member, not about their community:** the three steps stand first, and below them everything from all communities. Until this day these pages always opened the community, which may let only its Admin write, sell or teach.
3. **What is begun there starts with “On my own, with a link”**, in the form and on the page where it is published. It can still be changed to a community, or to both where the form allows it.
4. “Your items” in the Marketplace then shows only what is sold with a link, and says how many more things stand in their communities.
5. **Under 18** the tiles are there too. There is no own place (21.98, 9), so it says that what they make is kept for them, and others see it in a community that lets them put it there.
6. The button “Explore” is lit at the bottom on these pages. “All communities” on the shelves shows all of them again; before, it led a member back to their own.
7. An article that was kept first and is published later starts in a community that lets its writer publish, or else on their own.

**Checked on the server** with made-up things of two test members, undone at the end: in a community where only the Admin may do anything, a member is refused an article, a session, a test and a thing for sale, each with the reason; on their own the same four go out, they stay a member, and nothing of it appears in the community. **On screen** with made-up members: a member who may do nothing in their community, one with things of their own, an Admin, under 18, the main account, someone alone, a small phone; an article from the tile to its link; the other three from the tile to the form, and a test to the page where it is published.

### 21.102 Subscriptions for a Family, and the Days to Join

*Added 2027-01-01 (2.313). The owner asked for a review of the first real shop, monthly fees for a maths coaching. It showed four gaps of VGC itself; his answer: “Yes, fix these four things on VGC”. The rule that a fixed-day subscription can be joined only from 7 days before until the day itself is not new and was not changed.*

1. **The days to join are said before anything is filled in.** A subscription that begins on one fixed day shows a card, for example “You can join from 7 to 14 June”, on its page in the Marketplace, on its link and on the order page. Too early or too late there is no “Subscribe” button and no order form. On the days themselves it says until when. Tiles and lists carry the short form (“Join from 7 June”, “It has begun”).
2. **The seller reads it too:** at the top of their own page (“On sale. People can join from 7 June”), beside “Can people order it now?” with the button “Change when it begins”, and in the form while they choose the day. It names the other choice, “The subscriber picks the date”.
3. **The same subscription for someone else.** Who has it already sees “Take one more, for someone else”, for a second child for example. The order page then asks “Who is it for?”. The name must be given and must not be one they already have it for; capital letters and spaces at the ends make no difference. The same holds for what is paid by use and for agreements *(reading)*.
4. **Each one is its own order:** own bill, own yes of the seller, own stop, own chat, own place in a group with a limit, own entry when the group meets.
5. **The name is read by the buyer and the seller only**, also in the seller’s INR wallet. The Admin does not see it. It is erased with the buyer’s account.
6. **The link of a shop** shows each price with its period or amount: “₹250 every month”, “₹80 for 1 use”.
7. **What it is called:** a service is headed “Service”, a digital item “Digital item”, a thing “Thing”. On its link a visitor reads “To subscribe, you need an account”.

**Checked on the server** with a made-up shop of two test members, undone at the end: refused 30 and 8 days before and one day after, accepted 7 days before; a second one without a name, with only spaces, with the same name, and in a full group refused; three orders side by side, one refused by the seller, one stopped, the first going on; both names when the group meets; the same order sent twice counts once. **On screen** with made-up members: too early, on the days, too late, a second child, the seller’s pages, the form, and the links without an account. Rupees were practice, as everywhere until payments run.

### 21.103 Batches, Signing Up Long Before the Start, and Several Ways to Pay

*Added 2027-01-01 (2.314). The owner described a maths tuition: batches of 6 by standard and board, parents who sign up months before 14 June and pay the month of June with it, the next payment from 7 to 14 July, and fees by the month, for 3 or 6 months or for a year in the same shop. “The platform should be so robust that it should be able to cater almost every type of payments.” This replaces points 1 and 2 of §21.102 (the 7-day joining window): what begins on a fixed day can be joined at any time before it. Everything here holds for every seller, not for tuition only.*

1. **A batch is one item** with its weekdays and hours (“Monday, 4 to 5:30 pm”) and, if the seller wants, a number of places. Everyone sees how many are left. When it is full, nobody else can join until a place is free. Another batch is made with “Make one like it”.
2. **Signing up early.** What begins on one fixed day can be taken at any time before it. The first payment is made with the order and counts for the first period, for example 14 June to 13 July. The seller’s yes keeps the place. The seller may also let people join later; theirs then begins on the day they join, and their payments follow that day.
3. **The next payments.** For a period of a month or longer the bill appears 7 days before the new period begins and is due on its first day, for example from 7 to 14 July. A payment made late does not move the dates of the batch. If it is not paid 7 days after its day, the place is free for someone else.
4. **Several ways to pay in one item.** Beside the price by the month the seller can add 3 months, 6 months, a year or another number of months, each at once or in even parts, for example ₹720 every 3 months, 4 times. The buyer sees what each one saves. Such a plan ends by itself after its last month. All ways share the same places. *(Reading: the owner thought of separate one-time items; in one item the seller sees at once who pays how.)*
5. **For whom, and for which month.** The first order already asks “Who is it for?”: for me, or for someone else with a name. The name can be changed later. Each payment names its period by itself, and the buyer can write a remark next to it, which can be changed later too. Buyer and seller read it, also in the seller’s INR wallet; the Admin does not.
6. **Leaving** *(reading)*:
   - Until 7 days before it begins: everything comes back. After that the first payment counts, and what is paid runs to its end.
   - In the middle of several months paid at once: each month that has begun costs the price for one month, never more than what was paid, and the rest comes back.
   - If the seller stops: before the start everything comes back, later every month that has not begun, in even shares. The seller has to say why.
   - If something is wrong and is not put right: only the months that were full stay with the seller, and it ends.
   - These sums are shown before buying and before stopping.
7. **One list for the seller, “People and payments”**, for an item or for a whole shop, batch by batch: for whom it is, the member, the answers to the seller’s questions (school, board, medium), how they pay, paid until when or to pay, how often they were there, results of tests, and the last remark. It can be narrowed to those who have to pay, are new or have ended, searched, and saved as a table. On top: paid this month and still to be paid. Only the seller sees it.
8. **A shop can hold both** what is paid again and again and what is paid once.
9. **Real rupees.** The payment company holds a seller’s part at most 45 days (§21.11). What is paid longer ahead must therefore be sent on to the seller at their yes, and the seller gives it back from their own account when something comes back. Until that is built, such an order is possible only as practice; the server refuses it for real rupees.

**The same frame for others:** a gym or dance group, a tiffin by the month, a newspaper, a desk in a shared office, a summer camp, music lessons.

**Checked on the server** with made-up batches of two test members, undone at the end: five months early by the month and for a year in four payments; a payment three days late keeps the dates; a buyer who stops in month 2 of 3 (₹720 paid, ₹250 a month) gets ₹220 back; a seller who stops in month 3 of 12 (₹2,700) gives ₹2,025 back; something wrong in month 3 leaves ₹450; leaving five months before gives everything back; the list, the wallet and the remarks; uneven parts, a way to pay that is gone, and the list for someone else refused.

### 21.104 The Page of a Session, and What One Gets After Paying

*Added 2027-01-01 (2.315). The owner: for parents and students it matters “what they got after they paid”; the link “is not shown to the buyer unless he actually purchased the ticket”; attendance should use the log sheets and widgets that are there; “everything should be on our platform and not on Discord. Discord is only for streaming”.*

1. **Sessions on named days.** A ticket can have its days, each with its time, its places (or no limit) and what it is about. Many days are added at once, for example every Monday and Thursday in June. The buyer ticks the sessions they want and pays for those. Each is an order of its own and needs no yes of the seller. Until one day before, the buyer can give the place back and everything comes back *(reading)*. If the seller calls a session off, everyone who booked it gets the whole price back.
2. **The link to join** is written once by the seller and opens only for who has paid, while that runs. Nobody else is told more than that there is one, neither on the public page nor by the server.
3. **Each session has its own page on VGC**, for batches and for tickets, offline and online: what it is about, the button to the stream, notes with pictures, links, questions and answers. It stays as history after the session. Only who paid for it and the seller can open it. While a session is on, the page looks for news every 30 seconds.
4. **Who was there is marked once**, from one hour before the beginning:
   - the seller taps the names; next to each stands “Paid” or “Not paid”;
   - or the person shows the pass on their order page, which is the proof of payment, and the seller types its 4-digit number;
   - or, for online sessions, the seller opens the session and shows a number, with which everyone writes themselves down.
5. **Log sheets and widgets do the rest.** In a community the seller connects a log sheet or has one made with one tap. Marks go into it by themselves, and parents and students can put its widget on Home. Who is not in a community sees their days on their order page, because log sheets belong to communities (§21.97).
6. **Articles and tests** of the seller can be shared with everyone who paid. They open without paying again, also if they cost something elsewhere. What is shared after someone left does not open for them.
7. **The page of the buyer** shows in this order: the next payment, the next session, the pass, articles and tests with results, the days they were there, the log sheet, then everything about the order. Home and the list of purchases name the next session.
8. **The page of the seller, “Sessions and what you share”:** the next session, an extra one right now, people and payments, the link, articles and tests, the log sheet, and the sessions before with how many were there. Of a ticket it also says how many booked each day.
9. **Limit today:** the free plan of the database answers 10 requests in 20 seconds for everyone together. Many pupils with the page of a session open at once will reach it; then a paid plan is needed.

**The same frame for others:** workshops, shows, guided tours, yoga by the session, a webinar.

**Checked on the server**, undone at the end: no trace of the link for who has not paid, on the page, by its link and on the shelf; three sessions in one order; the last place gone; the same child twice; a note by a buyer, marking two days before, a wrong number and a wrong pass refused; a session called off paid back and no longer for sale; the log sheet and the widget filled by one mark; an article closed before sharing and open after; no link once the paid time is over. Every field the pages read was compared with what the server sends. **On screen** with made-up parents and a tutor, all pages of both sides.

### 21.105 The Page of a Shop: What It Is About Stands Above What It Sells

*Added 2027-01-01 (2.316). The owner looked at a shop: “someone who is new to the shop, he would like to know what is this shop about, which can be collapsed, that’s fine, but that is where is the correct position. And then followed by the services.” The original VGC had this order too.*

1. From top to bottom: the tile with the name, the short summary, the place and the hours; **“About this shop”**, closed until someone taps it; what it sells; what buyers say; the seller.
2. The word follows the kind: “About this bakery”. Without a longer description there is no such part.
3. The seller sees the same order, with their own tools between “About” and the items.
4. The page that opens with the link, before signing in, already had this order. There the description stands open.

### 21.106 The Link of a Shop: “About” Opens and Closes There Too

*Added 2027-01-01 (2.317). The owner: “Yes, make About open and close there too.” Replaces point 4 of §21.105.*

1. On the page that opens with the link of a shop, “About this shop” is closed at first and opens and closes with a tap. So what the shop sells is near, also when the description is long.
2. Everything else on that page stays as it was: the name, the short summary and the pictures above it, what it sells below it.
3. The page of a single thing is not changed: there the description stands open.

### 21.107 Pictures Keep Their Shape

*Added 2027-01-01 (2.318). The owner looked at the page of the 5th Standard: the picture was made as a square, but the page cut it. “If it’s a banner, it’s 3:1. If it’s an image, logo, whatever, it’s 1:1. Or if it’s a rectangular thing, then it’s 16:9.”*

1. **On its own page a picture is never cut.** A square stays a square, a wide one stays 16:9. This holds for the page of a thing or service, for the page that opens with its link, and for the picture on top of a community’s landing page.
2. **The banner of a shop is always 3:1**, in the shop and on the page of its link. The form says so before one uploads it. **A logo is always 1:1.**
3. **Several pictures in a row** are all shown whole, and the row is never higher than a square. A very tall picture gets a quiet edge at its sides instead of being cut.
4. **Lists and tiles show squares (1:1)**, so that they stand evenly. A square picture is seen whole there; of a wide or tall one the middle is seen. The form tells this next to the button for pictures.
5. On the page of a link no picture appears twice.

### 21.108 The Page of an Item: First What It Is, Then the Button to Pay

*Added 2027-01-01 (2.319). The owner looked at the page of the 5th Standard: the button “is coming way earlier in the sequence”. After the picture, the short description and the amount, “the collapsible … about the item should be there. And then the tile that shows details … And then it should be the subscribe or the action button. Actually, that is a pay button.” The original VGC had it in this order too. Replaces point 8 of §21.92 (buying right under the price, the description open) and point 3 of §21.106.*

1. From top to bottom: the pictures; the name and the short summary; the price; **“Everything about it”**, closed until someone taps it; **the details** (how one pays, when, where, how many places); what the seller will ask; then **the button**, with the day it begins, “How many?” or the choice of sessions in the same card.
2. This holds for everything that is sold: things, services, subscriptions, agreements and sessions. Whoever has it already finds “You have this already” in the same place.
3. Under the button: the shop it comes from, what buyers say, what is good to know, and who the seller is.
4. The seller sees the same order on their own page and while they write it.
5. On the page of the link, before signing in, “Everything about it” opens and closes with a tap too. The buttons for an account stay at the foot of that page.

### 21.109 “Good to Know” Stands Right Under the Button to Pay

*Added 2027-01-01 (2.320). The owner: “Even the good to know part should be just below the actual pay button, like subscribe button, above … community tile.” Replaces point 3 of §21.108.*

1. Under the button on the page of an item, from top to bottom: **“Good to know”** (paying, leaving, what comes back); who answers for it (“You get it from …”); “What if something is wrong?”; the shop it comes from; what buyers say; the seller; “Save” and “Copy link”; the community it stands in.
2. What belongs to paying stands together, next to the button. The tiles that lead somewhere else come after it.

### 21.110 The Seller Stands Above “You Get It From …”

*Added 2027-01-01 (2.321). The owner: “The seller tile should be above you get it from tile.” Replaces point 1 of §21.109.*

1. Under the button on the page of an item, from top to bottom: “Good to know”; **the seller**, with their picture, their stars and how often they sold well; “You get it from …”, what the seller answers for; “What if something is wrong?”; the shop it comes from; what buyers say; “Save” and “Copy link”; the community it stands in.
2. On the page of a shop the seller stays under what the shop sells.

### 21.111 The Buyer’s Rights: on the Page of the Order, as Two Buttons

*Added 2027-01-01 (2.322). The owner: “They know their rights before they place an order if they want to read it. But I think those should be like side by side, like two buttons”; “So they can stay on that same page”; and then: “this thing exists even on the order page … so I think it’s just repetitive on the actual product page.” Replaces §21.109 and point 1 of §21.110.*

1. **The page of an item** no longer has “Good to know”, “You get it from …” and the two links. Under the button to pay comes the seller, then the shop it comes from, what buyers say, “Save” and “Copy link”, and the community.
2. **The page of the order** (“Order it”), which everyone passes before they pay, has them under the button: “Good to know”, then “You get it from …” with two buttons side by side: **“Who does what?”** and **“What if something is wrong?”**. A cart with different things has the last part too; before, it had none of this.
3. Each button opens **a pop-up over the page**. What was typed stays. The cross, a tap outside and the back button of the phone close only the pop-up.
4. A pop-up says **only what fits this thing**. A subscription speaks of what runs and how one leaves it, a session of its day, a product of the promised day and of sending it back. Where there are no points, no word is about points; where somebody sells on their own, there is no Admin.
5. After paying, the page of the order opens the same fixed days as a pop-up. “Who does what?” is a pop-up also where articles, sessions and tests are on sale. The full pages with all rules stay, opened from the Marketplace.

### 21.112 What Needs an Answer Has a Bright Frame

*Added 2027-01-01 (2.323). The owner: “Who is it for may get skipped or overlooked, some border may help it to get noticed as it needs an input.”*

1. On the page of the order, “Who is it for?” has **a bright yellow frame** and a small label that says what is missing: “Choose one”, “Write the name” or “Another name”. Once it is answered, the frame goes and a green tick stands there.
2. The same frame stands around the day it begins, when the buyer has to choose it, and around the seller’s questions as long as one with a star has no answer. Questions without a star have no frame. So the frame always means the same: here an answer is needed.
3. Whoever presses the button to pay too early is brought back to the first part that is missing, and its frame glows twice. Before, only a line next to the button said so.

### 21.113 One Arrow for Everything That Opens and Closes

*Added 2027-01-01 (2.324). The owner: “Can you highlight that expand and collapse button and animate it a bit. Also use this style on all such expandable and collapse buttons on the platform.”*

1. Whatever opens and closes with the same tap has **a round violet button with a white arrow**, at the right end of its line. The arrow points down while it is closed and turns up when it is open. What was hidden comes down softly.
2. The large one, next to a heading, moves **three times when it comes into view**, with a ring around it. Then it rests. In the lines of a list it is smaller and only turns, so that a page with many lines stays calm.
3. It is violet on purpose: a yellow frame means that an answer is needed (§21.112).
4. Where it stands: “Everything about it” and “About this shop”, the parts of an item and of an order, “What happens to the points”, “Make something of your own”, publishing an article, the lines of the INR wallet, of the expense log and of the ledger, “People and payments”, the people of a session, the papers of a test, “Day by day”, “What does joining mean?”, “What if the Admin goes silent?”, the fixed rules while starting a community, the columns of a log sheet, long messages, and “more” on Home and in the chat.
5. Whoever has switched off movement on their phone sees the same arrow without movement.

### 21.114 The Button That Leads to an Order, or Pays

*Added 2027-01-01 (2.325). The owner: “I really liked it, can you do something like that to action button like subscribe button that leads to order page and pay buttons too?”*

1. The button that leads to an order, and the button that pays, are **bright green like the price**, larger than other buttons, with a round arrow at the right end. When the button comes into view, the arrow moves and the button glows **three times**. Then it rests.
2. There is **one such button in each place where something is bought**. Whatever stands next to it, such as “Put it in the cart” or “Go back”, stays quiet.
3. On the page of the order it **stays still as long as something needs an answer**, because the yellow frame comes first (§21.112). It moves once everything is answered.
4. After the tap it says “One moment…”, the arrow becomes a turning circle, and a second tap does nothing.
5. Where it stands: Subscribe, Buy it, Take it, Ask for this agreement, Ask to use it and Book on the page of an item; Pay on the page of the order and in the cart; “Pay it” and “Pay the rest” for a later payment; a seat in a session; a paid article, and buying an article from its owner; a test with a price; a log sheet.
6. So each colour has one meaning: **green leads to an order or pays, yellow needs an answer, violet with an arrow opens and closes** (§21.113).

### 21.115 Buying a Log Sheet in Rupees

*Added 2027-01-01 (2.326). The owner, about a community with rupees only: “Why members in vishal maths centre can purchase and use log sheet... I couldn’t find any link or button for that.” Its Admin had put the log sheet on the shelf for ₹50, but it could only be paid in points (§21.51), so nobody could get one there.*

1. A member pays for a log sheet **in points, in rupees, or chooses**, as the Admin priced it. Whoever has too few points can still take the price in rupees.
2. In rupees it is **practice until real payments start**, like every order of the Marketplace: the member gets the sheet, and no rupees move. Once real payments run, nobody gets one for rupees until paying at the payment company is built for it too.
3. The sheet is there **at once, and it stays the member’s. So it can’t be given back.** This stands above the pay button.
4. The whole price is the Admin’s, because it is their own item. The sale stands in their INR wallet as “Log sheet”, without an order and without saying who bought it. What the sheet is about stays with its owner.
5. **Where one finds it:** the tile “Log sheets” on Home says “Get one, and keep track” to whoever has none; the Marketplace of the community shows it under “Log sheets” with its price, also in the search; on its own page the green button “Get yours for ₹50” stands right under the price, above the examples to try.
6. Articles, sessions and tests with a price in rupees can’t be paid yet.

### 21.116 Articles, Live Sessions and Tests for Rupees

*Added 2027-01-01 (2.327). The owner, after the log sheet (§21.115): “Yes, open articles, live sessions and tests for rupees too.” A price in rupees could be written on all three, but only points could pay it, so in a community with rupees only nobody could get them.*

1. **Who pays how.** What has a price in rupees can be paid in rupees by everyone who can see it, member or not (§21.92). With a price in points too, a member chooses between the two; whoever has too few points can still take the rupees. There is one green pay button in each place, with the price on it.
2. **Practice until real payments start**, like every order: the person gets what they paid for, and no rupees move. Once real payments run, these three wait until paying at the payment company is built for them too.
3. **An article** opens at once, all of it, and stays the reader’s. So it can’t be given back. This stands above the button.
4. **A seat in a session** is held until 2 days after the session took place; then it is the host’s. If it doesn’t take place, everyone gets all of it back. Where the host is asked first, the person gets it back when the host says no or nothing within 24 hours. With a seat that was confirmed one asks for the money back, and the host decides.
5. **A test** is held until the person begins it. Until then they can have it back.
6. A test that gives points to win gives them also to a member who paid in rupees, in a community where rupees count and a place is free. Otherwise it is for marks only, and this is said before paying.
7. **How it is split:** between the seller and the Admin as agreed for the community where it is paid. As in the Marketplace, whoever gives a confirmed seat back gives back the whole price, and the Admin’s part stays (§21.43).
8. **INR wallet:** the sale stands there with the name of the work, for the seller and for the Admin, without saying who bought it. What can still be taken back freely is no sale yet: a seat counts once it is confirmed, a test once it was begun. The pages of the host and of the maker show what came to them and what is held, their own part only.
9. There is no discount with points on these three when they are paid in rupees.

### 21.117 An Article Made Only of HTML

*Added 2027-01-01 (2.328). The owner: “Article’s rich content field where we write blog doesn’t treat only html as valid and says write your article first. It think it is still empty.” The original had this rule since 2026-12-17 (an HTML block alone fills a field); the server of the communities had been built without it.*

1. **What counts as written.** Words, and just as well one of these alone: a block of HTML with code in it, a picture, a video, a table, a gallery, a button or a line. Only an empty editor, or an empty block of HTML, is “Write your article first.” The page and the server ask the same.
2. **Typed code is kept at once**, like every other word. “Apply” only shows how it looks; whoever saves without it loses nothing. “Cancel” puts back what stood there before.
3. **The words inside the HTML count** for the first lines that people see before they pay, and for the reading time. Code, styles and hidden notes never show there.
4. A page of Live Sessions or an article that is sent back to one’s own blogs keeps its HTML as it is. The short description takes its place only if nothing at all was written.
5. HTML that brings no background of its own is shown in light words on the dark page. Whoever chose a background or colours sees exactly those.

### 21.118 Marks or Points, Chosen for Each Question

*Added 2027-01-02 (2.329). The owner, after setting a paper for a rupees-only community: “I was in a doubt like why I would give 1 point for the right answer and not 1 mark … points are for the points community, where points are collected, earned by members, and later they can be turned into discount or for contracts … every question can have options whether it rewards points or it rewards marks.” Until now the form said “points” to everyone who was in no rupees-only community yet, and whether a test gave points was one choice for the whole test, made when publishing it. Point 3 takes the place of that choice.*

1. **A right answer always gives marks**, in whole numbers. The result, the list of the best and the percentage count marks, whatever else a question gives.
2. **Each question has a choice, Marks or Points.** Points: it counts as marks too, and the same number also goes as VGC Points to the wallet of whoever gets it right. A new question begins with the choice of the one before it. The choice is shown only to someone in a community with points. In a rupees-only community, and to someone on their own, every question gives marks and the word “points” does not appear.
3. **When publishing**, a test with such questions asks for how many people points are put up in each community with points: for each person the points of these questions together, from the maker’s own wallet, held until the result. 0 means marks only there. A test without such questions asks nothing. Where a community has no points, the page says that every question gives marks there.
4. **When the result is out**, the person gets the points won at these questions, rounded down, also a part of them for a written answer, for blanks and for pairs. What they did not win goes back to the maker at once, as before.
5. *Example.* A quiz has a question for 2 and one for 4, both with points, and one for 1 mark. That is 7 marks, and 6 points to win. For 5 people the maker puts up 30. Asha gets the first right, 3 of the 4, and misses the last: 5 of 7 marks, and 5 points in her wallet. 1 point goes back to the maker.
6. The days chosen for a test stay when it is unpublished, as long as they are still to come, and stand there again when it is published.
7. “Get it reviewed, for points” is offered only to someone in a community with points.
8. **Once, by hand.** The owner had written a paper of 14 questions in the account Wolfpack instead of Vishal’s, and asked to hand it over. Nobody had paid for it, begun it or saved it. It was unpublished there and belongs to Vishal now, unpublished, with everything in it. This is no feature for members.

### 21.119 Deleting a Log Sheet, and Seeing It Before It Is Made

*Added 2027-01-02 (2.330). The owner, after Vishal had made a sheet for study material, didn’t know what to do with it and closed it: “now wants to delete it … there is no delete button. Like even when the sheet is empty.” The original had closing only. It adds to 21.51, point 3.*

1. **Whoever got a sheet can delete it**, open or closed, after one question that says what goes: its rows, people, marked days and widgets, also the widgets others had from it. It can’t be undone.
2. **What others signed in it themselves is theirs.** With one such row, also a crossed-out one, the sheet can’t be deleted, only closed. What the owner of the sheet marked about others is the owner’s own writing and goes too; the question says how many people that touches. *(reading)*
3. What was paid for the sheet doesn’t come back. The Admin who sold it keeps the sale in the INR wallet, without the name of the sheet or anything that was in it.
4. If the sheet went with something on sale (21.104), it no longer does.
5. **Where it stands.** “Open it again” and “Delete” stand on top of a closed sheet. “Close it” and “Delete” stand under Manage of an open one, and on top of one that has no columns, no people and no rows. Closed sheets stand last in the list.
6. **The form shows the table as it will be**, with the chosen columns and a made-up row. Without a column it says that a row is then only the day, the time and a short note.
7. The form also says that notes, videos or links for others are an article, and leads there, wherever this person may write one.

### 21.120 Columns That Are Ready, a Record of One’s Own Work, and a Choice of Charts

*Added 2027-01-02 (2.331). Two things from the owner. “Yes, add pie chart and let people choose the chart type.” And about Vishal, who prepares articles, tests and sessions by chapter, standard, board and medium: “he just wants to keep a track on which day he created and finalized what … he couldn’t figure out how to add column, how to name those columns.” It adds to 21.51 and 21.119.*

1. **Ready columns.** The form offers Subject, Standard, Chapter, Board, Medium, Stage, Hours, Marks, and Photo or link. One tap adds the column with its name and its choices; both can be changed. “A column of your own” comes after them: first its name, then what goes into it.
2. **“My work”** is a new example beside Study hours, Attendance, Cleaning and A habit: What (Article, Test, Session), Standard, Board, Medium, Chapter, Stage (Created, Finalized). Each step is a row of its own, so the day of both is there. It runs for a year.
3. **Up to 10 columns** instead of 6.
4. **How long in one tap:** 30 days, 90 days, a year. The form says that the days and the columns can’t be changed later.
5. **“Begin with my last row”** fills in what the same person wrote last, except photos and files, so that only what is different is changed.
6. **Which chart.** What is counted by choice, a number split by a choice, and who signed can each be shown as a pie, as columns or as bars. Widgets from before stay bars until they are changed.
7. **The pie** has up to six slices in the order of the choices, the smallest together as “All others”. Each slice has its name, its number and its share beside it, never colour alone; the six colours were checked for colour-blind people. Shares are whole numbers that make 100. Minus numbers are shown as bars instead, with a line that says why.
8. **Columns** stand in the order of the choices (Std 5, Std 6, Std 7), at most ten; where there are more than eight choices, empty ones are left out.
9. Day by day stays a column chart, a goal stays a ring.

### 21.121 Changing a Log Sheet, and Making a Widget One’s Own

*Added 2027-01-02 (2.332). The owner, looking at Vishal’s sheet: “he is seeing only add row. There is no option to like delete the sheet … then manage the sheet.” And: “more customizing features should be given for widgets, like color, type, and so on.” It changes two earlier sentences: that days, rounds and columns stay as bought (21.51), and that days and columns can’t be changed later (21.120, 4). Rounds still stay.*

1. **In the open sheet** whoever got it sees a card “This sheet is yours” with Edit, Close it and Delete. Before, they were in a menu that was easy to miss. What Delete does and when it is not possible stays as in 21.119.
2. **Edit** is a page of its own: the name, what it is about, the columns and the last day, up to a year from the first day. A sheet that is made longer does not cost again.
3. **What has rows is protected.** A column with something written in it can be renamed, but it stays and keeps its kind. A choice that was used stays. New columns can be added, up to 10; older rows are empty there.
4. **What others signed stays what they signed.** Once somebody else has written in the sheet themselves, the names of its columns and choices stay.
5. **A widget can be made one’s own:** its name, the colour of its card, the colour of its chart, and its size, half or full. All colours were checked so that they can be read.
6. **More charts:** day by day as columns or as a line, a goal as a ring or as a bar, and one widget that shows all yes or no columns together.

### 21.122 The Format of a Column: a Unit, a Total or a Range

*Added 2027-01-02 (2.333). The owner’s idea: “when a log sheet is being prepared … there are a certain number of columns that member can add … Similarly, there should be certain number of datums … a range starting and ending … or alternate to that is the total … the widget that is created uses datum and data both.” And: “what we need is a framework, formats that can cater many wide range of data type … what we are building is a platform.” All of it is free and can be left out; a column without a format works as before.*

1. **Kinds of columns, in four groups.** To count and measure: a number, time spent (hours and minutes), stars from 1 to 5, yes or no, and a column that works itself out. To choose: one choice, several. To write down: words, a day, a time of day, a photo or file. Only to show: a heading, a picture.
2. **A unit** of up to 12 letters (km, kg, pages, %) stands beside every number of that column.
3. **How rows go together:** added up (hours), on average (marks), the last one counts (weight), or it is only a name (chapter 5, standard 8), which is never added up.
4. **What it is measured against**, one of these: nothing; a total (400 pages); a range, of which one side is enough (36 to 37.5); or a total for each value of up to three other columns.
   *Example: Chapter has a total for each Standard and Board. Standard 5, Gujarat Board: 15. Standard 6, CBSE: 14.*
5. **Names that are counted** go from one number to another (1 to 15). A number outside is refused before the row is written, with a sentence that says what is possible. Where no total was given for a standard and board, every number is taken.
6. **Yes or no beside a counted column** counts for it by itself. “Explained: yes” in the row of chapter 3 means that chapter 3 is explained. A chapter that is written down twice counts once.
7. **The widget “How far”** shows, for each total, how many are done, such as 3 of 15: with a square for every number, as a ring, or as a bar. One can choose a single total or all of them. Rows that belong to no total are not counted, and the widget says how many they are.
8. **A range** is drawn behind the line of a day-by-day chart, and a value outside gets ▲ or ▼ with words, never colour alone. Such a value is taken all the same: a range there says where it should be, not what may be written.
9. **A column that works itself out** takes two columns of numbers: plus, minus, times, divided by, or per cent of. It is worked out each time it is shown and never stored. Time counts in hours. Nothing is divided by zero; the place stays empty.
10. **A day without a value** has no point in the line of a weight or an average. It is not shown as 0.
11. Limits: 40 totals in a column, 200 numbers in a counted column.

### 21.123 One Save at the End of the Page

*Added 2027-01-02 (2.334). The owner: “On edit your log sheet save button should be at end and not above who write in it.” This takes the place of saving with every tap for those three parts.*

1. **The order of the page:** name, columns, last day, who writes in it, the people on it, who can see it. Then Save, as the last thing on the page.
2. **Save counts for everything on the page.** Until then nothing changes, neither a name nor a person taken off the sheet. Whoever goes back without saving leaves the sheet as it was.
3. **What stops a save** is said right above the button, for example that the sheet has no name.
4. The rules themselves stay as they were (21.121): what is in the rows is safe, and lines that only the one who got the sheet can see are not opened to others, not even when such a line comes in while the page is open.

### 21.124 Who Writes in a Log Sheet, Chosen Again Later

*Added 2027-01-02 (2.335). The owner found a sentence that said: “Nobody is on this sheet yet. Add people under ‘Manage’”, although there is no such button. Behind it was a fault: the page for editing had no “Only me”. Its “Only you” meant that one marks other people. Whoever tapped it for their own record could add no row any more.*

1. **Four choices, the same words in both places:** Only me (for one’s own numbers); Only me, about people I add (marking who was there); Me and people I add (each one signs); Every member.
2. **People are chosen right under it**, and only for the second and third choice. With nobody added, these two can’t be saved, and the page says that “Only me” is the other way.
3. **“Only me” on a sheet with people on it** takes them off when it is saved. The page says so before. What is written stays.
4. **“Every member”** can’t be kept from the members: a sheet that only its people saw is then seen by every member, and “Who can see it?” right below shows that before saving.
5. **A sheet that waits for people** says on its own page that nobody is on it and why, with one button that leads straight to this choice.

### 21.125 A Box That Has to Be Ticked

*Added 2027-01-02 (2.336). On the page for selling something, the owner found that “It is true, and I answer for it” “can easily be missed”, that people only learn of it from the message after pressing the button, and that “even with that message it is difficult to spot that required tick box”. The box looked like any other card, another card stood between it and the button, and the message used other words than the box.*

1. **Yellow, like everything that needs an answer (§21.112, SRS 2.323):** a yellow frame with the label “Tick this box”, and a large empty box that glows three times when it comes into view. Ticked, the frame and the box turn green and the label goes.
2. **It stands right above the button** it belongs to. On the page for selling, “What if something is wrong?” now comes before it: first one reads what happens, then one says yes to it.
3. **Left empty:** whoever presses the button is taken straight to the box, its frame lights up twice, and the keyboard is on it too. The sentence carries the words of the box: *Tick the box “It is true, and I answer for it”.*
4. **If something else is missing, that comes first.** The page leads to the box only when nothing but the tick is missing.
5. **The same box everywhere:** selling something, opening a shop, publishing an article (both pages), a live session, a test, the fixed rules and the rupees of the discount pool when a community is started, signing up, and asking for one’s account to be deleted. What is promised with the tick has not changed.

### 21.126 Done, Out of All

*Added 2027-01-02 (2.337). Vishal wanted to see how many of the 13 chapters of standard 5 he has explained, and made a pie called “Std 5 chapters explanation status”. One chapter was done, and the pie was full: “if you look at the pie chart, it says a different story”. The pie counted how often each chapter number was written, 1 time out of 1. The 13 stood nowhere in the sheet, and the form for the widget did not ask for it.*

1. **The form asks.** “Done, out of all” comes first for a chapter number and for a yes or no. When the sheet doesn’t know how many there are, a yellow frame asks for it right there: *How many are there in all?* What the rows say already is filled in: for standard 5, only the 13 is missing. It can be the same for all, or different for each standard, board or other choice. The number goes into the sheet with the same Save (§21.122), so it is said only once. Only the owner of a sheet that is open can do this.
2. **The pie tells what is done and what is left:** “Done, 1 of 13 · 7%” in the chosen colour, “Still to do, 12 · 93%” in grey. 100% is said only when all of it is done. Squares, ring and bar stay. A pie is offered where things add up, never for an average.
3. **What counts as done** is a choice: any row about a chapter, or only a yes at one column, such as “Chapter Explanation”.
4. **One standard stays one standard.** A pie is about one total. When standard 6 gets its own later (“One more”), the pie of standard 5 stays as it is.
5. **A yes counts chapters, never standards.** The number of a standard, class, grade, year, roll or age says for whom a row is. Next to a chapter number it is never what a yes is counted against. Before, a sheet with standard 5 to 10 would have said “1 of 6”. Where such a number stands alone, like roll number 1 to 40, a yes still counts against it.
6. **A pie that only counts rows says so and helps.** “How often each” is now called “How often each was written” for a chapter number, and under such a chart its owner finds “Show how many are done”. Nothing that was made before is changed by itself.
7. **Nothing gets lost:** a total that was typed without its standard is no longer dropped without a word; the page asks for which standard it is.

## Appendix A — Standard Activity Table (Version 1.0)

**Effective from:** Platform launch date
**Maintained by:** VGC Admin
**Visibility:** Publicly visible to all logged-in members on the VGC Points Economy page

| Activity | Provision Type | VGC Points Awarded |
| --- | --- | --- |
| Writing and publishing a blog (per blog approved) | Constitutional Provision | 6,000 |
| Sharing own YouTube channel link (first time, per channel) | Constitutional Provision | 3,000 |
| Sharing own YouTube video link (per video) | Constitutional Provision | 2,400 |
| Liking a blog (per like) | Promotional Provision | 600 |
| Liking a video (per like) | Promotional Provision | 600 |
| Blog reviewed by VGC Admin — in addition to publishing reward (per review) | Constitutional Provision | 12,000 |
| Joining VGC Admin in reviewing a blog (per review participated) | Promotional Provision | 6,000 |
| Video reviewed by VGC Admin (per review) | Constitutional Provision | 12,000 |
| Joining VGC Admin in reviewing a video (per review participated) | Promotional Provision | 6,000 |
| Rating a session as a student — stars + testimony (per session rated) | Constitutional Provision | 2,400 |
| Teacher rating a student after a session (per student rated) | Constitutional Provision | 1,200 |
| VGC Admin motivational award | Constitutional or Promotional | As decided by Admin — logged with reason |

**Change log:**

| Version | Date | Changed By | Summary of Changes |
| --- | --- | --- | --- |
| 1.0 | Platform launch | VGC Admin | Initial table |

Note: VGC Admin may revise point values, add new activities, or remove activities at any time. All changes are recorded in the Change Log above and take effect only for activities completed after the revision date. Members are notified of any revision via platform-wide notification.

---

— End of Document —

*VGC Reinventing SRS v2.2*
