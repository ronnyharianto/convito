# Convito — Product Brief v1.0

> Undangan untuk acaramu yang paling berarti.

Status: **complete**. Appearance and copy follow `brand/BRAND.md`.

## 1. What it is

A digital invitation platform for any kind of event. Used by people inviting their own
guests, and by event organisers who run events for clients.

It has four parts:

- The **invitation** — a page a guest opens from WhatsApp, on a phone, on mobile data.
- The **workspace** — one event and everything around it: the guest list, the invitation,
  and the people helping to run it. An account can own several workspaces.
- The **check-in screen** — the door, from MVP 2.
- The **marketplace** — templates by other authors, from MVP 3.

The **host** is the account that owns the workspace. An editor does the same work; a
viewer only reads.

## 2. Who it is for

Anyone who wants to hold an event.

What an account gets:

- **Workspace** — one event, with its own guest list, invitation, and collaborators. One
  workspace holds one event, and an account can own more than one, so an organiser runs
  one workspace per client.
- **Roles** — a workspace is shared with other accounts as `owner`, `editor`, or `viewer`.
  Owner and editor do the same work. The owner holds the data, and only the owner can
  delete the workspace or hand it to another account. A viewer sees the guest list, the
  invitation, and the counts, but not guest phone numbers or gift details.

## 3. The core loop

```mermaid
flowchart LR
    workspace["Create a workspace"] --> template["Choose a template"]
    template --> invitation["Write the invitation"]
    invitation --> guests["Add guests"]
    guests --> link["Send a guest link"]
    link --> rsvp["Guest responds"]
    rsvp --> count["Host reads the count"]
    count -.-> checkin["Checked in at the door"]
```

The dotted step is the day of the event, and it arrives in MVP 2. MVP 1 has no check-in of
any kind.

## 4. Releases

Nothing costs a host before MVP 3, and the features of MVP 1 and MVP 2 stay without charge
after it. MVP 3 sells templates; it does not charge for the workspace.

### MVP 1 — the loop works end to end

A host can invite, a guest can respond, and the host can count.

- **Account** — sign in with Google, and only with Google. There is no password to create
  or reset, and the account appears the first time someone signs in; the Google email
  address is the account's address. A second OAuth provider may follow, but only one that
  costs the host nothing and is common enough that a host already has an account there.
- **Workspace** — created by its owner, who can invite other accounts to collaborate.
- **Templates** — several ready layouts. A template sets the layout, colour, and type, and
  it holds fixed slots for the text and fixed placeholders for photos. The fields are the
  same in all of them. The host writes the content and puts photos into the placeholders,
  and can change both at any time, before or after the first guest link. The template
  itself can be replaced at any time as well; what the host cannot change is the layout,
  colour, or type. A guest link keeps working through a template change.
- **Details** — the facts every invitation has to state, which the template places into
  its own slots. The event name, the date, the time, and the venue are required, and no
  guest link can be sent until they are filled. Optional: names to celebrate (one or two,
  as the event needs), a map link the host pastes, and a description.
- **Guest list** — add one by one, or import a CSV with one name per row and an optional
  phone number; duplicates are skipped and listed after the import. Group into named
  groups such as family or office; a guest can sit in more than one group. A guest is a
  name and a party size; a phone number is optional.
- **Guest link** — one link per guest, covering the whole party. The page names the guest
  it belongs to and asks how many people are coming. The host sends it manually; when the
  guest has a phone number, Convito offers a `wa.me` link that opens WhatsApp with the
  message ready to send. There is no bulk send.
- **RSVP** — coming, not coming, or unsure, with the number of people the answer covers.
  The number cannot exceed the party size. A guest can change the answer until the event
  date.
- **Calendar** — after answering, the guest can add the event to their calendar, at a time
  they choose.
- **Guest book** — wishes and prayers, shown on the invitation as they arrive. The host
  can hide a wish, and it disappears from the invitation; hiding can be undone.
- **Digital envelope** — the host's bank account, e-wallet, and QRIS, shown on the
  invitation. The owner or an editor writes each one in, or uploads the QRIS image from
  their own bank or e-wallet; Convito stores what they give it and shows it as given.
  There is no connection to a bank, an e-wallet, or a payment provider, so the money
  settles to the host's own account. Convito holds no funds and processes no payment.
  Each of the three is optional, and an empty one is not shown.
- **Counts** — invited, responded, and coming, on one screen (see §5).
- **Collaboration** — owner, editor, and viewer, as in §2.
- **Request form** — what the host wishes the product did, with a contact Convito can
  reply to.

The invitation loads on a phone over mobile data: no video, and all text is readable
before any image loads. Budget: the first screen is readable within 2 s on a slow 3G
connection.

Not in MVP 1: check-in, password sign-in, reports beyond counts, the marketplace, custom
domains, editing of layout, colour, or type, push notifications, card payments, payouts.

### MVP 2 — the day of the event

- **Check-in** — a QR per guest, on the guest's page, and a check-in screen with a scanner
  for the host. The scanner runs in the browser; nothing to install. Owner and editor can
  open the check-in screen; a viewer cannot.
- **Offline** — the guest list is kept on the device and each check-in is stored locally,
  then sent when the connection returns. Two devices can work at once, and a second scan
  of the same guest shows that the guest is already checked in.
- **Fallback** — when a QR cannot be scanned, the host finds the guest by name.
- **Live count** — the counting screen updates as guests check in, not only on reload.
- **Opened status** — whether a guest has loaded the invitation page, and when, recorded
  the first time only.
