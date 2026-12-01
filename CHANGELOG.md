# Site pages (local_sitepages) changelog

## 0.2.2 (beta)
- Builder shell uses Moodle Templates + AMD (`mod_pagetiler/builder_boot`) instead of inline HTML/JS
- Cohort form options use a DB recordset (memory-efficient on large sites)
- Bundled with PageTiler 0.2.3

## 0.2.1 (beta)
- Bundled with PageTiler 0.2.1
- Marketplace ZIP English-only (other locales remain in monorepo for AMOS)
- Catalog preview API uses snake_case MoodleCatalogHelper methods

## 0.2.0 (beta)
- Maturity: beta (bundled with PageTiler 0.2.0)
- Pretty URL prefix setting (e.g. `/sites/slug`) with matching rewrite docs
- Per-page access: restrict to roles and/or cohorts (AND); guests ignored when limits set

## 0.1.1
- Add LICENSE.txt and README.md for distribution packaging

## 0.1.0
- Alpha: site pages, homepage / My courses overrides, optional PageTiler edit mode
