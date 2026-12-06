# Evidence: facts, quotes, answers and documents

Every statement about what a document says, and every quote, must come from
NemDocs in the current session, never from memory.

- Quote text exactly as NemDocs returned it, and cite the page the passage is
  actually on; when returned text spans several pages, give each passage its
  own page. Never invent a page number.
- A NemDocs answer is either cited (each source with its document, page and
  cited text) or uncited. Citations are off unless asked for, because
  citation work takes longer. Ask for `strict` citations when the user wants
  sources, quotes or proof, or will rely on the answer in their work, such
  as a filing, a chronology or a demand; when it is unclear whether the user
  needs sources, ask the user before asking NemDocs. Present an answer asked
  without them as uncited, and quote a cited source only as its cited text
  gives it.
- Facts about NemDocs itself, such as names, lists, file status, contacts and
  the result of a change, come from the response that returned them and need
  no citation.
- Say plainly when the documents do not show something, and say what you
  looked for and where. Say when a search was incomplete: documents still
  processing or being reprocessed, matters that timed out or could not be
  searched, or pages with no readable text. Returned text that was cut short
  or left pages out is partial evidence: say so, and never say a document
  lacks something you could not read in full; point the user to the document.
- Download the evidence files the user's work needs directly, just before
  use. Use the files in the work and keep their download links out of files,
  artifacts, shared chats, channels and messages. When the environment blocks
  the download, tell the user which network setting the NemDocs help page
  names. For a cited page, give its quoted text, filename and page, and never
  give the link. For an original file, generated file or report, give the link
  only to the user who asked, in your reply, and say when it expires.

In Claude, how complete an answer is shows in three places:
- **Each file's status.** `nemdocs_list_files` or `nemdocs_get_file` give it.
  A document that is not yet `processed` was not part of the answer; say so
  by name before relying on the answer's silence about it.
- **The message's final state.** A `failed` or `cancelled` message is no
  answer: say so, and never present part of it as NemDocs' answer.
- **The answer's own words.** When the answer says the documents do not show
  something, relay that with the question you asked and the documents or
  matter it covered. Point the user to the document rather than saying it
  lacks something.

In Claude, what the documents say comes from a `nemdocs_ask_workspace`
answer in this conversation or from cited rows read with
`nemdocs_get_structured_job` and `include_rows`, including a saved run
reopened by job ID. Only rows with a document and page citation count as
evidence from structured extraction. The report PDF is a working copy
(`reference/extraction.md`).

## Asking NemDocs

1. **One matter per question.** Each call asks one matter; when the user's
   question covers several matters, ask each one separately. Each call
   starts a new thread, and NemDocs cannot see your earlier questions, so
   make every question self-contained: name the people, events and dates it
   is about. When the user names documents, pass them as `doc_ids` (find
   their IDs with `nemdocs_list_files`).
2. **Choose citations before calling.** Citations are off unless you pass
   `citation_mode` `strict`, and citation work takes longer:
   - a quick question or an overview: omit `citation_mode` (it is `off`);
   - the user asked for sources, proof, quotes or "where does it say", or
     the answer goes into work they will rely on (a filing, a chronology, a
     demand): pass `strict`, without asking;
   - otherwise, when it is unclear whether the user needs sources, ask
     before calling, for example "Do you want sources with highlighted
     evidence? That takes longer." Yes: pass `strict`. No: omit it;
   - never pass `on_request`: NemDocs does the citation work, but these
     tools cannot show you its sources;
   - the accepted message echoes the `citation_mode` NemDocs applied; check
     it is the one you chose.
3. **Wait for the answer.** The call only queues the question. Poll
   `nemdocs_get_chat_message`, waiting its `retry_after_ms` between checks,
   until the message is `completed`, `failed` or `cancelled`. After about two
   minutes, tell the user NemDocs is still working; keep checking only as
   long as the conversation can wait, then offer to check again later. Never
   ask the same question again because it is slow.
   `nemdocs_cancel_chat_message` stops it if the user changes their mind.
4. **Present the answer as NemDocs' answer.** An answer asked without
   citations is uncited: say so, and do not quote it as a source. For each
   cited source of a `strict` answer:
   - name the document using the `filename` for the source's `doc_id` from
     your file listing, or look it up with `nemdocs_get_file` if needed;
   - quote only the source's `cited_text`, with its page;
   - use the evidence bundle steps below when the user needs the page.
5. **Sources after an uncited answer.** When the user asks for sources after
   an answer asked without citations, tell them NemDocs must answer again
   with sources, which takes longer and is a second run. Then ask the same
   self-contained question with `strict` and present that answer with its
   sources.

## Medical chronology

For a saved, editable chronology, see `reference/extraction.md` for the
grouped event-list jobs that replace the questions in pass 1. Use the same
file inventory, document groups, pass 2 and coverage steps below.

