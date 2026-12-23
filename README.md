# Deep Archives

A free, unpaid hobby project: a website (a real .com) that catalogs media works and their editions across games, books, comics, film and TV, audio, and software, so one site connects a film, its soundtrack, its book adaptation, and the physical editions of each. No income is guaranteed.

This repository holds the data design. The code is still to be written.

## Current Need — Task 1: Media Database Classifier

Before building the web application (planned for Django), we need a standalone data-processing script to filter our initial platform list.

* **Input:** A `.tsv` file containing over ~300,000 platforms, each mapped to a Wikidata Q-ID (a small subset were added manually and have blank/null IDs).
* **Data Source:** Local full uncompressed Wikidata JSON dump (or Wikidata API/SPARQL, depending on speed).
* **Logic:** 
  1. Read the input `.tsv` row by row.
  2. Look up the item's Wikidata classes (`P31` / `P279` hierarchy) and check them against two reference lists:
     * **List A:** *"Is a database"*
     * **List B:** *"Is about media"*
  3. Flag whether the row qualifies as a Media Database.
* **Output Requirements:**
  * Write results to a new `.tsv` file **live/incrementally as the script runs** (flushing line-by-line so progress is human-readable and safe from crashes).
* **Upcoming Tasks (Future Phases):**
  * Five additional boolean/classification checks per site: *(1) has ratings, (2) hosts content, (3) has searchable/popularity data, (4) acts as a marketplace, (5) includes merchandise metadata.*

## (Deep Archives') Primary Definition of (Sequential-Based) Media

### The Four Pillars of Inclusion within the Catalog Table

To be classified as Media within Deep Archives, an artifact must successfully pass all four mandatory criteria:

- **Pillar 1: Message:** It must contain a narrative, factual information, artistic expression, or a designed interactive experience. (This covers art books with minimal text, pure utility software, and abstract visual sequences).
- **Pillar 2: Communication Type:** It must convey this message primarily through Text, Audio, Sequential or Time-based Visual content (such as comics, slideshows, art books, and video), or Interactive systems, delivered through a recorded, stored, or transmitted format, or as a manufactured, distributed product with fixed rules (such as a board game or pinball machine), rather than a live occurrence.
- **Pillar 3: Consumer Level:** For general public consumption or professional use.
- **Pillar 4: Accessibility:** It must have been published, broadcast, or distributed to the public. This includes limited-run, promotional, fan-distributed, gray-market, and unofficial releases (bootlegs). Excluded: Abandoned projects and unreleased prototypes do not receive their own URL and are only mentioned within the Work/Company/Author entity pages.

### 1. Core Media (The Works)

- **Definition:** Artifacts that pass all four pillars and act solely as a carrier for a published Message.
- **Examples:** Books, eBooks, Movies, TV Broadcasts, Websites, Vinyl, CDs, DVDs, Blu-rays.
- **Why it passes:** It is a Accessible, consumer-level product that uses text/audio/visuals to deliver a message.

### 2. Interactive / Hybrid Media (The Play)

- **Definition:** Consumer-level physical or digital systems that require user interaction (rules, mechanics, or hardware) to experience the designed narrative, puzzle, or content.
- **Examples:** Tabletop Games (Board Games, Tabletop RPGs, Playable Card Games), Video Games, View-Master Reels.
- **Why it passes:** It uses an interactive system to deliver a designed message/experience to the consumer.

(Note: Physical merchandise, action figures, and promotional items are classified under a separate "Paratext" framework and are not considered Media under this definition.)

### Exclusions & Rationale

The following materials fail the Four Pillars and are excluded from the Media definition:

- **Standalone Static Images (Photographs, Paintings, Posters, Single Illustrations, Signs, Stickers):**
  - Fails Pillar 2. A single image is not Sequential-Based Media: it has no order, progression, or duration. Video and slideshows pass because they present images in sequence over time, and comics pass because panels are read in sequence. Images that are part of a larger sequential work, such as illustrations inside a book or a published photobook, are included as part of that work.
- **Maps & Cartographic Images:**
  - Fails Pillar 3 (Consumer Level). Maps are specialized navigational tools that are functionally the same content format as static images rather than narrative or informational consumer media. This does not apply to narrative or story-based maps shown on Videos, Slideshows, & Networked Media.
