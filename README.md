# SERICS

**Reading · Assessment · School**

A single-file, offline-first K–12 learning app for iPad, phone and laptop.
Published by **SERICS (Shenzhen) Electronic Technology Co., Ltd.**
赛瑞科思（深圳）电子科技有限公司

<https://tsinglanteacher.github.io/SERICS-/>

</div>

---

## 1. What SERICS is

SERICS is a self-contained educational application for early readers and primary classrooms. It
bundles levelled reading, phonics, handwriting, vocabulary, mathematics, science, languages, an
adaptive reading assessment, teacher tools and an offline assistant into **one HTML file** that runs
in a browser, installs to the iPad home screen as a PWA, and keeps working with no network.

It is designed for the realities of a classroom: shared devices, unreliable Wi-Fi, mixed English and
Chinese, young children who need large touch targets, and teachers who need evidence of progress
without exporting data to a third-party spreadsheet.

- **One-time purchase:** RMB 15 per device licence (school/class licences quoted separately).
- **No accounts required** for students: a local name + PIN profile is enough.
- **No advertising, no tracking, no analytics.**
- **Bilingual:** English and 中文 throughout, including the legal terms.

> The application was previously developed under the working name **KAVI**. SERICS is the current
> product and company brand; the in-app legal document records the naming history.

---

## 2. Features

### Three doors
A 4-second brand splash leads to **SERICS Learn**, **SERICS Assess** and **SERICS School**.
Each door opens its own scoped login: students use name + PIN; teachers and schools use email +
password. On an iPad opened inside WeChat or from a local file preview, an in-app gate explains how
to move the page into Safari.

### Levelled readers A–F
Nineteen decodable books across six levels, each written to a target word count, sentence length
and phonics focus:

| Level | Target | Written with |
|---|---|---|
| A | 20–40 words | CVC words, one sentence per page |
| B | 40–70 words | digraphs and blends |
| C | 70–100 words | vowel teams, short paragraphs |
| D | 100–140 words | multi-syllable words, dialogue |
| E | 140–190 words | inference, richer vocabulary |
| F | 190–240 words | figurative language, theme |

Tap any word to hear it, use **Read to me** for sentence-by-sentence modelling, then answer a
two-question comprehension check. Finishing a book offers one-tap logging.

### Letter Snake
A 12×12 snake game that teaches alphabetical order. The child eats **A → Z in order**; every correct
letter grows the snake and the pace increases. Eating the wrong letter — for example **H** when **F**
is next — hitting a wall, or biting the tail ends the game. Swipe, arrow keys or the on-screen
D-pad.

### Handwriting
Print A–Z, a–z, 0–9, words, 21 blends, 30 Chinese radicals and 50 Chinese characters, plus a full
**cursive** strand (a–z, A–Z and 12 joined words) rendered in Playwrite GB J with a start dot,
joined-letter corridor and coverage scoring.

### Phonics, sight words, vocabulary
Phonics lab with sound boxes and blending; Dolch 220 across five levels; sentence jumbles; word
matching, sorting and odd-one-out games.

### Subjects
Mathematics, English, Science (10 topics × 5 questions) and Languages, with practice rounds and
progress tracking.

### Assessment
An 87-item adaptive reading assessment (30 items administered) producing a KAVI/SERICS Point score,
independent reading band, zone of proximal development, skill profile and a printable report.

### Teacher and school tools
Class data centre, student records, licences and exports. Teacher accounts are local to the device
unless a school deployment is configured.

### Offline assistant
A child-safe assistant with a built-in dictionary (1,500+ entries), maths and science helpers,
phonics guidance and a curated question bank. AI chat runs through a SERICS-operated proxy and is
metered with credits (25 free, then packs); the rest of the app never needs the network.

### Reading log
Entries live **in the app**, attached to the student profile: minutes, book, date, streak, weekly
goal and recent history. There are no QR codes and no external Excel/Tencent Sheet integration.

---

## 3. Quick start

### Run the built app
Open [`site/index.html`](site/index.html) in a browser. For correct service-worker behaviour, serve
the folder over HTTP:

```sh
cd site
python3 -m http.server 8080
# open http://localhost:8080
```

### Deploy to GitHub Pages
This repository deploys `site/` automatically via GitHub Actions.

1. **Settings → Pages → Source: GitHub Actions.**
2. Push to `main` (or run the **Deploy SERICS to GitHub Pages** workflow manually).
3. Open <https://tsinglanteacher.github.io/SERICS-/>.

### Install on iPad
Open the Pages link in Safari → **Share → Add to Home Screen**. It then launches full-screen and
works offline. On WeChat, tap **••• → 在浏览器打开** first.

---

## 4. Repository layout

```
site/                     deployable app (index.html, manifest, service worker, icons)
source/                   full source and build pipeline
  src/                    one module per activity (readers, snake, tracing, …)
  content/                dictionary, Chinese, science, assessment banks (JSON)
  legal/                  legal Markdown (EN/中文), assignment documents, font licence
  assets/                 embedded fonts and wordmark
  build.py                splices modules into the single-file app
  brand/serics/           rebrand script and PWA builder
scripts/rebuild.sh        rebuild site/index.html and bump the cache version
.github/workflows/        Pages deployment
```

