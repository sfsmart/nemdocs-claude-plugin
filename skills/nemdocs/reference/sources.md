# Finding a matter and its source documents

Use the source the user identifies. It may be Clio Manage, Filevine, Litify
on Salesforce, SmartAdvocate, Google Drive, Dropbox, or NemDocs alone.
Discover the tools available from the user's connected source in this
conversation. Connector capabilities and tool names vary by installation.

Find the source matter and keep its stable ID for the NemDocs lookup in
`reference/organizing.md`. Match display numbers exactly, preserving
punctuation and leading zeros. If more than one authorized matter fits, ask
one question that distinguishes them. List the documents visible on the
chosen matter through the same source connector. Any file that Claude can
hand over must come through that connector. Never work around it with a URL
fetch, a direct API call, vendor credentials or the NemDocs cloud importer.
If the source connector is missing, name it once and offer the browser
upload link for the matter the user chooses.

## Clio Manage

Find the matter by matter number or by client and matter description. Keep
the stable Clio matter ID. Read the matter's documents, folders and explicit
participant roles through the connected tools.

## Filevine

A matter is a project. Use the project number or name and the client to find
the project and keep its ID. Enumerate the permitted project documents and
protected folders through the connector.

## Litify on Salesforce

Use the firm's existing Salesforce or Litify connector. Resolve the
configured Matter record, keep its stable record ID and read its
participants. Enumerate the linked documents and distinguish Salesforce Files
from Docrio references. Mark a linked document you cannot reach as
outstanding until it is in NemDocs.

## SmartAdvocate

Find the case by case number or by plaintiff and case type. Keep the stable
case ID and enumerate its documents. If the connector can find the case but
lacks a document-download tool, offer the browser upload link.

## Google Drive

Use Claude's native Drive connector to list the folder the user explicitly
names. Call the listing the connector-visible set because Drive can silently
filter some items. Claim whole-matter coverage only when you can check it
against an authoritative source inventory.

## Dropbox

Use the user's connected source to list the folder they identify if its
tools support listing. For documents the user asks to add, follow the intake steps below.

## NemDocs alone

Resolve the workspace in NemDocs and list its files. Leave the external
matter ID empty for a new workspace. For records the user asks to add, follow the intake steps in `reference/organizing.md`.

## Adding documents from a connected source

List the source documents the user requested. A source listing, preview or
download link does not establish file handoff. Transfer from Google Drive
and CRM connectors is unverified. Check what the installed connector can
actually hand to Claude in this conversation.

Follow "Adding documents" in `reference/organizing.md`. Use
`nemdocs_receive_source_file` only when listed and the source connector
hands Claude an actual transferable file, for at most 50 files and about
500 MB total. For a larger batch, unavailable transfer or `-32021`, use
`nemdocs_get_upload_link` and ask the user to download the outstanding
files from the source and add them through the browser.
