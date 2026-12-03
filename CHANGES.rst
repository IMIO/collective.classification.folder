Changelog
=========

2.0.0 (unreleased)
------------------

- Migrated to Plone 6.2 (Python 3 only, Plone 4 support dropped), based on the work started by @anuyens, @fngaha
  and @sgeulette on `plone6`.
  [anuyens, fngaha, sgeulette, chris-adam]
- Replaced the autocomplete and select2 widgets with the Plone select2 widgets (`AjaxSelect`).
  [chris-adam]
- Single `default` profile, upgrade steps removed.
  [chris-adam]
- Fixed the `services_in_charge` / `services_in_copy` named vocabularies.
  [chris-adam]
- Removed the select2 pattern class from the folders widget display (mockup "query function not defined" error).
  [chris-adam]
- Dropped support for Python 3.10.
  [chris-adam]


1.3.1 (2026-08-14)
------------------

- Added a commit_every parameter visible for zope admin to handle intermediate transaction commit.
  [sgeulette]
- Made internal_reference_no required on classification folder
  [chris-adam]

1.3.0 (2026-05-29)
------------------

- Do not reindex ClassificationFolderSort when deleting.
  [sgeulette]
- Do not display html in size warning
  [chris-adam]

1.2.2 (2025-02-10)
------------------

- Corrected translation.
  [sgeulette]

1.2.1 (2024-09-18)
------------------

- Updated following collective.eeafaceted.z3ctable modifications.
  [sgeulette]
- Don't create wheel.
  [sgeulette]

1.2.0 (2024-09-17)
------------------

- Added treating_groups title in folders vocabulary.
  [sgeulette]
- Stored EMPTY_STRING in classification_categories and classification_folders index values when no value.
  So it is possible to search on.
  [sgeulette]

1.1.3 (2024-04-17)
------------------

- Set maxRssults to 50 to enlarge folders selection behavior search results.
  [sgeulette]

1.1.2 (2024-04-12)
------------------

- Do not update folder children when modify event is ContainerModifiedEvent.
  [sgeulette]

1.1.1 (2024-02-26)
------------------

- Corrected `on_will_move` to avoid error on delete.
  [sgeulette]
- Removed `collective.z3cform.chosen` dependency.
  [sgeulette]
- Removed folder rename restriction (now well handled in iconifiedcategory).
  [sgeulette]
- Added INextPrevNotNavigable on folder classes (in zcml).
  [sgeulette]

1.1.0 (2024-02-19)
------------------

- Corrected tests.
  [sgeulette]
- Corrected bug in indexer when the stored folders cannot be seen by the current user.
  [sgeulette]
- Used imio.annex product so it is possible to add categorized annexe in folder and subfolder.
  [sgeulette]
- Added `yesno_value` index to store archived value and possibly use it in a faceted widget.
  [sgeulette]
- Added `state_filesize` column in `FolderFacetedTableView`.
  [sgeulette]
- Removed fixed created sorting on IClassificationFacetedNavigable.
  [sgeulette]
- Defined sort_index on subfolder column.
  [sgeulette]
- Avoided folder rename
  [sgeulette]

1.0.2 (2023-11-28)
------------------

- Added `collective.classification.folder.vocabularies:folder_portal_types` vocabulary to be used in faceted criteria.
  [sgeulette]
- Added separate ClassificationFolder title and ClassificationSubfolder title columns.
  [sgeulette]

1.0.1 (2023-09-08)
------------------

- Removed python_requires causing problem to download from pypi.
  [sgeulette]

1.0.0 (2023-09-07)
------------------

- Set really `classification_categories` field on folders as not mandatory
  [sgeulette]
- Set `treating_groups` field as required
  [sgeulette]

1.0a2 (2023-07-20)
------------------

- Set `classification_categories` field on folders as not required
  [sgeulette]

1.0a1 (2023-03-29)
------------------

- Initial release.
  [mpeeters, sgeulette]
- Replaced collective.z3cform.chosen widget by collective.z3cform.select2.
  Must remove "chosen" packages in next release.
  [sgeulette]
