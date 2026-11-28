# Interface labels

The site shows its buttons and messages in English, or in Greek when `course.language` starts with `el`.
For any other language, translate the labels below and put them in `course.ui` (same keys). Missing keys fall back to English.
Keep `{placeholders}` exactly as written. `sc` is a list of four keyboard-shortcut lines, and
the four `askSuggest…` keys are lists of three suggested questions. The suggestions,
`askIntro` and `askSelHeading` are words the learner sends to Claude, so write them as the
learner would.

| Key | English |
|-----|---------|
| `contents` | Contents |
| `moduleN` | Module {n} |
| `ofModules` | Module {n} of {total} |
| `lesson` | Lesson |
| `quiz` | Quiz |
| `cards` | Flashcards |
| `recall` | Recall |
| `match` | Match |
| `today` | Today |
| `dueN` | {n} items are due for review. |
| `dueOne` | 1 item is due for review. |
| `dueNone` | Nothing is due for review right now. |
| `dueHint` | Whatever you practise comes back here on a schedule, just before you would forget it. |
| `newHere` | Start with the first lesson, then practise. Items you get wrong come back sooner. |
| `reviewDue` | Review due items |
| `practiseWeak` | Practise weak spots ({n}) |
| `mixed` | Mixed practice |
| `continueWith` | Continue with {title} |
| `startWith` | Start with {title} |
| `masteredOf` | {n} of {total} items mastered |
| `lessonsRead` | {n} of {total} lessons read |
| `markRead` | Mark lesson as read |
| `lessonRead` | Lesson read |
| `objectives` | In this module you will |
| `keyTerms` | Key terms |
| `prevModule` | Previous module |
| `nextModule` | Next module |
| `practiseNow` | Practise this module |
| `itemOf` | {n} of {total} |
| `check` | Check answer |
| `next` | Next |
| `finish` | See results |
| `correct` | Correct. |
| `incorrect` | Not quite. |
| `selectAll` | Select all that apply. |
| `trueLabel` | True |
| `falseLabel` | False |
| `source` | Source |
| `showAnswer` | Show answer |
| `flipHint` | Press Space or click to turn the card. |
| `again` | Again |
| `hard` | Hard |
| `good` | Good |
| `easy` | Easy |
| `inToday` | today |
| `inDay` | tomorrow |
| `inDays` | in {n} days |
| `front` | Front |
| `back` | Back |
| `yourAnswer` | Your answer |
| `typeAnswer` | Write your answer from memory, then compare it with the model answer. |
| `showModel` | Show model answer |
| `modelAnswer` | Model answer |
| `tickPoints` | Tick the points your answer covered. |
| `saveContinue` | Save and continue |
| `matchHint` | Choose an item on the left, then its match on the right. Choose a paired item again to undo. |
| `checkMatches` | Check matches |
| `tryAgain` | Try again |
| `revealMatches` | Show correct matches |
| `matchAllRight` | All matches are correct. |
| `matchSomeWrong` | {n} of {total} matches are correct. The red ones are wrong. |
| `sessionDone` | Session complete |
| `scoreLine` | {right} of {total} right |
| `missedHeading` | Worth another look |
| `retryMissed` | Retry the ones I missed |
| `backToModule` | Back to the lesson |
| `backToContents` | Back to contents |
| `bestScore` | Best quiz score: {n}% |
| `noItems` | There is nothing to practise here yet. |
| `noDue` | Nothing is due. Come back after you practise, or try mixed practice. |
| `progress` | Progress |
| `exportProgress` | Export progress |
| `importProgress` | Import progress |
| `resetProgress` | Reset progress |
| `resetConfirm` | Delete all progress for this course in this browser? This cannot be undone. |
| `resetDone` | Progress reset. |
| `importDone` | Progress imported. |
| `importFailed` | That file is not a progress file for this site. |
| `importMismatch` | This progress file belongs to a different course. Import it anyway? |
| `exported` | Progress file saved. |
| `progressExplain` | Progress is saved in this browser only. To continue on another device, export it here and import it there. Importing replaces the progress in this browser. |
| `storageOff` | This browser is not saving progress (private mode or blocked storage). Export your progress before closing the page. |
| `theme` | Switch between light and dark |
| `close` | Close |
| `shortcuts` | Keyboard shortcuts |
| `sc` | 1–6 choose an option / Enter checks your answer or moves on / Space turns a flashcard / 1–4 after turning: Again, Hard, Good, Easy |
| `footerOffline` | Works offline. Progress stays in this browser. |
| `reviewTitleDue` | Review due items |
| `reviewTitleWeak` | Weak spots |
| `reviewTitleMixed` | Mixed practice |
| `noData` | This page has no course data. Build it with build_site.py. |
| `by` | By {name} |
| `updated` | Version {v} |
| `notFound` | That page does not exist. |
| `skip` | Skip to content |
| `askClaude` | Ask Claude |
| `askAboutItem` | Ask Claude about this |
| `askAboutLesson` | Ask Claude about this lesson |
| `askPlaceholder` | Type your question |
| `askSend` | Ask |
| `askStop` | Stop |
| `askThinking` | Thinking… |
| `askStopped` | Stopped. |
| `askOpen` | Open in Claude |
| `askCopy` | Copy for Claude |
| `askCopied` | Copied. Paste it into a chat with Claude. |
| `askCopyFailed` | This browser blocked copying. |
| `askNote` | Claude answers using your own Claude account. Answers can be wrong, so check them against the lesson. |
| `askOutNote` | Opens a new chat with Claude in another tab, with your question and this material filled in. It is copied too, so you can paste it if the box is empty. Nothing is sent until you send it there. |
| `askUnavailable` | Claude can’t answer inside this page. Use “Open in Claude” instead. |
| `askBusy` | Claude is busy or your usage limit is reached. Try again later. |
| `askSignIn` | Sign in to Claude again, then try once more. |
| `askRefused` | Claude couldn’t answer that. Try asking it another way. |
| `askEmpty` | No answer came back. Try rephrasing your question. |
| `askTooLong` | That is too much to send at once. Ask a shorter question. |
| `askFailed` | The answer was interrupted. Try again. |
| `askCut` | The answer was cut short. Ask for less at a time. |
| `askExplanation` | Explanation |
| `askMyQuestion` | My question |
| `askIntro` | I’m studying with a self-study site and have a question about the material below. Please base your answer on it, tell me if you use anything it doesn’t contain, and keep it short. |
| `askSuggestQuiz` | Why is this the right answer? / Explain it more simply / Give me a similar question |
| `askSuggestItem` | Explain this more simply / Give me an example / How can I remember this? |
| `askSuggestLesson` | Summarise this lesson / Explain the hardest part simply / Ask me a question to check I understand |
| `askSelAdd` | Add to chat |
| `askSelected` | Selected text |
| `askSelHint` | Select text anywhere on the page to ask about it. Until you do, Claude sees the page you are on. |
| `askSelMore` | Select more text on the page to add it here. |
| `askSelMax` | You can add up to {n} passages. Remove one to add another. |
| `askSelDup` | That text is already in the chat. |
| `askRemove` | Remove this passage |
| `askNew` | New chat |
| `askSelHeading` | Text I selected on the page |
| `askSuggestSel` | Explain this more simply / Give me an example / Ask me a question about this |
