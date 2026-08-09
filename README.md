# Find Rental Housing

`find-rental-housing` is a reusable Codex skill for researching, comparing, contacting, and tracking long-term rental housing across countries.

It helps renters work across languages, currencies, time zones, local rental conventions, and communication barriers. The skill keeps consequential actions—such as sending a message, submitting an application, uploading documents, or paying a deposit—under the user's control.

## What it can do

- Gather hard requirements and preferences for apartments, rooms, houses, and other rentals
- Research live listings and verify important details against official sources
- Compare rent, mandatory fees, deposits, commissions, utilities, and move-in costs
- Find official phone numbers, email addresses, contact forms, and advertised messaging channels
- Format verified telephone numbers for international dialing
- Draft email, SMS, contact-form, and messaging-app inquiries
- Help users who cannot place international calls request a written reply or internet call
- Request live or recorded video tours using a mutually available service
- Coordinate tour times across time zones
- Track listings, outreach, replies, tours, and applications
- Flag missing evidence, source conflicts, privacy risks, and common rental-scam warning signs

## Install with Codex

Ask Codex to install the skill from this repository:

```text
Use $skill-installer to install the find-rental-housing skill from
https://github.com/MINGKEVINCHEN/find-rental-housing/tree/main/find-rental-housing
```

The installer places the skill in your personal Codex skills directory. It becomes available on your next turn.

## Manual installation

Clone this repository and copy the `find-rental-housing` directory into your Codex skills directory as `find-rental-housing`.

Typical destination:

```text
~/.codex/skills/find-rental-housing
```

The installed directory should contain `SKILL.md` directly:

```text
~/.codex/skills/find-rental-housing/SKILL.md
```

Start a new Codex turn after installation.

## Use the skill

Invoke it explicitly with `$find-rental-housing`, or ask Codex for a rental-search task that matches its description.

### Research only

```text
Use $find-rental-housing to find five furnished studios in Lisbon under
EUR 1,500 per month. I need a six-month lease starting October 1.
Research only—do not contact anyone.
```

### Compare listings

```text
Use $find-rental-housing to compare these three listings. Show the full
recurring cost, move-in costs, commute tradeoffs, and anything that still
needs verification.
```

### Draft an international inquiry

```text
Use $find-rental-housing to find the official contact for this property and
draft an email asking about availability and total fees. I am in Shanghai and
cannot make international phone calls. Do not send the email yet.
```

### Request a remote tour

```text
Use $find-rental-housing to draft a message requesting a live video tour or
recent recorded walkthrough. Offer two suitable times in both Tokyo and
London time, and ask which video platform the manager supports.
```

### Track a search

```text
Use $find-rental-housing to create a tracker for my apartment search in
Toronto. Record verified contacts, listing currency, mandatory fees, contact
status, and video-tour availability.
```

## How authorization works

The skill distinguishes research and drafting from external actions. By default, it will not:

- send or submit a message
- apply for a property
- upload identity, income, or immigration documents
- solve a CAPTCHA
- pay a fee or deposit
- accept terms or sign a lease

Codex should obtain explicit approval for the exact higher-impact action and report success only after observing a confirmation signal.

## Tool availability

The skill does not require a specific marketplace, browser, email provider, spreadsheet service, model, or communication platform. It uses capabilities available in the current Codex environment and falls back to verified contact information plus copy-ready text when direct sending is unavailable.

Live listing research and time-sensitive verification require appropriate web or browser access. Sending email, editing a connected tracker, or monitoring replies requires the corresponding authorized tool or connector.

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

`agents/openai.yaml` contains Codex interface metadata. It does not restrict which agent, model, marketplace, or communication provider may be used.

## Important limitations

Rental prices, fees, availability, exchange rates, and local rules can change quickly. A listing, professional-looking website, or video tour does not prove that a property or contact is legitimate. Verify high-impact legal and payment decisions through current authoritative local sources and appropriate professionals.