- **Report** — invited, responded, coming, not coming, unsure, checked in, and not checked
  in. Export to PDF.
- **Push reminder** — for guests who answered coming, at the time they chose, as a browser
  notification. It needs the guest's permission and a browser that supports it; a guest
  who does not allow it gets no reminder.

### MVP 3 — the marketplace

- **Templates** by other authors, browsed and previewed before use. A template is built in
  the same fixed layout system as MVP 1, with no free styling. There is no manual review;
  before listing, an automatic check renders the template and rejects anything that
  errors.
- **Purchase** — the price buys one invitation, meaning one workspace; another event means
  another purchase. The template can be replaced at any time, as in MVP 1.
- **Payment and payouts** to template authors.
- **Author profile**, and a record of what an account has bought.

## 5. Counts

Every count is a number of people, not of guest records. Invited is the total party size;
the other numbers use the number the guest answered.

| Number         | Means                                                         |
| -------------- | ------------------------------------------------------------- |
| Invited        | Party size of every guest on the list                         |
| Responded      | Answered coming, not coming, or unsure                        |
| Coming         | Answered coming, with the number of people they bring         |
| Not coming     | Answered not coming                                           |
| Unsure         | Answered unsure                                               |
| Checked in     | Guests who arrived at the door (MVP 2)                        |
| Not checked in | Never checked in, and did not answer not coming (MVP 2)        |

MVP 1 shows invited, responded, and coming, and refreshes when the host reloads. MVP 2
adds the rest and updates them live.

## 6. Data model, rough

Each model carries the release it first appears in.

- `account` (MVP 1) — a person who signs in, with an email address.
- `workspace` (MVP 1) — one event, with its guest list, its invitation, and its
  collaborators; separate from every other workspace.
- `workspace_collaborator` (MVP 1) — an account, a workspace, and a role: owner, editor, or
  viewer.
- `guest_group` (MVP 1) — a named group inside a workspace, such as family or office.
- `guest_group_member` (MVP 1) — a guest and a group; a guest can be in several groups.
- `guest` (MVP 1) — a name, a party size, an optional phone number, a unique token for
  their link, and the first time the link was opened (MVP 2).
- `invitation` (MVP 1) — the template, the content, the photos in its placeholders, and
  the gift details.
- `rsvp` (MVP 1) — a guest's latest answer: coming, not coming, or unsure, with the number
  of people it covers, and the time chosen for a reminder (MVP 2).
- `guestbook_entry` (MVP 1) — a wish from a guest, and whether the host has hidden it.
- `feature_request` (MVP 1) — a wish from a host, with a contact.
- `check_in` (MVP 2) — a guest checked in at the door, with a time and whether it was
  recorded offline before syncing.
- `template` (MVP 3) — a layout by an author, with a price and the result of the
  automatic render check.
- `template_purchase` (MVP 3) — an account, a workspace, the template it bought, and the
  price paid.
- `author_profile` (MVP 3) — the public face of an account that sells templates.
- `payout` (MVP 3) — money owed to an author, and whether it has been paid.

## 7. Terms

The Indonesian term is the source; English is its translation. One concept keeps one word,
in both languages.

| Indonesian           | English          |
| -------------------- | ---------------- |
| Akun                 | Account          |
| Ruang kerja          | Workspace        |
| Pemilik              | Owner            |
| Tuan rumah           | Host             |
| Kolaborator          | Collaborator     |
| Peran                | Role             |
| Undangan             | Invitation       |
| Templat              | Template         |
| Daftar tamu          | Guest list       |
| Grup tamu            | Guest group      |
| Tamu                 | Guest            |
| Tautan tamu          | Guest link       |
| Konfirmasi kehadiran | RSVP             |
| Hadir                | Coming           |
| Tidak hadir          | Not coming       |
| Belum pasti          | Unsure           |
| Registrasi kehadiran | Check-in         |
| Belum check-in       | Not checked in   |
| Buku tamu            | Guest book       |
| Amplop digital       | Digital envelope |
| Pengingat            | Reminder         |
| Laporan              | Report           |
| Pemindai             | Scanner          |

Ruang kerja is one event, so *acara* names the event in conversation but never the
workspace in the product. Host is the workspace owner; *owner* names the role. A template
is never called a theme, a guest link is never called a unique or personal link, and
check-in is never called attendance or registration.

## 8. Revisions

### 1.0 — 28 November 2026

The first version: the whole brief, read through and agreed before any application code
exists.

- **Event-neutral copy** — no example event types anywhere; the product is for any event.
- **Core loop drawn** — §3 shows the loop as a diagram, with check-in marked as MVP 2.
- **Account** — Google sign-in only, no password to create or reset, and one more OAuth
  provider allowed later under the free-and-common rule.
- **Templates** — a template fixes layout, colour, and type; content, photos, and the
  template itself stay free to change at any time.
- **Details** — the required facts (event name, date, time, venue) and the optional ones
  (names to celebrate, map link, description).
- **Digital envelope** — bank account, e-wallet, and QRIS as the host gives them, with no
  connection to a bank, an e-wallet, or a payment provider.
- **Releases** — MVP 1, MVP 2, and MVP 3 split by what each one adds, with what is not in
  MVP 1 stated outright.
- **Terms** — one Indonesian word and one English word per concept, and the words the
  product never uses.

Working copies before 1.0 were not kept. Each version from here on gets its own
subsection, newest last.