---

## 5. Build

Requirements: **Python 3** (standard library only). No Node, no npm, no CDN.

```sh
cd source
python3 build.py                 # compile modules into KAVI23.html
python3 brand/serics/rebrand.py  # SERICS wordmark and copy
cd ..
./scripts/rebuild.sh             # copy to site/index.html + bump service worker
```

`build.py` is idempotent: it re-generates the legal data, embeds the JSON content banks and the
cursive font, then re-splices the `src/*.css` and `src/*.js` modules into the base document.

### Quality gate
`source/_qa.html?run=1` is a headless 132-check harness covering boot, doors, logins, readers,
cursive tracing, Letter Snake, the assessment desk, the local reading log and the AI credit logic.
Run it in Chrome after any change.

---

## 6. Technical notes

- **Single file.** All CSS, JavaScript, images, fonts and content are inlined. No external requests
  are required at runtime.
- **Offline.** A service worker precaches the app; the manifest enables standalone installation.
- **Storage.** Profiles, PINs, progress, stars and reading logs are stored in the browser's
  `localStorage` on the device (`rcc_v3_data`, `kavi_ai_credits`, `kavi_chat_on`, `kavi_chat_proxy`,
  `kavi_teacher_me`, `kavi_teacher_email`). Clearing site data erases them.
- **Speech.** Read-aloud uses the device's built-in Web Speech voice; no audio is uploaded.
- **AI.** The optional assistant talks only to the configured SERICS proxy, and only when a teacher
  enables it and credits remain.
- **Accessibility.** Large touch targets, keyboard support for the snake, high-contrast dark theme,
  adjustable read-aloud rate.

---

## 7. Privacy in brief

- No analytics, advertising SDKs or third-party trackers.
- Student profiles and reading records stay on the device unless a school deployment explicitly
  synchronises them.
- A PIN protects local access on a shared device; it is **not** encryption, and SERICS cannot recover
  a lost PIN.
- Read-aloud sends text only to the device's speech engine; the optional AI assistant sends the
  child's question to the SERICS proxy, never a name or profile.
- Parents and guardians may review, correct or delete a child's data in the app, or write to the
  privacy contact below.

The full privacy terms — including lawful bases, retention, international transfers and data-subject
rights — are in the in-app **Legal** screen (v1.5, section 13).

---

## 8. Legal

> **Binding terms.** The complete and binding terms are the ones presented in the app under
> **Legal → Terms & Privacy** (version 1.5, effective 16 November 2026). This README summarises them
> for repository readers. If this summary and the in-app terms differ, the in-app terms prevail.

### 8.1 Copyright notice

Copyright © 2026 **SERICS (Shenzhen) Electronic Technology Co., Ltd.**
(赛瑞科思（深圳）电子科技有限公司). All rights reserved.

SERICS is registered in the People's Republic of China at Xili, Nanshan District, Shenzhen,
Guangdong, under Unified Social Credit Code **91440300MA5HQH1H5P**.

### 8.2 Ownership of the SERICS Works

The application, its name, logo, interface, original reading passages, question sets, phonics,
vocabulary, mathematics and science content, teaching sequences, assessment items, scoring logic,
audio recordings, artwork and software code (together, the **"SERICS Works"**) are owned by SERICS
or licensed to it, and are protected by copyright, software copyright, database rights, design
rights, trade-mark and other laws of the People's Republic of China and of other countries.

All right, title and interest in the SERICS Works — including all registrations and applications —
vest exclusively in SERICS. No founder, employee, contractor, school, teacher, student or contributor
acquires any ownership interest by contributing to, testing, translating, editing or using the
application. All rights not expressly granted are reserved, and SERICS enforces its intellectual
property rights.

Every person who creates, adapts or contributes to the SERICS Works for SERICS assigns to SERICS,
by written agreement, all economic rights capable of assignment, and consents to credit being given
in the form SERICS chooses, including omission. Moral rights that cannot be waived remain with the
author and are respected.

### 8.3 Licence granted to users

Subject to the terms and to payment of the price, SERICS grants you a **personal, non-exclusive,
non-transferable, revocable, royalty-free licence** to install and use the application for
educational purposes — in a classroom, at home or in another non-commercial teaching setting — on
devices you own or control.

A school that purchases the application may install it on its own devices and make it available to
its enrolled students and teachers as part of its teaching programme. This is the only permitted
form of sharing.

### 8.4 Restrictions

You must not:

- copy, modify, translate, resell or create derivative works from the application, except as allowed
  by law;
- remove or alter any copyright, trade-mark, price or attribution notice;
- reverse-engineer, decompile or disassemble the application, except where the law expressly permits;
- use the application to build a competing product, or to train, test or improve another product or
  model;
- scrape, extract or re-publish the content, question banks or dictionary;
- circumvent any licence check, payment mechanism or access control;
- use the application for any unlawful purpose, or in any way that harms a child or another person.

### 8.5 Price

