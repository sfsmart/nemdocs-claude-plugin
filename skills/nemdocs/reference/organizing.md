# Projects, matters, folders and files

## How NemDocs is organized

```text
Firm
  -> Project
       -> Matter (a workspace in NemDocs' records)
            -> Folder
                 -> Document (a file)
```

- **Firm:** the user's law firm. Everything the user sees belongs to it.
- **Project:** a group of matters, such as a practice area, a client or a
  mass-tort docket.
- **Matter:** one case. NemDocs' records and identifiers call it a workspace
  (`workspace_id`).
- **Folder:** a folder inside a matter.
- **Document:** a file in a matter (`doc_id`).

A matter's contacts (the people attached to it), questions and answers,
generated files and extraction reports belong to the matter but are not in
its folder tree. A user sees only the projects and matters their firm gave
them access to; something the user cannot see may still exist, so never say
it does not.

The tools for each level:

- Projects: `nemdocs_list_projects`, `nemdocs_get_project`.
- Matters: `nemdocs_list_workspaces` (within a project),
  `nemdocs_get_workspace`.
- Folders: `nemdocs_list_folders`, or `nemdocs_get_workspace_tree` for the
  whole folder structure at once.
- Documents: `nemdocs_list_files` (a matter, or one folder), `nemdocs_get_file`
  (one file's processing status).

## Finding the right item

People name things; NemDocs works by ID. Resolve names top-down: the project,
then the matter in it, then its folders or documents. A name identifies an
item only when it matches exactly one item in the intended parent; case,
punctuation, and "v." against "vs." do not matter. When more than one item
could be meant, show the candidates with enough detail to tell them apart and
ask. Never pick the first match, never use an item from another project or
matter because its name is similar, and never invent an ID or alter one
NemDocs returned.

To find a matter, call `nemdocs_list_projects`. In each candidate project,
call `nemdocs_list_workspaces` with its `project_id`. If you have the source's
stable matter ID (see `reference/sources.md`), pass it as
`external_crm_matter_uuid`. That ID is a lookup label unique only within a
project. NemDocs access still depends on the user's project and workspace
permissions. When matching a display number, keep its punctuation and
leading zeros and require an exact match. Check the workspace name and
matter details against the user's request before using an external ID match.
If the ID is the only match and the destination is unclear, or the matter
details conflict, ask the user to choose the workspace.

If more than one authorized matter fits, ask one question that distinguishes
the candidates, such as which project the user means. If none fits, ask the
user to choose an existing destination or confirm creating the named matter
in a project they specify. Lookup is read-only. Wait until the destination
is resolved before working with its files. Then call `nemdocs_list_files`
with the chosen `workspace_id` and `limit` 200, passing each `next_cursor`
as `cursor` until there is no next page.

Remember the IDs you resolved for the rest of the conversation instead of
listing again.

## Creating structure

Creating projects, matters and folders changes the firm's NemDocs for everyone
with access, so:

1. Get a yes in the current turn that names the exact project or matter to
   create. For a new matter, the user also names the destination project.
   A current-turn request naming the folder confirms its creation if needed.
   For a receiver upload, follow the folder checks under "Adding documents".
2. Create one item at a time with `nemdocs_create_project`,
   `nemdocs_create_workspace` or `nemdocs_create_folder`, and report each
   result. Set `external_crm_matter_uuid` only from an ID the user gave or
   confirmed.
3. If a create errors or times out, list the parent before retrying; the item
   may already exist.

Only firm administrators can create projects. Changing an existing matter's
fields or external key requires a yes naming the matter and the proposed
change. Direct the user to the NemDocs web app for those changes, renaming
projects, folders and documents, deleting projects and matters, or moving a
document to another folder.

## Deleting documents and folders

- `nemdocs_delete_file` deletes one document. Get a yes in the current turn
  that names the exact file before setting `confirm_delete` to `true`. Only
  a firm administrator or the person who added it may delete it, and NemDocs
  refuses a document that is still processing.
- `nemdocs_delete_folder` deletes a folder and every document in it. Get a
  yes in the current turn that names the exact folder, and say that its
  documents are deleted with it, before setting `confirm_delete` to `true`.
  Only a firm administrator or the person who created the matter may delete
  it, and NemDocs refuses a folder holding a document that is still
  processing. When the user wants a folder and its documents gone, delete
  the folder in one call rather than its documents one by one.

NemDocs protects a firm's records against bulk deletion. Deleting many
documents in a short time, through Claude and the web app together,
suspends the user's NemDocs account, and the documents after that point are
not deleted. Delete documents one by one only for a small cleanup. For a
larger one, delete their folder in one call, as above, or direct the user to
delete it in the NemDocs web app. NemDocs refuses a very large folder delete
without suspending anyone; tell the user, and direct them to their firm's
NemDocs administrator, who can ask NemDocs to allow it.

If NemDocs refuses a delete, relay its reason.

## Reprocessing a document

Tell the user that reprocessing is charged again and the file stays out of
answers until it is processed. Get a yes in the current turn naming the exact
document before you reprocess it.

- `nemdocs_reprocess_file` (with `confirm_reprocess`): processes a
  `processed`, `error` or `degraded` document again from its stored source.
  NemDocs refuses a document that is still uploading, queued or processing.
  Until it is processed again it is not searched or answered from.
- The answer's `queued` says whether processing started. Either way, follow
  the document with `nemdocs_get_file` until it is final again; never report
  it as fixed before then.
- To retry after an unclear answer, call it again with the same `request_id`;
  that resumes the same reprocess and never starts a second one. After a
  refusal, use a new `request_id`, or none, if the user confirms a fresh
  attempt. If a queued attempt ends in `error` with `ingestion_timed_out`,
  ask for a fresh yes for that file and explain that the new attempt is
  charged again. On confirmation, start it without a `request_id` once.

If NemDocs refuses a reprocess, relay its reason.

## The firm's other systems

Firms keep matters and documents in different places: a case-management
system such as Clio, Filevine, Litify, Salesforce or SmartAdvocate, a document
store such as Google Drive or Dropbox, or none, using NemDocs alone. Never
assume which: assume none until the user says otherwise, and ask when it
matters.

- Use the user's own connected source apps to find and obtain their files.
  NemDocs cannot reach into the firm's other systems for an agent. Read
  only what the user requests and resolve the destination in NemDocs before
  writing. Get the user's confirmation before creating a new matter.
- NemDocs can record a matter's ID in the firm's other system
  (`external_crm_matter_uuid`). Set it only to an ID the user gave you, or one
  read from that system that the user confirmed, and leave it empty for a firm
  with no other system. An outside ID belongs to at most one matter in a
  project, so look for the linked matter before creating one.
- A document read in another system is not NemDocs evidence. It becomes
  evidence only after it is added to the matter in NemDocs and NemDocs lists
  it as processed.
- A firm's NemDocs administrator can link the firm's Salesforce to NemDocs
  itself, in the NemDocs web app. That link is managed there; an agent can
  neither see nor use it.
- A matter's contacts live in NemDocs, whatever other system the firm uses.

In Claude:

- The NemDocs tools cannot reach another system, and they cannot request or
  order records from anyone. Read another system only through its own
  connector in this conversation, and only what the user asks for.
- Use the source instructions in `reference/sources.md` to find a matter from
  another system before looking it up in NemDocs.
- Copy people into NemDocs contacts (`reference/contacts.md`) when the user's
  current request calls for it. Assign the injured party only after the user
  confirms which person to assign.
- For documents picked in another system, use the transfer or browser
  upload route under "Adding documents". The source connector must be able
  to hand Claude the file itself. A listing or link alone is insufficient.
  Treat it as NemDocs evidence only once NemDocs lists it as processed.

## Adding documents

NemDocs accepts PDF, Word (.doc, .docx), PowerPoint (.ppt, .pptx) and image
files (JPEG, PNG, TIFF, WebP, HEIC, HEIF). It refuses other types, including
spreadsheets, email files and plain text. It cannot process a file that needs
a password: a password-protected Word or PowerPoint file is refused when it is
added, and a password-protected PDF is accepted but ends in
`error` with reason `pdf_password_protected`. Ask the user for a copy with the
password removed, and add it as a new document.

A new document is processed before it can be used, which takes minutes, longer
for large files; until then its status is `pending`, `uploaded`, `queued` or
`processing`. Only `processed` documents are searched, answered from or
extracted from, so a document still processing proves nothing by its absence.
A `processed` document can list pages that could not be read
(`unavailable_pages`, at most 4% of its pages), each with its class:
`media_rejected`, `throttled`, `parse_failed` or `not_returned`; its `reason`
is then `pages_unavailable`. Nothing is answered, quoted or cited from those
pages, so when it matters, tell the user which pages were left out. A list of
documents shows only how many pages could not be read
(`unavailable_page_count`); read the document itself for the page list.

`error` and `degraded` are final: the document cannot be used as it is. Read
the document itself for its `reason`. A `degraded` document says
`ingestion_incomplete` and can carry the same page list. An `error` document
gives a fixed code, such as `pdf_password_protected` or `ingestion_failed`.
Give the user the `reason`, and the `trace_id` when there
is one, so the firm's NemDocs administrator can look into it.

A `processed`, `error` or `degraded` document can be processed again from its
stored source, but only when the user asks for it: until it is `processed`
again it is not searched or answered from, the processing is done (and
charged) again, and it can end in `error` again. NemDocs refuses a document
that is still uploading, `queued` or `processing`, and one with no stored
source. An accepted reprocess is not a result: wait for the document to reach
a final state again. Reprocessing can help pages that were `throttled` or
`not_returned`. When it cannot help, such as for a password-protected file,
then with the user's agreement have a corrected file added again as a new
document, and delete the failed one only if the user wants it gone. Neither
can help a `media_rejected` page, which is refused again. Never say a
document was added or is ready until NemDocs lists it with that status.

When the user's current request names the files and the matter to add
them to, it authorizes those uploads. Use direct transfer only when
`nemdocs_receive_source_file` is listed in this conversation, Claude's
file transfer can hand over the selected files, and the request covers at
most 50 files and about 500 MB total.

Before calling the receiver, call `nemdocs_list_folders` for the chosen
`workspace_id`. Reuse the existing destination folder and its returned
`folder_id`. If several folders could fit, ask the user which one to use.
If the current request names the folder, that confirms its creation if
needed. Otherwise, when a new or empty matter needs a folder, ask the user
to confirm the folder name and matter before calling `nemdocs_create_folder`.
Use the returned `folder_id`. If creation times
out, list the folders again before retrying. Never guess a folder ID.
Send one file per receiver call with that workspace and folder.

For a larger batch, unavailable transfer or a refusal with `-32021`, call
`nemdocs_get_upload_link` for the chosen matter. Ask the user to open the
link in a browser signed in to NemDocs, choose the destination folder and
add the outstanding files. If the upload page refuses a file, report its
reason. Use the browser link for the whole large batch.

A chat attachment can be used as ordinary chat content. If the user asks
to add it to the matter, follow the transfer or browser upload route
above. Treat it as NemDocs evidence only once NemDocs lists it as processed.

After the receiver reports success or the user says the browser upload is done, call `nemdocs_list_files` for the
matter with `limit` 200. Pass each `next_cursor` as `cursor` until there is no
next page. Report counts by status from the returned rows. Call
`nemdocs_get_file` only for a document whose status is `error` or `degraded`
or whose `unavailable_page_count` is above 0. Report its reason and any
affected pages. If documents are still processing, tell the user that those
files are not searchable yet and offer to check again later.

## Giving the user an original file

Call `nemdocs_get_file_download_link` just before downloading the original
with code execution. Use the downloaded file in the user's work. Never put
its link in a file, artifact, shared chat, channel or message. If the
environment blocks the download, give the link only to the user who asked,
in your reply, and say when it expires using `expires_at`. The link works for
up to 15 minutes. Call the tool again when you need a fresh link. For questions
about the file's contents, use `nemdocs_ask_workspace`.
