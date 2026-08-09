# Find US Rental Housing

`find-rental-housing` is a Codex skill for finding long-term rentals in the United States, reaching a verified property representative, and obtaining a recorded video tour or scheduling a live video-call tour.

Its default workflow ends at the successful tour handoff. It does not manage applications, document uploads, screening, deposits, payments, or lease execution unless the user explicitly requests a separate expansion of scope.

## What it does

- Gather hard requirements and preferences for US apartments and other long-term rentals
- Search Zillow, Apartments.com, HotPads, official property sites, and sources supplied by the user
- Open live listings, identify exact units, consolidate duplicates, and flag source conflicts
- Compare rent, mandatory recurring fees, disclosed move-in costs, concessions, availability, and renter priorities
- Find official property, manager, brokerage, agent, or landlord contact channels
- Draft and, after approval, send email, marketplace, contact-form, SMS, or call-request messages
- Corroborate that a respondent is associated with the advertised property
- Request a recent recorded walkthrough or arrange a live video tour
- Coordinate video-call dates, time zones, platforms, and joining details
- Track outreach until the recorded tour arrives or the live tour is confirmed

## Install with Codex

Ask Codex:

```text
Use $skill-installer to install the find-rental-housing skill from
https://github.com/MINGKEVINCHEN/find-rental-housing/tree/main/find-rental-housing
```

The skill becomes available on your next turn.

## Manual installation

Copy the repository's `find-rental-housing` directory into your personal Codex skills directory so that this path exists:

```text
~/.codex/skills/find-rental-housing/SKILL.md
```

Start a new Codex turn after installation.

## Example requests

### Search and compare

```text
Use $find-rental-housing to find five studios in Chicago under $1,800 with
parking. Search Zillow, Apartments.com, and HotPads. Research only for now.
```

### Use a source supplied by the renter

```text
Use $find-rental-housing to evaluate this listing along with comparable
apartments nearby. Verify the property and contact information using official
sources before recommending outreach: [listing URL]
```

### Draft contact without sending

```text
Use $find-rental-housing to find the official manager for this apartment and
draft a message asking whether it is available and whether they offer a live
or recorded video tour. Do not send anything yet.
```

### Contact and arrange a tour

```text
Use $find-rental-housing to contact the selected properties after showing me
each final message for approval. Verify the respondent's affiliation and stop
after we receive a recorded walkthrough or confirm a live video-tour time.
```

### Renter outside the US

```text
Use $find-rental-housing to contact this Seattle property. I am in Shanghai
and cannot make US phone calls. Ask for a written reply and offer video-tour
times in both Pacific Time and China Standard Time.
```

## Workflow endpoint

The default workflow is complete only when:

1. The contact is reasonably corroborated as the agency, manager, agent, or landlord responsible for the property; and
2. The renter receives a usable recorded tour or a live video appointment is confirmed with the date, time, time zones, platform, and access details.

The skill then summarizes the supporting evidence and tour details and stops.

## Authorization boundaries

Research and drafting do not authorize external actions. Codex should obtain approval before sending or submitting a message and report success only after observing confirmation.

The following are outside the default workflow:

- rental or tenant-screening applications
- identity, income, employment, immigration, or banking documents
- application fees, holding deposits, security deposits, or other payments
- lease review, acceptance, or signature

Codex should handle any of these only when the user explicitly requests the additional task. A request from a property contact does not itself expand the user's authorization.

## Tools and sources

Zillow, Apartments.com, and HotPads are preferred search starting points when accessible. The skill also uses official property and management sites, other relevant US rental sources, and any source supplied by the user. These sources are not endorsements, and listing access can depend on geography, authentication, and anti-automation controls.

The skill does not require a particular browser, email provider, model, spreadsheet service, or video platform. It uses authorized capabilities available in the current Codex environment. If direct sending is unavailable, it provides verified contact information and copy-ready text.

## Repository structure

```text
find-rental-housing/
|-- SKILL.md
|-- agents/
|   `-- openai.yaml
`-- references/
    |-- contact-workflow.md
    |-- message-patterns.md
    |-- rental-safety.md
    |-- search-and-verification.md
    `-- tracker-schema.md
```

`agents/openai.yaml` contains Codex interface metadata. It does not restrict the agent, model, browser, listing source, or communication provider.

## Safety limitations

Rental prices, fees, concessions, and availability can change quickly. A listing, professional-looking website, marketplace account, email signature, or video call does not prove legitimacy. The skill reports verification evidence and unresolved uncertainty rather than guaranteeing that a person or listing is genuine.
