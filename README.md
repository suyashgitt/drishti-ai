# Drishti AI | Round 2 prototype
Open Drishti.html in Chrome or Edge to use the bundled binary-tree practice exercise offline. Tab to Left child and press Enter, then activate Right child. Select Hear path from root. Switch languages with the Language control. Native controls support keyboard and screen-reader navigation. Selecting Telugu enables read-aloud unless explicitly muted. The standalone page embeds Telugu audio generated with Google Translate TTS. The sample uses complete Telugu sentences for node and path descriptions. English also uses embedded Google Translate TTS recordings, including complete sentences for each sample node, path and unavailable move. Both languages include numeric labels 0–20 and read larger unsigned integers digit by digit. Other labels need a matching device voice. Repeat node and Hear path explicitly start playback. Use Audio speed to slow a prompt or replay it at normal speed. A live text region remains available. Simultaneous read-aloud and screen reader speech may overlap.

## Instructor
Use the Instructor tab. Review or edit the sample tree, or generate a new draft from a PNG/JPEG using the local server. After selecting a new diagram, generate its draft or choose Start blank transcription for manual entry. Upload alone does not contact a provider. Generate sends the image to OpenAI. Compare the draft with the worksheet, correct labels or edges, confirm review, and select Use reviewed lesson. Under Lesson files, download the reviewed JSON before closing the page. Share it with the standalone HTML. The learner can reopen both offline. The page starts with the sample on each launch.

## Enable multimodal extraction
Install Python 3.10 or later. Open a terminal in the extracted project folder, set OPENAI_API_KEY in that terminal's environment, run python server.py and open http://127.0.0.1:8765. The server uses the standard library. An OpenAI API account with access and billing is required. DRISHTI_MODEL optionally overrides gpt-4o-mini with a compatible image-capable Chat Completions model supporting JSON output. Keep the key on the server. This is a single-instructor localhost prototype. Only upload diagrams you can share with the provider. No analytics or learner accounts. Interpreter requests time out after 60 seconds.

## Pilot before the competition demo
The included worksheet.png is an original sample. Get permission to use actual course diagrams. Invite blind or low-vision learners voluntarily. Ask their preferred language, device, screen reader and whether they want speech hints. Rehearse once with an unrelated diagram.
1. Prepare two comparably sized real trees and written descriptions in each participant's preferred language. Ask a Telugu speaker to review terminology.
2. Give one path-finding task with the description and another with Drishti. Alternate condition order and which tree is used for each condition across participants. Avoid cueing the route.
3. Record anonymous task ID, condition, order, correct path, time, assistance and the learner's own feedback with permission. Distinguish accessibility barriers from wrong answers. Offer breaks and withdrawal.
4. Report actual counts and individual observations with sample size. For extraction, compare raw generated labels and left/right edges with an instructor key before edits. Record failed images and review time.
5. Record the demo after checking live extraction and actual screen-reader output. Show an instructor verifying edges, a learner independently navigating, the Telugu interaction, and an offline reload of an exported lesson. Show pilot results only after collecting them.

## Repeat the checks
Run python tests/test_tree.py from this folder. For browser tests, install Python Playwright and its Chromium browser, then run python tests/browser_checks.py. To use an existing Chromium binary, set DRISHTI_TEST_CHROMIUM to its executable path. The browser test uses a local server, a controlled extraction response and the real offline HTML. It makes no live AI requests. Synthetic Telugu narration needs a native-speaker listening check and assisted-technology trials on the target devices.

## Release audit
From the project folder run `python -m unittest discover -s tests`, then `python tests/browser_checks.py` and `python tests/offline_checks.py` with Playwright Chromium installed. These checks cover validated trees, controlled provider responses and timeouts, teacher review, invalid imports, offline sharing, recordings in both languages, a 63-node tree, and rapid file selection. The original sample retains its practice prompt and narration after export and import. Custom lessons with nonnumeric labels may require an installed speech voice or a screen reader.

Real-model transcription accuracy on permitted course diagrams and a blind or low-vision learner's independent use of the app are still to be measured. Firefox navigation, editing and decoding both path recordings were checked. Its actual sound output needs a device check.

## Try the path and depth exercise

For the full project, including tests and pilot materials, extract Drishti-Round2.zip. Open Drishti.html, navigate left and then right, and check your depth answer. Instructor mode lets you select a uniquely labelled practice target, or choose Explore only. The selected target travels with the reviewed JSON. Feedback is available in English and Telugu as a live text announcement. Spoken feedback for new sentences depends on a matching device voice. The original bilingual node and path recordings remain embedded.

The pilot folder contains two original course-aligned lessons, equivalent English and Telugu text conditions, a facilitator procedure and answer keys. No personal data are collected by the app.

## Textbook demonstration for reviewers

Open Drishti.html → Instructor → Open saved AI draft for review. Compare the draft with Pat Morin’s *Open Data Structures*, Figure 6.5, confirm review, then use the lesson. Switch to Telugu and try finding node 6 and its depth. The complete archive includes the attributed source figure, JSON and a repeatable keyboard access check in the course folder. The saved example runs offline. Live draft generation on a new image requires the instructor server and an API credential.