The application is sold as a **one-time purchase of RMB 15** (fifteen renminbi), inclusive of
applicable taxes where required, through the app store or other authorised channel. The price covers
the devices permitted by that channel; there are no in-app purchases, subscriptions or advertising
charges. School or class licences are priced separately and confirmed in writing. Evaluation and
beta builds are for testing only and carry no right of continued use or support. Refunds follow the
rules of the store or channel of purchase and any mandatory consumer law.

### 8.6 Trade marks

**SERICS**, the SERICS wordmark and logo, **Reading Coach**, and the product and service names,
slogans and visual identity used in the application are trade marks or registered trade marks of
SERICS. No licence to use any trade mark is granted except as necessary to refer accurately to the
application. The application was previously developed under the working name **KAVI**; SERICS does
not claim or use that name as a trade mark.

### 8.7 Third-party components and attribution

- **StoryWeaver** (storyweaver.org.in), an initiative of Pratham Books: selected children's books
  are embedded under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** licence,
  with attribution in the Credits & Licences panel. CC BY 4.0 material remains owned by its
  respective authors and licensors; nothing in these terms transfers ownership of it to SERICS or
  grants SERICS the right to relicense it.
- **Playwrite GB J** typeface: © the Playwrite Project Authors, licensed under the **SIL Open Font
  License 1.1**. A copy of the licence is supplied at
  [`source/legal/fonts/OFL.txt`](source/legal/fonts/OFL.txt).
- System fonts, emoji and the device's speech voice are supplied by the operating system or their
  licensors and remain subject to their own terms.

### 8.8 Student data and accounts

Where a user signs in with an account, the account email address and associated profile and
progress data may be synchronised to secure servers operated by or for SERICS, so that progress
follows the learner between devices. Without an account, profiles, PINs and learning records stay in
the application's storage on the device. Read-aloud passes text only to the device's built-in speech
voice. SERICS does not sell personal information.

For users in the European Economic Area, the United Kingdom, or another jurisdiction with
comparable law, SERICS acts as controller of account data and processes it on the bases of contract
performance, legitimate interests (security and improvement) and consent where required. Personal
information may be transferred to and processed in the People's Republic of China under appropriate
safeguards. Data-subject requests may be made using the contact details below.

### 8.9 Educational disclaimer

The assessment, reading bands, scores and reports are **indicative teaching tools**, not a clinical,
psychological or diagnostic assessment, and must not be used as the sole basis for placement,
admission, labelling or any decision affecting a child's rights or opportunities. Teachers and
guardians should interpret results alongside professional judgement and other evidence. SERICS does
not guarantee any educational outcome.

### 8.10 Disclaimer of warranties

To the fullest extent permitted by law, the application is provided **"as is"** and **"as
available"**. SERICS does not warrant that it will be uninterrupted or error-free, that content is
complete or current, or that it will meet a particular purpose. Nothing excludes warranties that
cannot lawfully be excluded, including statutory consumer guarantees.

### 8.11 Limitation of liability

To the fullest extent permitted by law, SERICS is not liable for indirect, incidental, special,
punitive or consequential loss, or for loss of data, profit, goodwill or opportunity, arising from
use of or inability to use the application. Where liability cannot be excluded, SERICS's total
liability arising out of or relating to the application is limited to the greater of the amount paid
for the application or **RMB 100**. Nothing limits liability for death or personal injury caused by
negligence, fraud, or any other liability that cannot be limited by law.

### 8.12 Indemnity

You agree to indemnify and hold harmless SERICS, its officers, employees and contractors against
claims, losses and reasonable costs arising from your breach of these terms, your misuse of the
application, or your infringement of the rights of a third party.

### 8.13 Governing law and disputes

These terms are governed by the laws of the **People's Republic of China**, without regard to
conflict-of-law rules. Disputes are to be resolved through friendly consultation; if that fails
within 30 days, the dispute is submitted to the competent court in Shenzhen, Guangdong, unless
mandatory law provides otherwise.

### 8.14 Assignment, notices and entire agreement

You may not assign these terms; SERICS may assign them to an affiliate or successor. Notices to
SERICS go to **chris@serics.cn**; notices to you go to the account email or are shown in the
application. The in-app terms, together with any written licence or school agreement, are the entire
agreement and supersede prior discussions on the same subject.

### 8.15 Contact and document control

- Product, licensing and general questions: **chris@serics.cn**
- Privacy and data requests: **data@KAVI.com**
- Postal address: Xili, Nanshan District, Shenzhen, Guangdong, People's Republic of China
- Legal version: **1.5**, effective 16 November 2026
- Owner: SERICS (Shenzhen) Electronic Technology Co., Ltd. · USCC 91440300MA5HQH1H5P

---

## 9. Contributing and security

The repository is maintained by SERICS and its authorised contractors. External contributions are
not accepted unless covered by a signed contributor agreement assigning all economic rights to
SERICS. Security issues should be reported privately to **chris@serics.cn** rather than opened as
public issues.

---

<div align="center">

**SERICS** · Reading · Assessment · School
© 2026 SERICS (Shenzhen) Electronic Technology Co., Ltd. · All rights reserved.
</div>
