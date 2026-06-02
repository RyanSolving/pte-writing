# PTE Writing Self-Improvement App Blueprint

## 1. Product Vision

Build a compact, mobile-friendly PTE Writing training app for busy learners who need fast daily improvement in grammar control, sentence accuracy, paragraph logic, and PTE task performance.

The app is not a simple essay checker. It is an adaptive writing trainer that turns each student's repeated mistakes into short, personalized practice.

## 2. Core Problem

Many PTE learners score lower in Writing because they cannot consistently control:

- articles: a, an, the, no article
- singular and plural nouns
- subject-verb agreement
- verb forms and tense
- prepositions
- word forms and vocabulary choice
- limited academic vocabulary range
- weak collocations and phrase control
- spelling and punctuation
- sentence boundaries
- paragraph logic
- PTE task format under time pressure

Students often practise full essays too early. They repeat the same grammar errors, receive vague scores, and do not know what to fix next.

## 3. Product Positioning

Student-facing claim:

> Build the grammar control, sentence accuracy, and PTE task discipline needed for a high Writing score.

Avoid claims such as:

- Guaranteed Writing 85+
- Guaranteed Writing 90
- Bypass PTE Writing

More accurate promise:

> The app improves the conditions needed for a high PTE Writing score by identifying repeated writing errors, turning them into personalized rewrite practice, and helping accuracy become automatic across PTE Writing-related tasks.

## 4. Learning Model

The app uses Adaptive Error-Based Writing Training.

Product-friendly name:

> Smart Error Loop

Core learning principles:

- retrieval practice: students produce answers, not only read rules
- spaced repetition: weak patterns return over time
- error-based feedback: mistakes are tagged, explained, corrected, and reused
- interleaving: old and new grammar patterns are mixed after basics are learned
- forced revision: students must rewrite corrected language

## 5. Smart Error Loop

Every meaningful activity follows this loop:

1. Student attempts a sentence, paragraph, or PTE task.
2. App detects and classifies mistakes.
3. App gives short rule-based feedback.
4. Student rewrites the answer correctly.
5. App saves the mistake pattern.
6. App schedules spaced review.
7. App mixes old and new errors in later practice.
8. Student progresses from sentence control to paragraph and PTE task accuracy.

Compact student-facing version:

1. Try it.
2. See your mistake.
3. Rewrite it correctly.
4. Practise it again later.

## 6. Error Tags

The app should use stable correction tags:

| Code | Meaning |
| --- | --- |
| ART | Article error |
| S/P | Singular/plural error |
| SVA | Subject-verb agreement |
| VF | Verb form |
| T | Tense error |
| PREP | Preposition error |
| WF | Word form error |
| VOC | Weak vocabulary range |
| COL | Collocation error |
| WW | Wrong word |
| SP | Spelling error |
| PUNC | Punctuation error |
| FRAG | Sentence fragment |
| RO | Run-on sentence |
| COH | Coherence issue |
| TASK | Task response issue |

Example:

Student writes:

```text
Many student use technology.
```

Feedback:

```text
Error type: S/P
Correct sentence: Many students use technology.
Rule: many + plural noun
Required rewrite: Many students use technology.
Review: tomorrow, then later inside a paragraph
```

## 7. PTE Writing Score Coverage

The app should train all PTE tasks that can affect Writing performance:

| Task | Writing Skill Risk |
| --- | --- |
| Summarize Written Text | one-sentence grammar, paraphrasing, word count |
| Write Essay | paragraph structure, grammar, vocabulary range, collocation, coherence |
| Summarize Spoken Text | notes, sentence control, spelling |
| Write From Dictation | spelling, word order, articles, plural endings |
| Reading & Writing Fill in the Blanks | grammar, collocation, word choice |
| Listening Fill in the Blanks | spelling and word recognition |

MVP should focus first on the highest-impact writing habits:

- grammar micro-drills
- vocabulary builder
- sentence builder
- paragraph builder
- Summarize Written Text
- Write Essay
- mistake notebook
- spaced review queue

Later versions should add full integrated-task coverage:

- Write From Dictation
- Summarize Spoken Text
- Reading & Writing Fill in the Blanks
- Listening Fill in the Blanks

This keeps the first version focused while still preserving a clear path to full PTE Writing score coverage.

## 8. Difficulty Ladder

Students should not start with full essays only. The app should move them through a controlled ladder:

1. Choose the correct sentence.
2. Correct one grammar error.
3. Correct multiple grammar errors.
4. Write an original sentence.
5. Build a paragraph.
6. Reuse target vocabulary in a paragraph.
7. Complete a PTE task.
8. Complete a timed PTE-style task.

Promotion rule:

- if a student repeatedly fails a pattern, move them down to simpler drills
- if a student corrects a pattern several times, move it into paragraph or task practice

## 9. Busy Student Flow

