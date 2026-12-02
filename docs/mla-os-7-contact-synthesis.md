# MLA_OS_7 contact synthesis
Build a reviewable CRM import from Google Contacts backups, Apple Contacts vCards, historical firm contact exports, and correspondence evidence from archived Gmail. Use synthetic fixtures in this repository. Process authorized source files in a private workspace.

1. Inventory each export with source, date, and checksum. Keep original records and assign stable source IDs so repeated imports are idempotent.
2. Normalize names, email addresses, organizations, phone numbers, and labels. Retain original values and field-level provenance.
3. Extract correspondents from Gmail sender and recipient headers first. Use signatures only for missing fields. Exclude automated senders and distribution lists from automatic person creation.
4. Match exact verified identities first. Queue shared inboxes, name-only matches, conflicting employers, and ambiguous duplicates for review. Preserve historical affiliations.
5. Preview proposed additions and merges. Export approved records with a merge audit and rollback mapping. Validate counts, sampled matches, repeat imports, and reversibility before CRM writeback.