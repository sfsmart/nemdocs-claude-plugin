# Matter contacts

NemDocs keeps a short list of people for each matter: the injured party
(the firm's client), attorneys, representatives and others. These contacts
are records about people, not NemDocs users; adding a contact gives that
person no access to anything. They live in NemDocs itself, whatever other
system the firm uses (see "The firm's other systems" in `organizing.md`).

## Reading

- `nemdocs_list_workspace_contacts`: everyone on the matter.
- `nemdocs_get_workspace_contact`: one person.
- `nemdocs_get_injured_party`: the matter's injured party, if one is set.
- `nemdocs_list_contact_roles`: who holds which role.

Show only the details the user asked for; contact records hold personal
information.

## Changing

An explicit request in the current turn authorizes the contact changes it
plainly implies. Get a yes naming the person and action before deleting a
contact, removing a role or assigning the injured party. Assign the injured
party only to the person the user identifies. Never infer that role from a
billing contact, guardian or matter title.

- `nemdocs_create_workspace_contact`: add a person. Fields: `first_name`,
  `last_name`, `gender`, `date_of_birth` (YYYY-MM-DD), `preferred_language_code`,
  `mobile_phone`, `other_phone`, `email`, `current_address`, `prior_address`,
  `prior_last_name`, `prior_last_name2`. An address has `street`, `city`,
  `state`, `zip_code` and `country`; a new address needs at least city, state
  and ZIP code. Include only what the user gave you or asked you to copy
  from their connected source.
- `nemdocs_update_workspace_contact`: change a person. Pass the contact's
  current `version` as `expected_version`. If NemDocs reports a conflict,
  someone else changed the record: get it again, show the user what changed,
  and ask before trying again.
- `nemdocs_upsert_injured_party`: set or update the matter's injured party,
  with the same fields. Call `nemdocs_get_injured_party` first. If one exists,
  pass its current `version` as `expected_version` and handle a conflict as
  for any update; if none exists, leave `expected_version` out, because
  NemDocs refuses it when creating. Incomplete records are fine.
- `nemdocs_assign_contact_role` and `nemdocs_remove_contact_role`: the roles
  are ATTORNEY, INJURED_PARTY, REPRESENTATIVE and OTHER. When removing a role,
  the user's confirmation names the contact and the role to remove.
- `nemdocs_delete_workspace_contact`: only after the user explicitly confirms
  deleting that named person in the current turn. Pass `confirm_delete`.
  Deleting the injured party also needs `confirm_injured_party_delete`. If
  NemDocs refuses a delete, relay its reason.

Never ask for, store or repeat a Social Security number.