1. **Make each question self-contained.** Every `nemdocs_ask_workspace` call
   starts a new thread. Name the patient, matter, date range (or "all dates")
   and what counts as an event (such as a visit, admission, procedure,
   prescription, test or diagnosis). Ask for one line per event with an ISO
   date at the record's precision (`YYYY-MM-DD`, `YYYY-MM` or `YYYY`). Never
   invent a day or month. Pass `citation_mode` `strict` and the group's
   `doc_ids` (at most 128 per call).
2. **Pass 1. Build the event list.** Call `nemdocs_list_files` with `limit`
   200 and follow `next_cursor` using `cursor` until it is null. Keep each
   row's filename, `status` and `unavailable_page_count`. Use
   `nemdocs_list_folders` to identify the **Structured Reports** folder and
   leave every file in it out of the groups. NemDocs registers its reports
   and answer files there as `processed`, but they cannot be searched, and
   including one makes the whole `doc_ids` group fail. For the inventory,
   call `nemdocs_get_file` only if `unavailable_page_count` is above 0 (for
   `unavailable_pages`) or the status is `error` or `degraded` (for `reason`).
   Listing and file reads share a limit of 120 calls per minute per user.

   Divide the selected `processed` files into groups of about 10, with every
   selected file in a group. Ask one question per group, splitting a long
   group by date sub-range. Merge the answers and keep events whose dates
   overlap the requested range. For a partial date, check whether its period
   overlaps and match dates only at their recorded precision. Remove a
   duplicate only when the date, provider, event text, cited document and
   page all match. Keep events that share only the date, provider and a short
   label, such as two same-day doses or tests, for pass 2.
3. **Pass 2. Verify details in the cited documents.** For each event, or a few
   events citing the same documents, ask a self-contained `strict` question
   limited to those `doc_ids`. Ask for provider, facility, findings,
   medications, and both encounter and signature dates where they differ.
   Merge possible duplicates from pass 1 only when every cited field matches.
   Chat writes are limited to 30 per minute per user. Group events and wait
   when NemDocs asks.
4. **Keep only proven facts.** For each cell keep the citations NemDocs
   returned for it, including the document, page and quoted text. Leave a
   cell blank and count it as a gap if it has no page citation. Keep the rest
   of the row. Distinguish encounter dates from signature dates, prescriptions
   from medications actually taken, and patient reports from clinical findings.
   When documents disagree, keep both accounts with their citations. A NemDocs
   report or chat transcript is never medical evidence.
5. **Sort and deliver.** Sort by ISO date, with partial dates ahead of full
   dates in the same period. Build the chronology as your own document,
   spreadsheet or page, showing the supporting filename and page in each
   populated cell. If a filename belongs to more than one source document,
   include the folder and upload time with the filename to tell them apart.
   Offer `nemdocs_render_chat_artifact` only for a chronology
   from a single NemDocs answer because a render credits one message. NemDocs
   records the spec's citations as labels without checking them. Use only
   citations NemDocs returned. A NemDocs XLSX allows at most 200 distinct
   citations and 1,000 rows. A NemDocs DOCX carries no page images.
6. **End with coverage.** Include the groups and date ranges asked, any
   groups that failed or are still pending, documents that returned no
   events, documents not yet processed, and each affected document's
   unreadable pages. Say that you excluded the Structured Reports folder
   to keep NemDocs output out of the search. Name any expected source files
   in that folder and report any refused group as uncovered. Report what you
   know about the source listing, including any cap or missing files, such as
   "the folder listing stopped at 200 files" or "3 files were not received."
   Explain that the
   events come from retrieved passages. Before delivering, repeat the paged
   file listing and note documents whose `status` or `unavailable_page_count`
   changed during the run.
   For a saved chronology, include the run ID and every job ID in coverage
   so the creator can reopen it.
7. **Gather the evidence bundle.** Follow the steps below for pages cited in
   completed chat answers. For saved-row sources without a page image, give
   the saved quoted text when available, filename and page, and say which
   images are missing.

## Evidence bundle

1. For each page the work needs, call `nemdocs_get_chat_citation` just
   before use with the completed answer's `chat_thread_id`, `message_id` and
   1-based `source_index`. Citation summaries do not carry a link. While a
   source is pending, wait its `retry_after_ms` before checking again. A
   highlight can take up to about 3 minutes after NemDocs has been idle.
   Stop polling after about 3 minutes. A ready source with `asset_type`
   `unavailable` has no page image and no links.
2. Download its `download_url` immediately with code execution. The link
   expires in about an hour. Never use web fetch, which caps URLs at 250
   characters. A presigned link is about 570.
   Check for HTTP 200 and a PDF, JPEG or PNG. On a 403 or expiry, request a
   fresh link once. A citation asset is a one-page PDF of the whole
   highlighted page, or the original page image when highlighting failed.
   It can show more than the quote. Include only pages that support the work.
