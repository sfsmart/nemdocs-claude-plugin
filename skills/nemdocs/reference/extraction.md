# Structured extraction reports

Use structured extraction when the user wants the same fields pulled from one
or more documents into a cited report, for example dates of treatment,
providers, diagnoses or bills across a set of records.

## Schemas

A schema is a reusable list of fields, kept in a project.

1. Look for one to reuse first: `nemdocs_list_structured_schemas` for the
   project, then `nemdocs_get_structured_schema` to read its fields. A similar
   name is not enough; check the fields. The list is capped and does not say
   when it is cut short, so if it comes back full without a match, ask the
   user before assuming the schema does not exist.
2. Show the proposed field list to the user for review. A current-turn
   request that plainly calls for the change authorizes using
   `nemdocs_create_structured_schema` or `nemdocs_update_structured_schema`.
   Each `items` entry maps a field name to its `description`, `order` and
   `type`. Choose a type that fits the field.
   - `str` (the default, also for dates, which NemDocs returns as text);
   - `int` or `float` for counts and amounts;
   - `bool` for yes or no questions;
   - `list` for a field with several values, such as every provider or every
     date of treatment; NemDocs searches more thoroughly for list fields.

   When changing an existing schema, keep each field's `type` unless the user
   asks to change it.
3. Write every field description so it stands alone: name the words the
   documents use (conditions spelled out in full before any abbreviation,
   tests, procedures, medications, document types such as discharge summary
   or operative report, facilities and form names). Ask yourself whether a
   person who saw only that one description could find the right pages.
4. Use the schema's `instructions` for rules that apply to every field (date
   formats, which source wins when documents disagree) and `role` for the
   expert perspective, such as "You are an experienced medical records
   reviewer." Do not use either to change how NemDocs cites or highlights.

## Running a report

1. Use the matter the user chose and select the processed documents the
   request calls for. A current-turn request for the report authorizes the
   run, which uses the firm's processing.
2. `nemdocs_run_structured_extraction` with the matter, schema and document
   IDs.
3. Poll `nemdocs_get_structured_job`, waiting its `retry_after_ms` between
   checks, until it is `completed`, `completed_with_errors` or `failed`, and
   keep the user informed. A run over many documents often takes ten minutes
   or more, longer than a chat turn should wait: after about two minutes of
   checks, tell the user it is still running in NemDocs, that a run of this
   size usually takes ten minutes or more, and offer to check when they ask.
   Never start the same run again because it is slow, or
   after an error or timeout without first looking for it with
   `nemdocs_list_structured_jobs`. That tool lists only the runs this user
   started, so never tell the user no report exists because it shows none.
4. For `completed` or `completed_with_errors`, use
   `nemdocs_download_structured_report` for the PDF. For `failed` or
   `completed_with_errors`, use `nemdocs_download_structured_error_report`
   for the spreadsheet of what went wrong.

Download the requested files with code execution just before using them in
the user's work. Never put their links in a file, artifact, shared chat,
channel or message. If the environment blocks a download, give its link only
to the user who asked, in your reply, and say when it expires using
`presigned_url_expiry`.

## Saved medical chronologies

1. **Save the event-list recipe.** Use the schema steps above with one
   top-level `list` field for the user's recipe. Ask for one entry per event
   and a date at the precision recorded in the source. Use the file
   inventory and processed document groups in "Medical chronology" in
   `reference/evidence.md`. Keep the **Structured Reports** folder out of
   every group.
2. **Run pass 1 as one job per group.** Choose one run ID for the chronology
   and number its groups from 1. Call `nemdocs_run_structured_extraction` for
   each group with the chosen `workspace_id`, saved `schema_id`, group
   `doc_ids` and a `client_request_id` in the form `<run-id>:g<N>of<M>`, where
   `N` is the group number and `M` is the total number of groups. If a start
   call times out, call `nemdocs_list_structured_jobs` with `limit` 100 and
   the run's `workspace_id` and `schema_id`. Use the job whose
   `client_request_id` matches the one you sent. If it is missing, report
   the uncertain start and leave the group uncovered.
3. **Read each job's saved rows.** Use the wait in "Running a report".
   Once a job is terminal, call `nemdocs_get_structured_job` with its
   `job_id`, `include_rows` and `include_cited_text` both true,
   `row_offset` 0 and a `row_limit` of at most 200. For each subsequent page,
   set `row_offset` to the returned `next_row_offset`. Stop when
   `next_row_offset` is null. If `rows` is null with `reason`
   `job_not_complete`, the job has not reached a terminal state. An empty
   terminal result with `row_total` 0 has no saved rows. Report any missing,
   failed or pending group and any reported errors in coverage.
4. **Verify and deliver.** Drop a citation if `page_provenance` is
   `unlocated` or it has no `page_number`. Use only rows with a remaining
   document and page citation as evidence and report gaps. Apply the pass 1
   date and duplicate rules, then run pass 2 of "Medical chronology" using
   only each event's cited `doc_ids`. Deliver the chronology and coverage
   as your own file. The dated PDFs in **Structured Reports** are per-group
   working copies. The finished chronology is the file to give a colleague
   when the user asks to share the work.

### Reopen a saved chronology

Only the job's creator can read its saved rows. Read each job ID in the
chronology's coverage section using the same paging and citation rules above.
Check the run ID and the expected group count in the `of` suffix of each
`client_request_id`. Report missing or failed groups as uncovered. Use only
jobs from the same run.

If the user has no chronology file, call `nemdocs_list_structured_jobs` with
`limit` 100 and the run's `workspace_id` and `schema_id`. It shows at most
the newest 100 matching jobs the user started. If it does not show every
group of the run, say the run cannot be reopened from the listing.

Keep saved dates, events and citations as they were saved. Apply the same
coverage steps and run pass 2 against the current documents. State in the
reopened chronology that details added in pass 2 come from the current
documents.
