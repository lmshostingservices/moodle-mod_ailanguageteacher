# Changelog

All notable changes to mod_ailanguageteacher are recorded here.

## 1.6.1 - 2026-12-07

### Fixed
- Code-quality release: passes Moodle's plugin checks (coding style, documentation comments, stylesheet). No changes to features or settings.
- The rebuilt JavaScript now matches its source exactly.
- An automated upgrade test failed on MySQL and MariaDB because of how it read its results. Only the test changed.

## [v1.6.0] - 2026-11-26

### Added
- **Bring your own AI.** With an LMS Labs Bring your own AI licence, scene drafts, scenes from the teacher's own AI assistant, scene pictures and phrase voices can run on the site's own AI (Moodle AI or the site's own provider keys, set in AI Grader Central Config) instead of LMS Labs credits. The LMS Labs service's own logic for each request runs inside Moodle, so drafts, pictures and voices are checked exactly as LMS Labs checks them; it was compared with the service's code on 24,000 generated requests and AI answers with no differences. No LMS Labs site ID or key is needed for this work, and the licence also unlocks the plugin.
- Teachers' confirmations and buttons say "your own AI" and show no credit price for work on the site's own AI. The settings page says which parts run on it.

### Notes
- Pictures on the site's own AI are cut to 1600 × 1000 around their centre, whatever size the AI draws. Phrase targets are found on the picture only when vision also runs on the site's own AI; otherwise Moodle's placement guesses stay for the teacher to check, as LMS Labs does when it cannot find them.
- Phrase voices on an own OpenAI key use the closest OpenAI voice to the chosen Chirp 3 HD voice. Voices made earlier on LMS Labs are kept.

## [v1.5.0] - 2026-11-14

### Added
- **Conversations of up to 6 phrases per picture.** Teachers can choose 1 to 6 phrases per picture (was 1 or 2). From 3 phrases, a picture is a short conversation: the AI-assistant instructions ask for the lines in the order they are said, with questions followed by their answers, and the picture numbers them in that order (not by where the speakers stand). Good for exam practice.
- **Show the first line.** A new activity setting. On pictures with two or more phrases, the first phrase is already in place in Practice and Test, marked "Given", so learners see how the conversation starts. It is not a chip, is not marked and does not count towards Practice mastery or the Test grade. It is switched on automatically when the lesson builder is set to 3 or more phrases.
- **Hear yourself.** After each spoken answer, learners can play back their own recording and compare it with Listen. The recording stays in the browser and is never uploaded or kept.
- **Minimum recognition confidence** (site setting, default 60%). When the browser is unsure what it heard, the learner is asked to say it again and the try doesn't count. Browsers that don't report confidence skip this check.

### Changed
- **Stricter browser speech checks.** Only the browser's first guess is scored. Before, the best of up to five guesses was used, so speech in another language, or with very unclear pronunciation, could be matched to the expected phrase and score 100%.
- The "Phrase x of y" label counts the given first line, so it matches the number on the picture.

### Notes
- Browser speech recognition is set to the language being taught, so it turns any speech into the nearest words of that language. It checks which words were said, not pronunciation. A real pronunciation check needs an AI audio service; this has been requested from LMS Labs and is not part of this release.
- Database: new field `ailanguageteacher.givenfirst` (default off for existing activities).

## [v1.4.7] - 2026-11-13

### Added
- Works with Client Portal 2.0.1 and later: each LMS Labs AI call made in a client's course, or by a client's people, is reported to the portal with the credits it used, so the site owner can see and invoice each client's usage. The service's own figure is used when its reply gives one; otherwise the plugin's published price. Calls that fail and polled jobs are never counted twice. Nothing changes on sites without Client Portal.

## [v1.4.6] - 2026-10-13

### Fixed

- **The spoken-answer check shows the phrase on the card.** When the learner's words were not close to anything, the check could show an accepted alternative instead (for example "Can I have some water?" for "Water, please."), which looked like the wrong phrase. The card's own phrase is now always shown, and an alternative only when the learner really said it.

## [v1.4.5] - 2026-10-13

- The editor now has two independent single-card slideshows: Scene labels and Optional distractors, with Previous/Next buttons and counters instead of a long mixed list.
- Clearly explains that distractors are optional answer choices, not picture labels. Navigation preserves edits and recordings; clicking a picture pin opens its label card.
- Added mobile-friendly controls, empty states and keyboard navigation. Automatic placements remain immediately available to learners without a save requirement.

## [v1.4.4] - 2026-10-13

- Automatically placed labels are available immediately in learner preview and learning. Moving, checking or saving them first is no longer required. Teachers can still edit them.

## [v1.4.3] - 2026-10-13

### Added

- New AI pictures request detected label positions only when LMS Labs advertises support. Positions are included in the unchanged 2-credit price.
- Matching unconfirmed labels use the detected positions and remain marked for teacher checking. Confirmed labels are never moved; missing or invalid positions preserve the existing guesses.
- Pending image requests retain their original body and key when capabilities change.

## [v1.4.2] - 2026-10-13

### Added

- **Labels are placed for the teacher.** Every label that is not on the picture yet is put on it, so the teacher only moves each one onto the right person or thing. One person's phrases sit together, different people are spread out, and "left", "right" or "middle" in the "Place on" description are followed. New AI scenes get this straight away; older scenes when they are opened.
- Placed-for-you labels pulse with a dashed outline and a "?", and a banner says how many need checking. Drag a label, or click it and then click the picture; "They are all in the right place" confirms them all.
- Learners only see labels a teacher has placed or checked. The scenes list shows "Labels to check", and the step does not move on until each scene has checked labels.

## [v1.4.1] - 2026-10-13

### Fixed

- **Microphone problems are explained.** With the browser's own speech recognition, a microphone that sends no sound, a missing microphone, or a speech service that does not answer each get their own message instead of "We couldn't hear you". The microphone shows a live level while listening, and words already heard are kept when the learner taps to finish early.
- The message under "Tap and say it" in Test is no longer cut off.

### Changed

- The example line is removed from the phrase card (Listen and Slowly stay) and from the scene editor.
- The AI-assistant prompt names who says each phrase: every person gets a name that shows whether they are a man or a woman, and phrases name the person spoken to (for example "Hi, Emily!"), so learners know which person to place each phrase on.

## [v1.4.0] - 2026-10-13

Follows the LMS Labs contract of 13 Oct 2026 for Language Teacher pictures. Owner-approved: **2 credits per picture** (Soft Skills pictures stay at 5) and 2 credits per voice.

### Added

- **LMS Labs AI pictures for scenes.** In the Pictures step, "Create AI picture (2 credits)" on each scene, "New AI picture" to replace one, and "Create the missing pictures: N (2N credits)". Every price is confirmed first; pictures are made one after another with a Stop button, and Back and Next are locked meanwhile. Uploading your own picture still works.
- The picture request is exactly `{prompt, style, maxCredits: 2}` to `POST /api/moodle/ai-language-teacher/images`. The English prompt names the country, every person or thing a phrase belongs to (so each is easy to point at), and each person's gender and an appearance that fits their name. It states the chosen style as a firm rule (style words in the scene description that clash are replaced) and keeps targets away from the top and bottom edges. It is at most 2,000 characters. No learner data is sent.
- **No picture at a price the teacher was not shown.** Moodle reads the free `images/capabilities` route (at most once an hour, on teachers' pages) and makes no new picture while `tariff.image` is missing or not 2, saying so in the Pictures step.
- Every request is stored with its key and exact body before it is sent and is never retried automatically: an unknown outcome keeps its key, and pressing the button again asks about the same request; a price rise (409 `PRICE_CHANGED`) and provider failures end as "not created, not charged"; a result LMS Labs no longer keeps (410) says so and is never made again on its own. A scene that already has a picture is never bought a second picture by "Create the missing pictures".
- New setting **LMS Labs AI pictures** (off by default): switch it on once LMS Labs offers Language Teacher pictures.

## [v1.3.9] - 2026-10-12

### Fixed

- **Full screen stays on to the end.** The player's frame now goes full screen (not just the lesson panel), so the results and "Try again" stay full screen instead of dropping out at the end. The results have their own full screen button, and the results card is centred on the screen. Nothing scrolls sideways at any size.
- In the full-window view used where the browser has no full screen for part of a page (iPhone Safari), the page could stay locked from scrolling after the lesson ended; leaving full screen now always unlocks it.
- An error message leaves full screen first, so it is never hidden behind it. Leaving the lesson leaves full screen.

## [v1.3.8] - 2026-10-12

### Changed

- **The AI-assistant prompt gives character limits.** Phrases and examples at most 150 characters (voices are at most 200), usage notes 180 and the scene context 260 (each under Moodle's limit), with a check to count and shorten before replying, and never to name a real person, brand or business.

## [v1.3.7] - 2026-10-11

### Changed

- **No voice is made while its price is unknown.** When the LMS Labs voice list does not publish a price per voice (`tariff.tts`), Moodle now waits as it does for a different price, instead of going ahead: a voice sent without a ceiling to an older LMS Labs could cost more than the teacher was shown (LMS Labs' recommendation of 11 Oct 2026). LMS Labs publishes `tariff.tts: 2` in development.

## [v1.3.6] - 2026-10-11

### Changed

- **Phrase voices cost 2 credits each** (owner-approved 11 Oct 2026; was 5). Every price shown and every ceiling sent (`maxCredits`) uses 2.
- **No voice is made at a price the teacher was not shown.** Moodle reads the price per voice that LMS Labs publishes in its catalogue (`tariff.tts`). While it is not 2, the Voices step says so and no new voice is asked for; voices already made keep playing, and a voice asked for before is still asked about with exactly its old body and key. The catalogue is read again after this upgrade (its cache key changed; no cache is purged).

### Fixed

- While voices are being made, Back and Next look disabled and do nothing, and leaving the page asks first (the run would stop).

## [v1.3.5] - 2026-10-11

### Fixed

- **The upgrade stopped with an error on sites already at 1.3.0** (version 2026101000). The traffic-light bars step used the database manager that only the earlier steps set up, so it failed when those steps were skipped. This was the real cause of the error seen on Moodle 4.4; the cache purge removed in 1.3.4 was not. The database manager is now set once for every step, and a new test upgrades from every released version. Nothing was changed in the database by the failed attempts, so the upgrade can simply be run again.

## [v1.3.4] - 2026-10-11

### Fixed

- The upgrade no longer purges a cache. On some sites (seen on Moodle 4.4) the voice catalogue cache could not be purged during the web upgrade, which stopped the upgrade with an error. The catalogue is now read again because its cache key changed. A site whose upgrade stopped can simply run the upgrade again with this version.

## [v1.3.3] - 2026-10-11

Follows the LMS Labs response of 9 Oct 2026 on free voice remakes (approved by Jamie: 10 free remakes per voice in a rolling 30 days).

### Added

- **Free phrase voice remakes after an edit.** Once the LMS Labs catalogue says `clipRefSupported`, every voice is sent with `clipRef` (a stable SHA-256 of a JSON array of component, site, activity, phrase and variant; no text or voice) and `maxCredits` (0 or 5, the price the teacher confirmed), after a free price check per voice (`speech/quote`). The Voices step and the scene editor show the price first.
- A voice request left unresolved before the upgrade is asked about again with its own key and exactly its old body, so it can never be charged twice; audio made before the upgrade still counts as made.
- A price rise (409 `PRICE_CHANGED`) is refused before anything is made or charged, with its own message.

## [v1.3.2] - 2026-10-11

### Changed

- Picture prompts (AI-assistant prompt and the picture request): each named person is drawn with a gender, age and appearance that fit their name and the country (for example, Priya looks South Asian).

## [v1.3.1] - 2026-10-11

Follows the LMS Labs release response of 9 Oct 2026 (5 credits per scene and per clip). No tariff change.

### Added

- **Traffic-light progress bars**: the mastery bars (activity page and reports) are red, amber or green. The bands are activity settings (default: amber from 40%, green from 70%).

### Fixed

- Charging wording: LMS Labs charges a scene or voice when it creates it, not when it reaches the site.
- A voice that can no longer be returned (410) no longer says it was charged: keep the reference and contact LMS Labs support before creating it again.
- New regression tests for sites that came from 1.1.0: the stored-requests table is created when missing, and 1.1.0 requests move with their keys.

## [v1.3.0] - 2026-10-10

Builds on 1.2.1. New tariffs approved by the owner on 8 Oct 2026: **5 credits per scene** (LMS Labs AI or the teacher's own AI assistant; was 3) and **5 credits per phrase voice clip** (was 1). Unchanged: 50 to unlock. LMS Labs charges these; Moodle shows them and asks first.

### Fixed

- **"Error reading from database" when creating scenes** on sites that had installed 1.1.0. Those sites never got the stored-requests table. The upgrade now creates it, moves any request 1.1.0 left unresolved (with its key, so asking again cannot charge twice), and removes the old table.

### Added

- **Voices that match who says each phrase.** A phrase that belongs to a woman or a man in the picture ("the male taxi driver") gets a female or male voice. The teacher sets the second voice in the Voices step and can choose per phrase in the scene editor. Voices already made keep their voice.
- **"Listen before speaking"** (Practice): the microphone opens once the learner has heard the phrase.
- **Test results as slides:** the result first, then one slide per scene with its picture and every phrase marked.
- **The situation as a short card**, one sentence per line, and character counters in the scene editor.

### Changed

- The prompt for the teacher's own AI assistant asks for "the woman at the door" or "the male taxi driver", so voices can match.

## [v1.2.1] - 2026-10-09

Builds on 1.2.0, which it replaces. It follows the LMS Labs handover of 9 Oct 2026 for the lesson import route. No tariff or database changes.

### Changed

- **An unexpected server error (5xx) is never taken as "not charged".** The request is kept, and the same button asks again with the same key. Only LMS Labs' documented provider failures count as a definite no.
- **"Already used with different content" (409) and "no longer available" (410) now say the earlier request may have been charged**, and tell the teacher to contact LMS Labs support before trying again.
- **A lost phrase voice says it may have been charged.** LMS Labs keeps no voices, so a completed voice that did not arrive cannot be recovered.
- **Every scene sent for charging has a title.** An empty title becomes "Scene N", because LMS Labs rejects empty titles.

## [v1.2.0] - 2026-10-08

Builds on the live 1.0.3, which it replaces. The number 1.1.0 is skipped because an earlier, withdrawn test build used it. Tariffs are unchanged: 50 credits to unlock, 3 per scene, 1 per phrase voice.

### Changed

- **Activation is now part of the plugin settings page.** The separate activation page is gone; in 1.0.3 it failed with an error when opened. The settings page shows the last known access, where the Site ID and API key come from, the balance, and "Check access" and "Unlock…". Opening the settings page never calls LMS Labs and never spends credits. The live price is checked and confirmed on the unlock step.
- **The whole plugin needs this site to be unlocked with LMS Labs**, either with 50 credits or free when LMS Labs has a record of a Moodle Marketplace purchase. Until then teachers cannot set up lessons and learners see "This activity is not available yet". An unlocked site stays usable when LMS Labs cannot be reached; only a definite "locked" answer locks it again.
- **One set-up path in nine steps**, moved through with Back and Next only:
  1. Language.
  2. Situations.
  3. Learners' language.
  4. Level.
  5. Create the scenes.
  6. Pictures.
  7. Voices.
  8. Check the scenes.
  9. Finish.

  A step bar shows where the teacher is ("Step 7 of 9"). Next stays closed until the step is done, and says why. "Set up the lesson" replaces "Build lesson" and "Scenes" in the menu, and opens at the first step that is not done yet.
- **Step 5 has two cards:**
  - "Let LMS Labs AI write it": 3 credits per delivered scene, confirmed first.
  - "Use an AI assistant": copy the prompt into ChatGPT or another assistant and paste the reply. These scenes now cost 3 credits each too, the same as LMS Labs scenes. Only the number of scenes and their titles go to LMS Labs (`POST /api/moodle/ai-language-teacher/lessons/import`), and the scenes are created only after LMS Labs confirms. This route has been requested from LMS Labs; until it is live the teacher is told it is not available yet.
  - A scene LMS Labs AI delivered is created free, once.
- **The free "Add scenes" upload is gone**, and so are the copy-paste picture prompts for other AI tools. Every scene is created in step 5. Teachers upload their own picture for each scene in step 6; LMS Labs AI pictures for Language Teacher have been requested.
- **Voices step.** The teacher chooses one LMS Labs Chirp 3 HD voice for the lesson; it is stored in the new `ttsvoice` field. "Create missing voices" then makes every missing phrase voice, one after another, at 1 credit each, confirmed first. The per-phrase "Create voice" in the editor uses the same voice, with no browser pop-up.
- **Slow listening uses the paid voice, slowed down**, instead of the browser's voice, at no extra cost.
- **The voice catalogue is kept in Moodle's cache for an hour** (a failure for five minutes), so learner pages no longer wait on LMS Labs.

### Fixed

- **Stuck requests.**
  - A refusal from LMS Labs (no credits, no entitlement, invalid input and so on) now ends the stored request, so the next click is a new request. In 1.0.3 the request stayed pending for ever.
  - "Still working" (202, honouring Retry-After) and "no answer" keep the same key, so the same button asks again and can never charge twice.
  - When an unfinished request had different content, the teacher can now choose to start again. In 1.0.3 the message said "Finish or reconcile it" with no way to do either.
  - A delivered draft or voice that cannot be used is ended rather than replayed, and the teacher is told to contact support.
- **Credentials never follow a redirect.** The LMS Labs transport and the balance check no longer follow redirects, so the Site ID and API key headers can only reach lms-labs.com. The unlock address is fixed to lms-labs.com; the `config.php` override is removed.
- **Phrase voice requests ask for MP3** (`Accept: audio/mpeg, application/json`), not only JSON.
- **Lesson draft requests are always written in English**, whatever the teacher's Moodle language, so the same choices always send the same request.
- **Draft checks.** A draft with malformed vocabulary or practice entries is rejected cleanly.
- **Code and docs.**
  - Moodle code-checker errors fixed (176 errors and 9 warnings in 1.0.3).
  - The scheduled task name is a language string.
  - The out-of-date phrase-voice cache test is rewritten for the current behaviour.
  - The changelog order and the upgrade docblock are corrected.
- **Privacy.** The privacy metadata now declares the stored files, the scene titles and Site ID sent to LMS Labs, and the learner's browser speech recognition.

## [v1.0.3] - 2026-09-28

### Added

- Administrator-only activation page with free access verification, live release/credit-price review and explicit POST confirmation before one-time site unlock.
- Durable pending marker and verification-first recovery for uncertain unlock responses; show unlimited/low balances, Marketplace restorations and server conflict messages without claiming a new debit for prior purchases.
- Activation uses the existing complete LMS Labs credential pair. Phrase request keys, 410 recovery, text drafting (3 credits) and speech (1 credit) are unchanged; no speech-to-text route is added.

## [v1.0.2] - 2026-09-28

- Teacher-initiated short lesson drafting uses the dedicated 3-credit text route; the temporary returned draft is editable and can be imported as ordinary Moodle scenes and phrases. Draft claims and request bodies are persisted before the call and expire after 24 hours.
- Teacher-initiated, one-credit phrase audio uses exact live Google voice capabilities and stores completed MP3 in Moodle. Learner listening never initiates a paid request. Speech-to-Text and image generation remain unavailable; browser transcript matching is not phoneme or accent scoring.
- Added persistent outbound operation claims and a Moodle upgrade savepoint. No production service publication is implied.

## [v1.0.1] - 2026-09-28

Release-pipeline test build.

### Changed

- Version 2026092800, release 1.0.1. No functional changes from 1.0.0 (version 2026092600).

## [v1.0.0] - 2026-09-27

First release.

### Added

- Activity module for teaching spoken phrases on pictures of real-life moments. The learning journey runs Study, Practice, Test.
- Study: phrase cards with meaning, "when to use it" notes, examples, listen and slow listen, and an optional speaking try.
- Practice: drag or tap each phrase to its place on the picture, then say it until mastered. There is a configurable pass score, a number of successes (optionally in a row) and a move-on option after a set number of tries. A progressive hint button, mastery stars and a summary are included.
- Test: match, listen and speak stages, marked on the server with per-attempt tokens so the browser never receives the answer key. Grading can use the highest, average, first or last attempt, with optional attempt and time limits.
- Lesson builder wizard. It covers the language taught with its regional variety (21 languages), situations from a catalogue or custom ones, the learners' language, and CEFR level with approximate IELTS bands for English. It writes a prompt for any AI assistant, then previews and imports the reply. Each picture holds one moment with at most two phrases (up to six pictures per situation), and extra phrases in an AI reply are split onto further pictures. Picture descriptions name the country of the variety taught, such as Spain for es-ES or Mexico for es-MX.
- Scene list and drag-and-drop phrase editor with quick add, colours, distractors, teacher recordings, picture upload (images or a ZIP) and learner preview.
- Speech: a provider-neutral speech service layer for phrase audio and spoken-answer checking, with the LMS Labs service (Google Cloud Text-to-Speech and Speech-to-Text) disabled until its contract is implemented and paid calls are approved. Meanwhile the browser's own voice and speech recognition, or a listen-back self-check, are used. Spoken answers are checked for the words recognised (not pronunciation); silence and unclear speech get no mark and don't count. Recordings are validated in PHP, and there is per-learner rate limiting.
- LMS Labs credentials come from LMS Labs Central Config (`local_aiconfig`: `siteid` and `apikey`) when it has both. The plugin's standalone Site ID and API key are a fallback, used only as a complete pair and never mixed with central values. Values are read when needed, never copied, so Central Config changes apply at once. The settings page shows which pair is in use.
- LMS Labs adapter limited to a read-only, advisory credit balance check. In-Moodle AI drafting is reported as not available.
- Reports on learners, phrases and attempts, with group filtering, paging, CSV and other downloads, and attempt deletion.
- Custom completion rules: finish Study, master every phrase, finish the Test.
- Gradebook integration, events, course reset, backup and restore (including user data and files), and duplication.
- Privacy API provider covering all plugin tables, files and the grades subsystem.
- Mustache templates for all pages and player views, and ES6 AMD modules with built files.
- PHPUnit tests (49 tests) and Behat features (8 scenarios, no JavaScript needed).
- Accessibility: keyboard-reachable report tables, labelled mastery dots and contrast fixes found by axe.

### Verified before packaging

- PHPUnit: 49 tests, 470 assertions, passing on Moodle 4.4.12+ and 4.5 (PHP 8.3), and on 5.0.10, 5.1.7+, 5.2.3+ and 5.3beta (PHP 8.4). This includes the speech service layer, tested with a fake service: spoken-answer checks, silence and unclear speech not counting, recording limits, and phrase-audio caching, and the LMS Labs credential resolution (Central Config first, standalone fallback, never mixed). Core privacy provider tests pass on 4.5 and 5.3.
- Behat: 8 scenarios pass on Moodle 5.3beta, and passed on 4.5 (Boost and Classic) before the two-phrases-per-picture change.
- Fresh install after uninstall on all six versions. `check_database_schema` is clean.
- moodle-cs `moodle-extra` standard: no errors or warnings. Grunt ESLint and stylelint pass.
- Browser runs (Chromium) of the full Study, Practice and Test flow on desktop and phone sizes on Moodle 4.5, and of the teacher pages. axe WCAG 2.1 AA scans of the learner pages, the Practice phrase card with a spoken-answer result, and the teacher pages report no violations.