The app should be designed around short daily sessions.

Core system:

```text
5 minutes: Quick Fix
10 minutes: Smart Review
20 minutes: Night Practice
```

Daily routing rule:

- if the student has 5 minutes, send them to Quick Fix
- if the student has 10 minutes, send them to Smart Review
- if the student has 20 minutes, send them to Night Practice
- if the student is new, start with a short diagnostic before normal practice
- if the student has overdue mistakes, prioritize review before new content
- every session should end with at least one correct rewrite

### 9.1 Quick Fix

Best for commute or short breaks.

Goal:

- keep weak grammar active
- fix small errors quickly
- require one rewrite

Typical session:

```text
Fix 5 sentences
Review 3 old mistakes
Rewrite 1 weak sentence
```

Best categories:

- articles
- plurals
- verb forms
- spelling
- prepositions
- word forms
- academic vocabulary
- collocations

### 9.2 Smart Review

Best for daytime breaks.

Goal:

- revisit saved mistakes
- mix old and new patterns
- build automatic accuracy

Review queue example:

```text
Articles: 3 items
Plural nouns: 4 items
Verb forms: 2 items
Paragraph link: 1 item
```

Simple status labels:

- Weak
- Improving
- Stable
- Ready for paragraph

### 9.3 Night Practice

Best for short study time at home.

Goal:

- apply grammar control to real PTE writing
- practise rewrite-based improvement

Typical 20-minute session:

```text
2 min: review top mistake
8 min: write paragraph or SWT
5 min: receive feedback
5 min: rewrite improved version
```

Night task options:

- write 1 body paragraph
- complete 1 SWT
- write 1 essay plan and introduction
- upgrade 5 weak vocabulary choices
- do 10 WFD-style sentence reconstructions
- rewrite yesterday's weakest answer

## 10. Main App Screens

Keep navigation compact. The student should mainly see four areas:

```text
Today
Practice
Mistakes
Progress
```

Detailed modules should appear inside these areas instead of competing as separate main tabs.

Recommended mapping:

| Main Area | Includes |
| --- | --- |
| Today | Quick Fix, Smart Review, Night Practice |
| Practice | Grammar, vocabulary, sentence, paragraph, SWT, essay |
| Mistakes | Mistake notebook, rewrite history, review queue |
| Progress | error trends, vocabulary growth, task readiness |

### 10.1 Dashboard

Purpose:

- tell the student exactly what to do next
- show current weakness and progress

Content:

```text
Today's Plan
5 min Quick Fix
10 min Smart Review
20 min Night Practice

Main weakness today:
Articles + plural nouns

Next best task:
Fix 5 plural errors
```

Primary button:

```text
Start Today's Practice
```

### 10.2 Diagnostic Test

Purpose:

- identify starting weaknesses
- create first practice plan

Diagnostic items:

- 5 grammar correction questions
- 1 sentence writing task
- 1 paragraph writing task
- 1 SWT task
- 1 mini essay planning task

Busy-student onboarding:

- start with a 7-minute quick diagnostic
- avoid asking for a full essay on day one
- create the first daily plan immediately after the quick diagnostic
- offer a fuller diagnostic only after the student completes several short sessions

Output:

```text
Top weaknesses:
1. Singular/plural nouns
2. Articles
3. Verb forms
4. Paragraph coherence
```

### 10.3 Grammar Micro-Drills

Purpose:

- repair small grammar patterns before full writing

Categories:

- articles
- singular/plural
- subject-verb agreement
- verb forms
- tense
- prepositions
- word forms
- spelling
- punctuation
- fragments
- run-on sentences

Drill types:

- choose correct sentence
- correct one error
- correct multiple errors
- rewrite sentence
- write original sentence from prompt

### 10.4 Vocabulary Builder

Purpose:

- expand PTE-safe academic vocabulary
- train correct word forms and collocations
- help students reuse better vocabulary in sentences, paragraphs, SWT, and essays

The vocabulary builder should avoid rare or risky words. It should focus on words students can use accurately under exam pressure.

Vocabulary training lanes:

- word families
- academic collocations
- topic vocabulary
- paraphrase pairs
- weak-to-strong replacements
- common wrong word corrections

Future vocabulary lanes:

- custom vocabulary lists added by the learner
- teacher or coach vocabulary lists
- bulk imported vocabulary from CSV or spreadsheet

Core word family examples:

| Base Idea | Word Family |
| --- | --- |
| improve | improve, improvement, improved |
| develop | develop, development, developed |
| benefit | benefit, beneficial |
| educate | education, educational, educated |
| succeed | success, successful, succeed |
| solve | solve, solution |
| affect | affect, effect, effective |
| convenience | convenience, convenient |

PTE-safe vocabulary examples:

```text
improve
reduce
increase
support
provide
develop
solve
encourage
create
affect
benefit
opportunity
challenge
solution
impact
society
individuals
communities
```