- **Undistributed Materials (Prototypes, Personal Documents, Private Websites, Undistributed Microforms):**
  - Fails Pillar 4 (Accessibility), and in archival cases may also fail Pillar 3 (Consumer Level). Materials that were never published, broadcast, sold, or publicly distributed are excluded from standalone Media records. This includes unreleased prototypes and unpublished manuscripts (prototype books never sold, unreleased movies, unreleased DVDs, albums, or games), private and personal documents (personal diaries, letters, personal tax statements/records), private or never-released websites and digital products, and undistributed microforms (microfilm/fiche) held strictly as archival/professional materials rather than consumer-accessible media. These items do not receive their own record URL; they are only cataloged or mentioned as metadata within their parent Work, Company, Library, or Entity pages.
  - Exceptions that pass: A published book collecting diaries/letters, a public government tax portal, a publicly released facsimile edition of a prototype/manuscript, or a microform edition that was commercially published/distributed to libraries or the public passes Pillar 4 and is included as Media.
- **Blank Notebooks & Generic Unbranded Goods:**
  - Fails Pillar 1 (Message). They contain no pre-existing narrative or information but are still catalogged on the separate Blank Carriers Table.
- **Ephemeral Live Events (Unrecorded):**
  - Fails Pillar 2 & 4. A live concert or sports game cannot be accessed after it happens, and it is not a stored format. (Only broadcasts or recordings of the event count as Media).
- **Playback-Only Devices (Jukeboxes without built-in audio, record players, empty cabinets):**
  - Fails Pillar 1 (Message). A player with no content of its own carries no message. A jukebox or arcade machine with built-in audio or games is cataloged under Arcades & Jukeboxes. (Note: They are not Media, but can be cataloged standalone as entity metadata)
- **Attractions & Venues (Theme Park Rides, Escape Rooms, Playgrounds, Hotels):**
  - Fails Pillar 2. The primary experience is physical space, motion, or participation, not stored content played back. Any stored audio or video inside is a component of the attraction. A component that was also published on its own is cataloged separately as its own Work.

## CONTENT FORMAT — DEFINITION
Content Format is the primary expressive modality and interaction model by which a Work delivers its designed message. It classifies the Work’s main channel or behavior—not the Media Product Type (how/when it is accessed), not Work Structure (Standalone vs Program), not Topic/Genre, and not the carrier/technology.

Every definition below is still a work in progress

1. GAME
Meaning: Interactive, rule-based systems whose designed message or experience requires player decisions, actions, or participation.
Why distinct: Interactivity and rules are primary. A Game remains a Game even when it uses text, audio, video, or code; it is not Publication (reading), Audio (listening), Video (watching), or Software (execution).
2. PUBLICATION
Meaning: Authored written/literacy works whose primary message is read and decoded as written language—literature in written form (including published dramatic texts/scripts as writing). It means literacy and literary text, not arbitrary text, captions, code, UI strings, or database records.
Why “Audio Work” instead of “Audio”: Audio is a signal or channel; Audio Work requires an authored, designed listening message. “Audio” alone would wrongly include functional utility signals—doorbells, proofreader beeps, appliance beeps, notification dings, UI clicks, alarms—which fail Pillar 1 (Message) because they indicate state rather than convey narrative, factual, artistic, or designed auditory content. “Work” signals authored content.
Spoken-word boundary: Audio dramas, radio plays, adapted GraphicAudio/comic audio, and scripted full-cast performances are Audio Works, not Publications, because they are dramatic performances or adaptations rather than written text read verbatim. Verbatim audio editions remain manifestations of the same Publication Work—tagged with both Publication and Audio Work at the Artifact level (and at the Work level only when part of the original or day-one release).
Spoken-word boundary: 
-----
## Media Taxonomy

If a Work Type is seen in more than one Work Type List, the Series, Work, or Artifact needs to be specified which parent Work Type(s) or Content Format(s) it belongs to.

"/" in a Work Type means one, the other, or both options need to be specified.

### Content Format 1. Game