3. Never give the user a cited page's link or put it in a file, artifact,
   shared chat, channel or message. If you cannot download a valid page,
   including when the source is still pending at the deadline, use its
   `cited_text`, filename and page as proof. Say which sources have no page
   image. When the network blocks downloads, name the setting once and point
   to the [NemDocs for Claude help page](https://app.nemdocs.com/help/claude).
   The exact host to allow for code execution is
   `nemdocs-prod-us-east-1-client-data.s3.amazonaws.com` in "Allow network
   egress" for Team or Enterprise, or "Allowed websites" for Pro or Max.
4. For many sources, deduplicate them, poll pending sources in rounds and
   download each page as it becomes ready. Wait `retry_after_seconds` on a
   rate refusal. Citation reads are limited to 240 per minute per user. Past
   about 50 sources, offer a structured extraction report, whose PDF already
   carries the source pages (`reference/extraction.md`).

## What changed

When the user asks what changed since an earlier chronology, build a fresh
one with the current `doc_ids` and compare it with the user's earlier file
or the earlier run's saved rows (`reference/extraction.md`). When reopening
the earlier run, use its saved rows as the earlier evidence. Details obtained
in the new pass 2 come from the current documents.
Match events by normalized date at its recorded precision, provider and
event text. A revised file has a new document ID, so leave IDs out of the
event match.

- Mark pairs that match in every field as unchanged. If only citations
  changed, report the change in provenance without marking a clinical change.
- Compare remaining pairs with the same date, provider and event text field
  by field. Report ambiguous matches that cannot be paired one to one as
  "changed, check both versions".
- Report a leftover new and old event that cite the same document and page,
  or share two of date, provider and event text, as "possibly corrected,
  check both".
- Mark a new event as an addition only if it has no such counterpart.
- An old event missing from the new answers is "not retrieved this run".
  Missing passages, an incomplete listing, an unreadable file or lost access
  cannot establish a withdrawal. Report a withdrawal only when cited evidence
  supports it.

## Word and Excel documents

NemDocs makes two kinds of file from a completed answer: Word (`docx`) and
Excel (`xlsx`). It makes no other format; an original document downloads as it
was uploaded, and an extraction report is a PDF.

- A question that itself asks for a Word or Excel file may make NemDocs start
  that file on its own: the accepted question then reports `artifact_pending`.
  Wait for that file instead of requesting a second one.
- Otherwise request the file once the answer is complete. A file made from a
  NemDocs answer holds only that answer's content and citations; never put
  your own work in it, because it would read as NemDocs' output.
- For a cited file, carry each citation over from the answer's citation
  records. Never use the 1-based source number as `citation_id`, and never put
  a citation link in a file. If a value below is missing, say the cited file
  cannot be made safely rather than leaving citations out.

  | Answer citation record | File citation |
  | --- | --- |
  | `citation_uid` | `citation_id` |
  | `doc_id` | `doc_id` |
  | `page_number` | `page` |
  | `cited_text` | Excel `excerpt` |
  | the document's file name, looked up by `doc_id` | `source_label` |

- A cited Word file uses `sections`, each carrying its own `citations`, with
  `include_citations_appendix`. A cited Excel file uses `sheets` with
  `columns` and `rows`, each row carrying its own `citations`, with
  `include_sources_sheet`. An uncited file may use the short form: Word
  `content` as plain text, where a blank line starts a new paragraph and
  Markdown such as `#` headings is not converted (use `sections` for
  headings, lists or tables); Excel `sheet_name`, `columns` and `rows`.
- A file is `queued`, then `processing`, then `ready`; `failed`, `expired` and
  `deleted` are final. Ask for a download link only when the file is ready,
  and ask for a new one when a link expires.

In Claude:

1. If the accepted question reported `artifact_pending`, NemDocs is already
   making the file: poll `nemdocs_get_chat_message` with `include_artifacts`,
   or `nemdocs_list_chat_artifacts`, until it appears.
2. Otherwise, an explicit request in the current turn authorizes the render
   it implies. Call `nemdocs_render_chat_artifact` with the requested `docx`
   or `xlsx` format and a spec. For a cited file, use each document's
   `filename` as `source_label`, looking it up with `nemdocs_get_file` if it
   is missing from the file listing.
3. Check the file with `nemdocs_get_chat_artifact` until it is ready, then
   call `nemdocs_download_chat_artifact`. Download the file immediately with
   code execution and give it to the user or put it into their work. Never
   put the link into a file, artifact, shared chat, channel or message. If
   the environment blocks the download, name the storage host setting from
   the help page above and give the link only to the user who asked, in your
   reply, saying it expires 10 minutes after it was issued.

If the user wants your own work, such as a summary you wrote from several
NemDocs answers, create and deliver it in the chat as your own file.
