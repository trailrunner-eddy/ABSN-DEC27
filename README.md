# ABSN Study Hub

Interactive study guides for the 16-month PLU Accelerated BSN program. Pick a course, then an exam.

- `index.html` – program homepage (semesters → courses → exams)
- `js/program.js` – the list of semesters, courses, and exams. Edit this to add new ones.
- `<course>/<exam>/` – one self-contained study guide per exam (e.g. `nura340/exam2/`)

Everything is plain HTML/CSS/JS, so it also works offline by opening `index.html`.

## Question bank format

Each exam guide's practice questions live in `window.QUESTIONS` (listed under `bank:` in `js/program.js` so they also join NCLEX Prep). Every question needs:

- `type`: `"mc"` (one best answer, `answer` is an index) or `"sata"` (select all that apply, `answer` is a list of indexes). Health Assessment, Patho, and Pharm use only these two, per the instructors' study guides. If a guide doesn't name its formats, default to NCLEX-style items: Patho Final (`nura340/final/`) follows the instructor's 340 Final Exam Study Guide formats: `mc`, `sata`, `selectn`, drop-down rationale (a `cloze` with `fmt: "dyad"` or `"triad"`, shown as "Drop-down rationale"), and drop-down cloze. The guide doesn't list matrix grids, so the old matrix items became one-blank-per-row cloze (put `\n` in a cloze stem for a line break). Exam-depth scenario items in `js/practice-deep.js` carry `deep: true` and get their own filter. The guide itself (blueprint, formats, critical-thinking questions, every Applying Foundational Concepts question answered) lives in `js/guide.js` and renders at `#guide`. Its endocrine unit (pancreas, thyroid, pituitary & adrenal) and achalasia load after the GI files in `js/data-endo.js`, `js/practice-endo.js`, and `js/pages-endo.js` (section overviews, plain language, diagrams, picture-quiz figures), so saved progress keeps its place. Hematology & neoplasia (RBCs and anemias, sickle cell, platelets, WBC cancers, neoplasia) loads after that in `js/data-heme.js`, `js/practice-heme.js`, and `js/pages-heme.js`. Neuro (structure and function, ICP and cerebral perfusion, Parkinson's, MS, ALS, meningitis, encephalitis, TIA and stroke, aneurysm, TBI, SCI, seizures, autonomic dysfunction) loads last in `js/data-neuro.js`, `js/practice-neuro.js` (after `js/practice-deep.js`), and `js/pages-neuro.js`. Nutrition (`nutrition/exam/`) is the 70-question ATI Nutrition CMS, so its ATI-style set (`js/practice-ati.js`, `ati: true`) uses ATI's formats: `mc`, `sata`, `fill` (fill-in-the-blank calculation: numeric `answer`, `unit`, optional `tol` for rounding) and `order` (ordered response: list `options` in the correct order; the app shuffles them). Both new formats also work in NCLEX Prep.
- `diff`: `"easy"` (recall a fact), `"medium"` (apply it to a client), or `"hard"` (multi-step or technical reasoning).
- `why`: a rationale that explains the correct answer, and why tempting distractors are wrong.
- `sys`, `stem`, `options` as before.
- `guide: true` (Pharm) marks questions from the instructor-based study guide, shown in the guide's "Study guide set".
- Pharm Exam 2 extra banks load after `practice.js` so saved progress keeps its place: `practice-added.js` (`added: true`, drugs the instructor guide skipped) and `practice-more.js` (`more: true`, 50 more questions from the instructor's Exam 2 Takeaways, the quiz's "New 50" set), then `practice-hard.js` (`hard50: true`, 50 hard questions built on the Pharm Exam 2 Study Guide, the quiz's "Hard 50" set). Add new questions in a new file at the end, not in the middle. Nutrition works the same way: `js/ati.js` (ATI CMS page data, extra topics and flashcards) and `js/practice-ati.js` load after `practice.js`.

- Lab results show their normal range right after the value, the way the NCLEX does: `K⁺ 6.4 mEq/L (normal 3.5–5.0)`. This applies to stems, options, rationales, triage cards, and findings cards. Use the wording from `js/labs.js` (the site's one list of reference ranges, NCLEX/ATI values plus course-taught ones), and run `node tools/check-labs.js` after adding questions: it lists any lab result missing its range or using a different one. Thresholds and criteria (`glucose <70`) don't need a range. Every page also loads `js/labs.js`, which keeps each range on one line on phones; new pages need `<script src="…/js/labs.js"></script>` after `glossary.js`.

In every practice set, ← Previous reopens questions you already answered with your picks, the correct answer, and the rationale, so you can review mid-set without finishing it. NCLEX Prep allows this in Tutor mode; Exam mode stays forward-only like the real NCLEX.

## Nursing Fundamentals Final (ATI RN Fundamentals)

`nura320/final/` uses the Nutrition engine. Its blueprint (`window.ATI.blueprint` in `js/ati.js`) is the item count per sub-scale from the 60-item ATI RN Fundamentals practice assessment, and the 60-question practice exam deals that many questions from each section. The ATI page maps every topic that assessment covered to topics on the site, evenly, with no personal scores. Every question is ATI-style (`ati: true`), in three files that load in order: `js/questions.js` (Management of Care, Safety, Health Promotion, Psychosocial), `js/questions-2.js` (Basic Care, Pharm, Risk Reduction, Physiological Adaptation), and `js/questions-cj.js` (Clinical Judgment case items). Add new questions at the end of the last file.

Two formats are new here, and both work in NCLEX Prep:

- `case`: a list of chart tabs, `[["Nurses' Notes", "text"], ["Vital Signs", "text"], ...]`, shown above the stem of any question type, like ATI's Next Gen case items. Use `\n` for line breaks in a tab.
- `type: "highlight"`: `options` are phrases from the chart in reading order (not shuffled), `answer` is a list of indexes, and it's scored with partial credit like `sata`.

The engine doesn't shuffle multiple-choice options, so spread the correct answers evenly across positions.

## Health Assessment Final (cumulative)

`nura330/final/` is cumulative, so its page loads the Exam 1 guide, then the Exam 2 guide, then the Final's own files. `js/stash.js` saves each guide's globals after it loads, and `js/merge.js` joins them (Exam 1, Exam 2, Final, always in that order, so saved progress keeps its place) before `../shared/app.js` starts. The Final's own files (`js/data.js`, `js/practice.js`, ...) hold only the new content: Mod 9 GI, Mod 10 neuro, Mod 11 musculoskeletal, and the “New for the final” cumulative questions. Only those two files are its NCLEX Prep bank, so Exam 1 and 2 questions aren't counted twice. `GUIDE.blueprint` gives the final's questions per system; the quiz page uses it for a 50-question mock final. Add new items at the END of the Final's lists.

`nura330/final/study-guide.html` (and its PDF, `nura330/lecture-guides/final-exam-study-guide.pdf`) is the color-coded final study guide: every row is tagged by source (on both the review PowerPoint and the written guide, PowerPoint only, written guide only, or lecture detail).

Lecture guide PDFs we write (never instructor files) live in `<course>/lecture-guides/` and are listed under `lectureGuides` in `js/program.js` with a `web:` file name, which makes them downloadable from the course page.

## Practice exams & review (per course)

A course's `practice:` list in `js/program.js` (same fields as an exam, plus `kind: "practice"` or `"review"`) shows under "Practice exams & review" on the course page. Once an exam study guide is posted, each exam gets 3 non-overlapping practice exams built on it, each ending with scores by section and topic and what to study next. Section and topic labels stay hidden until a question is answered.

- `nura340/final/practice-exams.html`: Patho Final, 3 × 50 questions on the 340 Final blueprint
- `nura340/final/group-exam.html`: Patho Final Practice Exam 4 for study groups (up to 6 people, one shared screen, per-person scores and feedback)
- `nura340/final/nightly-review.html`: every 340 Final study guide question answered, with a self-test mode
- `nura350/final/practice-exams.html`: Pharm Final, 3 practice exams plus drug cards and a suffix chart
- `nura320/final/practice-exams.html`: Nursing Fundamentals Final (ATI RN Fundamentals), 2 × 60 questions dealt by the Form B blueprint in `window.ATI.blueprint`, no overlap with each other or with the study lab's bank. Uses ATI formats (`mc`, `sata`, `ord`, `fill`, `sn`, `hl`, `cz`) and case items whose `cs` names a chart in `window.CASES`. Results link weak topics back to the study lab's topic pages
- `nura330/final/practice-exams.html`: Health Assessment Final, 2 × 50 questions (MC and SATA only, per the instructor's guide) weighted like the Mods 1–11 blueprint, mostly easy and medium. Results by module (sections) and topic, with Mods 1–7 vs. Mods 8–11 tracked across exams

Each is one self-contained page (its own questions, glossary, and lab ranges) with a small nav bar back to the hub and its course's other pages. Progress saves in the browser under its own key (`pathoFinalExams.v1`, `pathoFinalGroupExam4.v1`, `pf-done`, `pharmFinalExams.v1`, `haFinalExams.v1`, `fundFinalExams.v1`).

## Name decoder (Pharm)

`nura350/exam2/js/stems.js` lists drug-name stems (like `-olol` = beta blocker) with the exam drugs that match each one, plus `NO_STEM` for exam drugs whose names don't follow a stem. It powers the Study Guide's "Name decoder" page, the stem pill on each guide drug, and the Name Game's suffix mode. For a new pharm exam, copy the file and point `drugs` at that exam's drug ids.

## Medical term definitions (whole site)

`js/glossary.js` is loaded on every page. It finds medical terms in the page text (like *myopathy*, *orthopnea*, *BPH*), underlines the first mention in each paragraph or box with a dotted line, and shows a short definition on hover (computer) or tap (phone). Answer choices, buttons, links, and flashcards are left alone so a definition never gives away an answer. To add a term, add a `["term|other spelling", "Definition."]` line to `GLOSSARY` in that file; plurals match automatically, and names in ALL CAPS only match in capitals. New pages need `<script src="…/js/glossary.js"></script>` after their other scripts.

## Flashcards

Each guide's flashcards cover its exam study guide topic by topic (the instructor's guide where there is one: Health Assessment Exams 1–2, Patho Exam 2, Pharm Exam 2; the Nutrition study guide for Nutrition). Patho Final's deck follows its lecture guides and the instructor's Final guide topics. Saved "known" marks are stored by card position, so add new cards at the end of `window.FLASHCARDS` rather than in the middle. Pharm Exam 2 builds its deck in `js/app.js`: one card per study-guide takeaway (tagged "📋 Study guide"), one per name ending in `stems.js`, plus class/use, brand, and key-point cards for every drug.

## Reading guides

Read-through references built from assigned readings (not exam guides) are listed under `readings:` for a course in `js/program.js` and show under "Reading guides" on the course page. `nura340/mod9-gi/` is the Patho Mod 9 GI reading guide, built from the Word doc *N340 Module 9 GI Study Guide* with `tools/docx-reader.py` (run instructions at the top of that file). It has a contents sidebar, search, read marks, page-by-page navigation, glossary definitions, and normal ranges next to labs in each Diagnostic Criteria and Manifestations section.

## Lecture guides (PDF)

Each course can list downloadable lecture guides under `lectureGuides` in `js/program.js` (see the comment at the top of that file). Only our generated guides go in the site, never instructor material. They live in `<course>/lecture-guides/`: Health Assessment in `nura330/`, Patho in `nura340/`, Pharm in `nura350/` (`exam2-*.pdf` and `final-*.pdf`). Pharm guides follow the Pharm drug-card fields (MOA with a "Simply put" line, therapeutic use, side and adverse effects, contraindications, nursing priorities, client teaching), add a drug name clue chart and key terms, and tag anything not from the lecture: DRUG TABLE (from the course's Engage medication table), ADDED, CLARIFIED, CORRECTED.