**Work Types:**

1. Tabletop Games
2. Video Games
3. Object-Based Arcade Games
4. Telecommunication Games

### Content Format 2. Publication

**Work Structure: Monographs**

Work Types:

- Books
- Magazines
- Newspapers
- Zines
- Documents
- Dictionaries
- Manuscripts
- Tabletop Manuals
- Newsletters

**Work Structure: Periodicals**

- Books
- Magazines
- Newspapers
- Zines
- Documents
- Manuscripts
- Newsletters

### Content Format 3. Audio Work

**Work Structure: Standalone Audio**

Music Work Types:

- Songs
- Soundtracks
- Non-Musical Sound Arts
- Live Event Recordings

Non Music Work Types:

- Primarily Spoken Word Recordings
- Audio Dramas
- Ambiences
- Electronic Signals
- Extended SFXs
- Commercials
- Live Event Recordings
- Audio News
- Ringtones

**Work Structure: Audio Programs**

Work Types:

- Podcasts
- Radio Shows
- Audio Drama Series
- Sports Leagues/Sports Organizations

### Content Format 4. Video

**Work Structure: Discrete Videos**

Work Types:

- Movies
- TV Shows (via TV Mini Series)
- Video News
- User-Generated Videos
- Non-Live One-Off Video Broadcasts
- Commercials
- Live Event Recordings
- Interactive Videos
- Music Videos

**Work Structure: Video Programs**

Work Types:

- TV Shows
- Sports Leagues/Sports Organizations
- Video Web Series
- Live Event Programs

### Content Format 5. Slideshow

**Work Structure: Discrete Slideshows**

Work Types:

- Presentation Decks
- Photo Galleries
- Commercials
- Non-Live One-Off Slideshow Broadcasts
- Music Slideshows
- Filmstrips
- User-Generated Slideshows
- Stereoscopic Slide Reels
- Flipbooks

**Work Structure: Slide Programs**

Work Types:

- Serialized Slideshows
- Ongoing Photo Blogs/Slideshow Vlogs
- Teletext/Videotex Services

### Content Format 6. Software

**Work Types:**

- Operating Systems
- Utility Applications
- Server & Network Softwares
- Plugins & Extensions
- SDKs, Runtimes & Middlewares
- Firmwares
- Browers
- Desktop Clients
- File-Hosting Service/Synchronization Services
- E-Learning Platforms/LMS Applications

### Content Format 7. Networked Media

**Platform Work Types:**

- Streaming Services
- Social Networks
- Discussion Platforms
- Online Marketplaces
- Wikis/Encyclopedias
- Online Databases
- Creative Applications
- Video-Sharing Platforms
- Social Catalogings
- AI Platforms
- Static Websites/Fansites
- Search Engines
- Desktop Clients
- Virtual Worlds
- Game Creation Systems
- Discussion Protocols/Decentralized Networks
- Restaurant Ordering Platforms
- Software Landing Pages
- Download Portals
- Webmail
- File-Hosting Service/Synchronization Service
- Institutional Portal
- E-Learning Platforms/LMS

**Non-Platform Work Types:**

- Static Websites/Fansites
- Desktop Clients
- Discussion Protocols/Decentralized Networks
- Software Landing Pages
- Download Portals
- Webmail
- E-Learning Platforms/LMS

### Media Channels

1. Physical
2. Broadcast
3. Telecommunication
4. Digital

### Media Product Type

1. Physical Tabletop Games - Physical
2. Page Bound Media - Physical
3. Magnified Media - Physical
4. Interchangeable Media - Physical
5. Embedded General-Purpose Software - Physical
6. Embedded Dedicated Devices - Physical
7. Theatrical Screenings - Physical, Broadcast, Digital (via Digital Broadcast)
8. TV Broadcasts - Broadcast
9. Radio - Broadcast
10. Dedicated Amusement Cabinets - Physical
12. Telecommunications - Telecommunication
13. Digital - Digital
14. Multimedia - Physical With/Without Telecommunication Only.

## Who I am

I am not a programmer. I am the data designer. My earlier scripts were written by AI and were kind of unreliable while constant guessing, which is why I'm looking for a human developer.
