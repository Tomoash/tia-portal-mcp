---
name: tia-translate-texts
description: "Use when the user wants to translate a TIA project (alarms, comments, HMI texts) into another language, optionally with a company glossary."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Translating project texts

1. `tia_get_status` – write mode must be unlocked. Add the target language with `tia_project_add_language("de-DE")`.
2. `tia_export_project_texts(…\\texts.xlsx, target_lang="de-DE")` (TIA V21 can filter `categories` and `devices`).
3. Repeat `tia_texts_translation_batch(xlsx_path, target_lang, offset=…, glossary=…)` in batches (150 texts) and write
   the translations with `tia_texts_apply_translations(xlsx_path, target_lang, {id: translation})`; continue with
   `next_offset`. Keep the glossary terminology, placeholders (@1%s@, `<field…/>`, HTML) and the length of button texts.
4. `tia_texts_stats(xlsx_path)` – what is still missing. Show the user a summary.
5. Only after consent `tia_import_project_texts(xlsx_path)`. It changes texts in the whole project and no snapshot is
   taken for texts – recommend a project archive first. `verify=True` shows what TIA did not overwrite (library and
   protected types).
