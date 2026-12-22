# Firefox.com Kazakh translation review

## Compare and translate

- Edit Kazakh resources in `translation/` in place. Match each resource to the same relative path in `source/` and read the English translator comments.
- Compare entry keys across the requested scope, including files untouched by the latest sync. Use Python's `fluent.syntax` for Fluent messages and terms.
- Translate source-only entries into Kazakh. Insert each entry with its relevant source comments beside the corresponding entries in English source order. If the entire Kazakh file is absent, check whether the path belongs to the Pontoon catalog and whether the download succeeded before creating the localized file. Flag any catalog mismatch or obsolete resource for review.
- For an existing key, review changes in English meaning and add any missing value or attribute in the same entry. Check Fluent values, attributes, and select variants together. When a sync reverts a reviewed translation, compare the previous wording with the current English entry before restoring it. Leave unrelated translations intact.
- Work in batches of 50 entries, ordered by relative path and then English source order. Count each message or term once.

## Style and verification

- Follow `../translate/data/locales/kk/rules.md` and `../translate/data/locales/kk/glossary.po`. Use «Интернет» for “Internet”, «веб» for the Web, «мәселелерді шешу» for general troubleshooting, «адрес» for “address”, «курсор» for “cursor”, and «қол жеткізу» for the verb “access”. Use «өшіру» for “remove” and «сөндіру» for “disable”.
- Preserve IDs, variables, markup, printf placeholders, escapes, and significant line breaks. Keep UTF-8 and LF line endings. Check that localized access keys occur in their labels where applicable.
- Parse the edited Fluent files with `fluent.syntax`. Verify the inserted entries have the required fields and placeholders, check for duplicate keys, and run `git diff --check -- translation/`. Report any remaining missing entries and the last entry reviewed when work is incomplete.
