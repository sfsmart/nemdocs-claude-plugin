# Connecting and onboarding

## The first call

Call `nemdocs_connection_status` before any other NemDocs tool. It returns:

- `state`: `active` when the user can work, otherwise why not;
- `message`: what NemDocs says about this sign-in, starting with the account
  it is signed in as;
- `next_step`: what the user should do next. Relay it as given.

When `state` is `active`, continue with the user's request. Otherwise relay
the message and the next step, then stop using the other NemDocs tools until
the user says they have done it; then call `nemdocs_connection_status` again.

## What each state means

Every other NemDocs tool refuses with the same wording, so a refusal that
quotes one of these messages means the state below.

- `no_account`: the sign-in is not a user of any firm on NemDocs. NemDocs
  says: "This sign-in is not part of a law firm on NemDocs yet. Ask your
  firm's NemDocs administrator to add you, then try again." When the
  sign-in's email address already belongs to a NemDocs user, the status
  instead says how to connect that account; see "Connecting an existing
  NemDocs account" below. Relay the `next_step` as given.
- `account_inactive`: "Your NemDocs account is not active. Contact your
  firm's NemDocs administrator."
- `access_not_enabled`: "Claude access is not enabled for your NemDocs
  account. Ask your firm's NemDocs administrator to allow Claude access for
  you in NemDocs user management." The administrator turns on Claude access
  for that user in NemDocs; the same Claude connection then works without
  reconnecting.
- `platform_admin`: "This is a NemDocs platform administrator account.
  Connect Claude with a firm user account."

## Connecting an existing NemDocs account

For a `no_account` sign-in whose email address already belongs to a NemDocs
user, the status's `next_step` says how to connect that account, and while
NemDocs is not taking new firms its message says "This sign-in is not
connected to your NemDocs account yet." instead. Relay the step as given; it
is one of:

- "Sign in once at" the NemDocs web address "with this same Google or
  Microsoft account to finish connecting, then try again." The user has never
  signed in to the NemDocs web app.
- "Your firm's NemDocs account for you uses a slightly different email
  address. Contact NemDocs support at support@nemdocs.com to update it to
  match" the signed-in address ", then try again." The two addresses differ
  only in capital letters, which only NemDocs support can fix, not the firm's
  administrator.
- "You are signed in with a different Google or Microsoft account than the
  one your firm uses for NemDocs. Disconnect NemDocs in Claude and connect
  again with that account."
- "Contact your firm's NemDocs administrator to reactivate your account." The
  matching account is not active.
- "Disconnect NemDocs in Claude and connect again with a firm user account."
  The address belongs to a NemDocs platform administrator.

When the `next_step` only says to ask the firm's NemDocs administrator to add
them (or offers a new firm account) but the user says their firm already uses
NemDocs: if the message begins "Signed in as this account.", NemDocs could
not read the sign-in's email address to look for their account, so call
`nemdocs_connection_status` again in a moment. Otherwise no NemDocs user has
that address: either they connected Claude with a different Google or
Microsoft account than the one their firm uses for NemDocs (they disconnect
NemDocs in Claude and connect again with that account), or their firm's
NemDocs administrator has not added them yet.

## Requests for a new firm account

Only the status decides whether a new firm can be requested. Do not offer or
call `nemdocs_request_firm_account` unless `nemdocs_connection_status` itself
offers to request a new firm account in its `next_step`. While NemDocs is not
taking new firms, the tool answers "New firm requests are not open yet."; relay
that and the advice to ask the firm's NemDocs administrator.

When the status does offer it and the user wants it:

1. Tell the user that a valid email address and phone number are required,
   and that NemDocs will call or text them to verify the request before
   approving it.
2. Collect the firm name, the user's full name and their phone number.
3. Read all three back and get the user's confirmation.
4. Call `nemdocs_request_firm_account`. The email address comes from the
   sign-in; never ask for it.
5. Relay the reply. The user can ask you for the status any time; call
   `nemdocs_connection_status` to answer.

Never submit a request for someone who already belongs to a firm, and never
submit one the user did not confirm.
