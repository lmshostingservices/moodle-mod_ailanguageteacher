# AI Language Teacher (mod_ailanguageteacher)

## Summary

A Moodle activity that teaches everyday spoken phrases on pictures of real-life moments, with study, speaking practice and a graded test.

## Description

AI Language Teacher is a Moodle activity that teaches everyday spoken phrases through pictures of real-life moments, such as greeting a visitor or buying a train ticket. Each phrase sits on the part of the picture where it would be said. Learners work through three stages:

1. **Study**: hear each phrase on the picture, see what it means in their own language, read when to use it, and try saying it.
2. **Practice**: drag each phrase to its place on the picture, then say it until it is mastered. Each spoken answer is checked for the words recognised (not pronunciation). Mastery means a set number of successful tries at or above the pass mark, optionally in a row; silence or speech that can't be made out doesn't count. A progressive hint button helps, and after a set number of tries learners may move on.
3. **Test**: a graded check with three stages: match (place each phrase), listen (hear a phrase and tap its place) and speak (say the phrase shown in the learner's language). The server marks the test, so the browser never receives the answer key.

Teachers build a lesson with a four-step wizard:

1. Choose the language taught and its regional variety.
2. Choose situations from a catalogue, or add their own.
3. Choose the learners' language, used for meanings, notes and cues.
4. Choose the CEFR level. For English, approximate IELTS bands are shown.

**Activation.** The whole plugin needs the site to be unlocked with LMS Labs, either with 50 credits or free when LMS Labs has a record of a Moodle Marketplace purchase. Do this in the AI Language Teacher settings: press "Check access", then "Unlock…".

**Set up the lesson.** Teachers follow nine steps, moved through with Back and Next only. Next opens when the step is done.

1. Language.
2. Situations.
3. Learners' language.
4. Level.
5. **Create the scenes**, in one of two ways. Both cost 5 LMS Labs credits per scene and are confirmed first.
   - "Let LMS Labs AI write it": a short lesson scene from your choices, which you check before it is added.
   - "Use an AI assistant": copy the prompt into ChatGPT or another assistant, paste the reply back in and preview it.
6. **Pictures:** upload a picture for each scene, or create one with LMS Labs AI (2 credits each, confirmed first) once a site administrator switches on *LMS Labs AI pictures*.
7. **Voices:** choose the activity's LMS Labs Chirp 3 HD voice and a second voice for people of the other gender, then "Create missing voices" (2 credits per phrase clip). With "Match each phrase's voice to who says it" on, a phrase that belongs to a man or a woman in the picture ("the male taxi driver") gets a matching voice; the teacher can choose it per phrase in the scene editor. Slow listening plays the same voice slowed down.
8. **Check the scenes:** place each phrase on its picture.
9. **Finish:** see what is ready, preview as a learner, and go back to the course.

"Set up the lesson" in the activity menu reopens the path at the first step that is not done yet.

Each picture shows one moment and holds at most two phrases, such as a greeting and its reply. A new moment, such as saying goodbye, gets its own picture, and learners move through a situation's pictures one after another. If an AI reply puts more phrases in one scene, the import splits them across extra scenes instead of dropping them. Picture descriptions are set in the country of the chosen variety: es-ES gives Spain and es-MX gives Mexico, so people, places and everyday details look local.

## Requirements

- Moodle 4.4 to 5.3. `$plugin->requires` is 2024042200 (Moodle 4.4) and `$plugin->supported` is `[404, 503]`.
- A PHP version supported by the Moodle release in use.
- A microphone and a current browser for learners who speak. Without one, learners can still study, match and listen.

Tested on disposable sites (see CHANGELOG for the exact builds): Moodle 4.4 and 4.5 on PHP 8.3; Moodle 5.0, 5.1, 5.2 and 5.3 (beta) on PHP 8.4; PostgreSQL 16 (5.3 on PostgreSQL 17), and PHPUnit on MariaDB 10.11 with Moodle 4.5. MySQL and SQL Server were not tested.

## Installation

1. Unzip the package so the plugin sits in `mod/ailanguageteacher` (Moodle 4.4 to 5.0) or `public/mod/ailanguageteacher` (Moodle 5.1 and later).
2. Visit *Site administration > Notifications* (or run `admin/cli/upgrade.php`) to install it.
3. There is no Google key to enter. Teachers with AI permission may explicitly create phrase MP3 audio (2 credits per clip) from exact live LMS Labs voice capabilities. Learner listening uses stored audio or the browser's own voice and never makes a paid synthesis request. Paid Speech-to-Text is unavailable: browser recognition or a listen-back self-check compares recognised words, not phonemes, pronunciation or accent.

## Configuration

*Site administration > Plugins > Activity modules > AI Language Teacher*

| Setting | Purpose |
| --- | --- |
| Browser speech recognition | Paid Speech-to-Text is unavailable; use the browser's built-in transcript or a listen-back self-check. Some browsers send audio to their own service, outside Moodle's control. |
| Speaking checks per minute | Rate limit per learner (default 20). |
| Standalone LMS Labs site ID and API key | Leave empty when LMS Labs Central Config (`local_aiconfig`) is installed: its complete credential pair is used automatically. The standalone pair is used only when Central Config does not have both. The key stays on the server and is sent only to lms-labs.com. |
| AI requests per teacher per hour | Local request limit; the dedicated service also enforces its own draft admission limit. |
| Default language taught, default learners' language, sounds, leaderboard | Defaults for new activities. |

Lesson drafting and teacher-requested phrase audio require a registered, entitled LMS Labs site and enough credits. A scene costs 5 credits (LMS Labs AI or the teacher's own AI assistant), charged on delivery; a completed phrase MP3 costs 2 credits and an AI scene picture 2 credits. The balance display is advisory. No paid requests are made by learners, no Speech-to-Text is offered, and ambiguous provider responses retain their existing idempotency key.

### Bring your own AI

With a Bring your own AI licence (a yearly LMS Labs subscription), AI Grader Central Config (`local_aiconfig`) can run this plugin's AI on the site's own AI instead of LMS Labs credits: the Moodle AI subsystem or the site's own provider keys, chosen separately for text, images, voice and vision on its *Bring your own AI* page.

| Work | Runs on | What happens |
| --- | --- | --- |
| Scene drafts | Text | The LMS Labs lesson-draft logic (its instruction, response schema and checks of the answer) runs inside Moodle and calls the site's own AI. |
| Scenes from the teacher's own AI assistant | Text | Created without asking LMS Labs. No credits. |
| Scene pictures | Images (and vision) | The LMS Labs picture instruction, cut to 1600 × 1000. When vision also runs on the site's own AI, the phrase targets are found on the finished picture; otherwise the teacher checks the placement guesses. AI pictures still need *LMS Labs AI pictures* switched on. |
| Phrase voices | Voice | Every Chirp 3 HD voice is offered for every language taught. A Google voice key uses the same voice; an OpenAI key uses the closest OpenAI voice. Slow voices play at 0.8×. |

Work on the site's own AI costs no LMS Labs credits, needs no LMS Labs site ID or key, and the licence also unlocks the plugin. Teachers see the same screens, with "your own AI" in place of credit prices. Everything else stays on LMS Labs credits as before.

Per-activity settings include the spoken-answer pass mark, the number of successful attempts needed and whether they must be in a row, the tries before learners may move on, sequential unlocking of stages, the Test's listening and speaking stages, grade, grading method, maximum attempts, time limit, label shuffling, sounds, leaderboard, and three completion rules: finish Study, master every phrase, finish the Test.

## Capabilities

| Capability | Default roles | Allows |
| --- | --- | --- |
| `mod/ailanguageteacher:addinstance` | editing teacher, manager | Add the activity to a course |
| `mod/ailanguageteacher:view` | guest, student, teacher, editing teacher, manager | Open the activity |
| `mod/ailanguageteacher:attempt` | student | Study, practise and take the Test, with progress saved |
| `mod/ailanguageteacher:manage` | editing teacher, manager | Build the lesson and edit scenes, phrases, pictures and recordings |
| `mod/ailanguageteacher:useai` | editing teacher, manager | Request a short lesson draft or explicitly create phrase audio |
| `mod/ailanguageteacher:viewreports` | teacher, editing teacher, manager | See the learners, phrases and attempts reports |

## External services

All browser actions go through Moodle external functions called with `core/ajax`, which check the session key, context and capability:

`start_attempt`, `submit_scene`, `practice_event`, `assess_speech`, `get_audio`, `finish_attempt`, `record_study`, `reset_progress`, `save_scene`, `save_phrase_audio`, `delete_phrase_audio`, `generate_lesson`, `import_lesson`, `voice_choices`, `create_audio`, `generate_image` (each prefixed `mod_ailanguageteacher_`).

`generate_image` remains explicitly unavailable because there is no approved image route or tariff for this plugin.

## Privacy and data handling

The plugin stores, per learner and activity:

- attempts, with stage results and grades;
- responses to Test items;
- progress for each phrase (unseen, studied, matched, mastered or needs practice);
- spoken-answer checks (the words recognised and how closely they matched; recordings are not kept);
- the AI request log for teachers.

Teacher recordings of phrases, scene pictures and explicitly created phrase audio are stored as Moodle files. The Privacy API provider exports and deletes user data and reports the grades subsystem link.

Data sent outside Moodle:

- **LMS Labs speech service** (Google Cloud): a teacher's explicit audio request (2 credits) sends the phrase text, exact locale, selected live voice and speed server-to-server. No learner recording is sent. Moodle caches the completed MP3; the LMS Labs speech ledger retains no text or audio.
- **Browser speech recognition** (when enabled). Speech recognition runs in the learner's browser. Depending on the browser, audio may go to the browser vendor's own service. This is a browser feature, not a service the plugin calls or meters.
- **LMS Labs.** A teacher's explicit lesson request (5 credits per scene) sends a short brief, exact target locale, level and topic. The validated draft and outbound brief remain temporarily in Moodle for 24 hours; saved scenes and phrases are ordinary Moodle course content. The site ID and API key remain PHP-only. Provider retention and deployment policies must be verified separately.

## Backup and restore

Activity settings, situations, scenes, phrases, pictures and teacher recordings are backed up and restored, as are learner attempts, responses, progress and spoken-answer checks when user data is included. Attempt token maps are remapped on restore. Duplicating an activity is supported.

## Grades and completion

The Test is graded out of the activity's maximum grade using the chosen method (highest, average, first or last attempt). The three custom completion rules are finish Study, master every phrase, and finish the Test.

## Source and issues

A public source repository and issue tracker have not been published yet.

## Licence

GNU GPL v3 or later. See `LICENSE`.

Copyright 2026 LMS Hosting Services.
