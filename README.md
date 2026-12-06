# NemDocs

NemDocs is the document and evidence system law firms use for their matters;
this plugin is for law firms already using NemDocs.
This plugin connects Claude to NemDocs and teaches Claude how to work with it:
finding a matter's documents, answering questions with quotes and page
citations from the firm's own files, preparing chronologies and extraction
reports, and keeping matter contacts up to date.

It contains:

- the NemDocs connector, `https://api.nemdocs.com/evidence/mcp`;
- the NemDocs skill, which explains how to use the connector's tools safely.

## Who can use it

The plugin is for people at law firms that already use NemDocs. Each
person signs in with the Google or Microsoft account their firm uses for
NemDocs, and their firm's NemDocs administrator must allow Claude access for
them. Claude then sees exactly what that person can see in NemDocs, nothing
more. It needs a paid Claude plan and works in Claude on the web, the Claude
desktop app and Cowork; Claude Code is not supported.

## Connecting

1. Install the NemDocs plugin in Claude. On Team and Enterprise plans, an
   organization Owner first makes it available.
2. On the plugin's Connectors tab, click **Connect** and sign in with your
   firm's Google or Microsoft account.
3. Ask Claude something about one of your matters, for example "What are the
   dates of treatment in the Smith matter?"

If Claude says your account is not set up, follow its advice: usually your
firm's NemDocs administrator needs to add you or allow Claude access for you,
or you need to sign in to the NemDocs web app once with the same account.
For setup, administrator steps, troubleshooting and the network settings for
downloading evidence, see [NemDocs for Claude help](https://app.nemdocs.com/help/claude).

## Disconnecting

Disconnect NemDocs in Claude at any time. Your firm's NemDocs administrator
can also turn off Claude access for you, which takes effect on Claude's next
request. Disconnecting does not delete anything in NemDocs.

## What you can do

- Generate structured data from tens of thousands of pages of medical
  records.
- Ask detailed questions about specific matters with dense, complex case
  files.
- Get answers to specific, complex questions across tens of thousands of
  pages of records, with verbatim, highlighted evidence bundles for human
  review.
- Generate custom medical chronologies and narrative summaries that fit your
  needs, instead of relying on a generic template.

## What it can change

Besides reading, NemDocs' tools can make these changes for the signed-in
person, only within what their NemDocs role allows:

- create projects, matters and folders, create and edit extraction schemas,
  add files to a matter, and make Word and Excel files from answers;
- add, edit and delete matter contacts, set a matter's injured party, and
  assign or remove contact roles;
- delete files and folders (deleting a folder deletes its files);
- process a file again, which NemDocs charges for again, and run extraction
  reports;
- cancel a question NemDocs is still answering.

Someone whose sign-in is not yet part of a NemDocs firm can also send NemDocs
a request to open an account for a new firm, which notifies NemDocs staff.
None of the tools publishes anything, takes payment, or changes who can access
NemDocs. Claude asks before it deletes anything, creates a project or matter,
processes a file again or sets the injured party.

## Data it sends

The plugin contains no code and keeps no data of its own; its only connection
is the NemDocs connector at `https://api.nemdocs.com/evidence/mcp`. When you
ask about a matter, Claude sends your request to NemDocs, signed in as you,
and NemDocs returns the answers, citations, document details and files you
asked for. Claude moves files with its own code execution, over short-lived
links to NemDocs' file storage at
`nemdocs-prod-us-east-1-client-data.s3.amazonaws.com`. If you ask Claude to
bring in a matter's files or people from another app your firm has connected
to Claude, Claude sends that app the matter details you give, through that
app's own connector, and copies what you choose into NemDocs; NemDocs never
contacts those apps.

## Privacy

The plugin reads and changes only what the signed-in person can see
in NemDocs, and only when they ask. NemDocs' privacy policy:
https://app.nemdocs.com/privacy-policy

## Support

Email support@nemdocs.com.