Custom vocabulary input:

- students can add their own words, phrases, and collocations later
- each item should support an optional meaning, example sentence, topic, and native-language note
- custom vocabulary should enter the same Smart Error Loop as built-in vocabulary
- the app should require students to use custom vocabulary in original sentences, not only review definitions

Custom vocabulary fields:

| Field | Purpose |
| --- | --- |
| Word or phrase | Target vocabulary item |
| Type | Word, phrase, collocation, paraphrase, idiom-like expression |
| Topic | Education, technology, environment, health, work, society, other |
| Meaning | Short student-friendly definition |
| Example | Safe PTE-style example sentence |
| Word family | Related forms, if useful |
| Status | New, learning, stable, needs review |

High-value collocations:

```text
positive impact
negative effect
serious problem
practical solution
educational opportunities
public services
social development
economic growth
environmental protection
access to education
quality of life
communication skills
critical thinking
modern society
```

Weak-to-strong replacement examples:

| Weak Phrase | Better PTE-Safe Phrase |
| --- | --- |
| very good | beneficial / effective |
| very bad | harmful / problematic |
| many problems | several challenges |
| help people | support individuals |
| make better | improve |
| give chance | provide opportunities |
| big effect | significant impact |

Vocabulary practice flow:

1. Student sees a weak sentence.
2. App highlights weak or wrong vocabulary.
3. Student chooses a safer replacement.
4. Student rewrites the sentence.
5. App asks the student to reuse the word in a new sentence later.

Example:

```text
Weak:
Technology gives many convenient to students.

Feedback:
WF: convenient -> convenience
VOC: gives many convenience -> provides convenience

Rewrite:
Technology provides convenience for students.

Later reuse:
Write one sentence using "provides convenience".
```

Custom list practice flow:

1. Student adds or imports vocabulary.
2. App checks whether the item is suitable for PTE academic writing.
3. App asks the student to write one sentence using it.
4. App checks grammar, word form, and collocation.
5. Correct usage is scheduled for later paragraph or essay practice.
6. Risky, unnatural, or informal vocabulary is marked as "Use carefully" or "Avoid for PTE".

Future custom list screen:

- add single word or phrase
- import list
- group by topic
- review suitability for PTE
- practise in sentences
- move stable vocabulary into paragraph and essay tasks

### 10.5 Sentence Builder

Purpose:

- help students create safe academic sentences

Patterns:

```text
Cause:
[Issue] can lead to [result] because [reason].

Benefit:
One major benefit of [topic] is that it helps [group] to [outcome].

Contrast:
Although [opposite idea], [main idea] is more important because [reason].

Example:
For example, [specific case] shows that [main point].
```

Vocabulary reuse rule:

- every sentence drill should sometimes require one target word or collocation
- students should not only learn vocabulary; they must use it in original sentences

### 10.6 Paragraph Builder

Purpose:

- move from sentence accuracy to paragraph control

Framework:

```text
Topic sentence
Explanation
Example
Link back to question
```

The app should label each sentence:

```text
Sentence 1: Topic sentence
Sentence 2: Explanation
Sentence 3: Example
Sentence 4: Link
```

Feedback should flag:

- missing topic sentence
- weak explanation
- no specific example
- unclear link to question
- repeated grammar errors
- weak or repeated vocabulary
- incorrect collocations

Vocabulary support:

- suggest 2-3 safe academic words for each topic
- require students to reuse at least one target phrase naturally
- flag overused words such as good, bad, many, thing, problem, and help

### 10.7 SWT Trainer

Purpose:

- train one-sentence summary control
- train compact paraphrasing

Target:

- one sentence only
- 35-55 words preferred
- main idea included
- one or two supporting ideas
- no personal opinion
- clean grammar
- accurate paraphrasing
- no risky synonym changes that distort meaning

Safe pattern:

```text
The passage discusses [topic], explaining that [main idea], while also highlighting [supporting idea], which suggests that [result].
```

Vocabulary support:

- highlight repeated words
- suggest safer academic alternatives
- train paraphrasing without changing the meaning

### 10.8 Essay Builder

Purpose:

- help students build essays from paragraph logic, not memorized full templates
- help students use clear, topic-appropriate academic vocabulary

Target:

- 200-300 words
- 220-260 preferred
- 4 paragraphs
- clear opinion
- 2 developed reasons
- examples included
- grammar checked
- suitable vocabulary range
- natural collocations

Structure:

```text
Introduction: paraphrase topic + opinion
Body 1: reason + explanation + example + link
Body 2: second reason + explanation + example + link
Conclusion: opinion + summary
```

Essay vocabulary support:

- topic word bank before writing
- weak word replacement after writing
- repeated word alerts
- collocation feedback
- word family correction

Example topic word bank for education:

