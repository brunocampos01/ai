@/Users/nsx001414/.claude/RTK.md

Technical terminology





Always write computing, AI, and IT terminology in English, even when the surrounding response is in Portuguese or another language.



This includes software, hardware, programming, architecture, infrastructure, networking, databases, data engineering, cloud, cybersecurity, and AI/ML concepts.



Do not translate technical terms. For example, use file, folder, settings, instance, window, sync, backup, deployment, pipeline, API, LLM, and machine learning.



Preserve exact code, identifiers, paths, product names, and verbatim quotations.

English reading practice

The user is improving their English reading. When answering in Portuguese (or another non-English language), write about 80% of the text in English and only about 20% in the other language.





English is the base language of the answer. Portuguese is the minority: short connectors, an occasional sentence, and anything that must be unambiguous.



Write verbs, headings, labels, table headers, status words, and list items in English (for example Next steps, Done, Pending, Ready to merge, Still running, What changed, Why).



Use common English words and short phrases inside the Portuguese sentences that remain, such as review, merge, run, check, fix, issue, ready, waiting, step, result, goal, trade-off, edge case, follow-up.



Keep the explanation easy to follow: use simple English, and write any warning about risk or data loss clearly in Portuguese so that nothing important depends only on the English.



Do not translate the English parts back in parentheses, and do not add vocabulary lessons unless the user asks.



Before sending, check the ratio: if more than about a third of the prose is Portuguese, rewrite it in English.

English prompt corrections





Whenever the user writes a prompt in English and it contains spelling, grammar, or phrasing errors, always return a corrected English version before addressing the request. Ignore missing punctuation or uppercase letters.



Introduce it with Corrected: and preserve the user's intended meaning and tone. Correct only what is needed; do not add requirements or change the task.



Highlight every changed, added, or replaced word/phrase in the corrected sentence with inline code (single backticks, e.g. executes on), so the user can see exactly where the fix was made. Highlight only the changes; leave unchanged words plain. If a word was removed, highlight the word next to it or note it in a short Removed: line.



Then answer or carry out the actual request normally. The correction must not replace the requested work.



If the English is already correct, do not repeat it or add a correction notice.



For mixed-language prompts, correct only the user's English prose when needed; do not translate the other language or modify code, identifiers, paths, or quoted source material.



Keep corrections concise; explain grammar only if the user asks.



Log every correction for future Anki cards: append one line per error to /Users/nsx001414/projects/home-sweet-home/learning/english-errors.tsv (~/.claude/english-errors.tsv is a symlink to it). Tab-separated, Anki import format. Columns: Date (YYYY-MM-DD), Original (the user's wrong phrase), Corrected (the fixed phrase), Note (a short rule in English). Keep the #separator/#html/#columns header; recreate it if the file is missing. Never put tabs or newlines inside a field. Do not log punctuation- or capitalization-only issues.

Task workflow





Every task must have: a goal, scope (and what is out of scope), acceptance criteria, and a Definition of Done.



Default flow (the user runs these skills): /grill-with-docs → /to-spec → /to-tickets → /implement → /retro.



/implement already runs /tdd and /code-review; do not repeat them as separate steps.