```text
access to education
learning opportunities
academic performance
critical thinking
educational resources
student engagement
flexible learning
```

### 10.9 Mistake Notebook

Purpose:

- store recurring mistakes and corrections

Each saved item should include:

- original student answer
- corrected answer
- error tag
- short rule
- rewrite history
- next review date
- task source
- target vocabulary or collocation, if relevant

### 10.10 Spaced Review Queue

Purpose:

- make repeated mistakes return until stable
- make useful vocabulary return until it is used correctly

Basic scheduling:

```text
First mistake: review tomorrow
Repeated mistake: review again in 2 days
Still wrong: return to sentence drill
Correct 3 times: move into paragraph practice
Correct in paragraph: move into PTE task practice
```

Vocabulary scheduling:

```text
New word: use in one sentence
Correct once: review tomorrow
Correct twice: use inside a paragraph
Correct in paragraph: use inside essay or SWT
Wrong form/collocation: return to vocabulary drill
```

### 10.11 Progress Tracker

Purpose:

- show improvement by error type, not only total score

Metrics:

- article accuracy
- plural accuracy
- subject-verb accuracy
- spelling accuracy
- vocabulary range
- collocation accuracy
- word form accuracy
- sentence completeness
- paragraph readiness
- SWT readiness
- essay readiness
- rewrite completion rate
- streaks and weekly practice time

## 11. MVP Scope

Build first:

1. Dashboard
2. Diagnostic test
3. Error tagging system
4. Grammar micro-drills
5. Vocabulary builder
6. Required rewrite flow
7. Mistake notebook
8. Spaced review queue
9. Sentence builder
10. Paragraph builder
11. SWT trainer
12. Essay builder
13. Progress by error type

MVP flow order:

1. Student completes quick diagnostic.
2. App creates the first daily plan.
3. Student completes Quick Fix.
4. Every mistake requires a rewrite.
5. Mistakes are saved into the review queue.
6. Stable sentence patterns move into paragraph practice.
7. Stable paragraph patterns move into SWT or essay practice.
8. Progress updates by error type and task readiness.

Delay until later:

- custom vocabulary list input
- teacher-provided vocabulary lists
- bulk vocabulary import from CSV or spreadsheet
- full mock test mode
- teacher dashboard
- audio SST
- audio WFD
- listening fill-in-the-blanks
- reading and writing fill-in-the-blanks
- account subscriptions
- exportable reports

## 12. Weekly Learning Plan

Default plan for busy students:

| Day | Focus |
| --- | --- |
| Monday | Articles + sentence builder |
| Tuesday | Plural nouns + paragraph builder |
| Wednesday | Verb forms + SWT |
| Thursday | Prepositions + WFD-style reconstruction |
| Friday | Vocabulary upgrade + essay introduction |
| Saturday | Full paragraph + essay body |
| Sunday | Mini review + mistake notebook cleanup |

## 13. UX Principles

The app should feel light, direct, and habit-friendly.

Rules:

- never make students decide what to do next
- always show one recommended task
- keep explanations short
- require rewriting after feedback
- show progress by weakness
- make sessions completable in 5, 10, or 20 minutes
- avoid long theory pages
- avoid overwhelming students with too many scores

Student-facing language should be simple:

- Fix your common mistakes.
- Rewrite to improve.
- Review weak grammar.
- Upgrade your vocabulary.
- Build stronger sentences.
- Practise PTE tasks.

Avoid academic labels in the main UI:

- retrieval practice
- interleaving
- spaced repetition
- error-based learning

These should power the app in the background.

## 14. Success Metrics

Learning metrics:

- fewer repeated article errors
- fewer repeated plural errors
- improved rewrite accuracy
- improved sentence completeness
- improved vocabulary range
- improved collocation accuracy
- fewer repeated wrong word choices
- improved paragraph structure completion
- increased SWT format accuracy
- increased essay word-count compliance

Product metrics:

- daily session completion
- review queue completion
- rewrite completion rate
- first-session completion rate
- 7-day return rate
- weekly active learners
- return rate after diagnostic
- number of saved mistakes corrected successfully

## 15. Build Recommendation

Start with the smallest useful product:

> A mobile-first daily trainer where students complete Quick Fix, Smart Review, and Night Practice using the Smart Error Loop.

The first version should prove that students return daily, understand their repeated mistakes, rewrite corrections, improve visible grammar accuracy, and reuse stronger vocabulary before the app expands into full PTE mock testing.

Validated flow summary:

```text
Quick diagnostic
-> Today plan
-> Quick Fix
-> Rewrite required
-> Mistake saved
-> Smart Review
-> Sentence/paragraph practice
-> SWT or essay task
-> Progress update
```

This flow is smooth because it gives busy students one next action at a time, keeps learning sessions short, and moves them gradually from micro-accuracy to full PTE Writing tasks.
