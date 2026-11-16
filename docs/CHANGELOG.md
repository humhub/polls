Changelog
=========

1.6.0 (Unreleased)
------------------
- Enh: Core `StreamEntryResponse` and `Icon` instead of the deprecated `stream` and `ui` module classes
- Enh: Tabler icons for the poll type, the answer buttons and the close button

1.5.2 (October 13, 2026)
------------------------
- Fix: Refined poll update handling
- Fix #178: Polls could be voted on after closing; REST vote actions ignored poll access rights; Voter list was exposed for polls with hidden results; Missing polls caused a 500 error on edit and close

1.5.1 (July 23, 2026)
---------------------
- Fix #175: Error creating installer sample content (comment no longer uses removed `object_model`/`object_id` properties)

1.5.0 (June 5, 2026)
--------------------
- Enh #174: Update for HumHub 1.19

1.4.6 (Unreleased)
------------------
- Fix: Refined poll update handling

1.4.5 (February 27, 2026)
1.4.5 (Feburary 27, 2026)
-------------------------
- Fix #173: Alignment on large screens and Enterprise Theme

1.4.3 (February 26, 2026)
-------------------------
- Enh #164: Convert swagger docs to OpenAPI 3.0
- Fix #167: Various visual issues since BS5
- Fix #172: Labels encoding (see [migration guide](https://github.com/humhub/humhub/blob/master/MIGRATE-DEV.md#version-1181))

1.4.2 (November 11, 2025)
-------------------------
- Fix #161: Fixed `weary-emoji` in installer example content

1.4.1 (November 11, 2025)
-------------------------
- Enh #148: Migration to Bootstrap 5 for HumHub 1.18
- Enh #159: Implemented `module-coding-standards`
- Fix #156: Fix database format of the poll question column

1.3.10 (July 30, 2025)
---------------------
- Enh #152: Use content ID in the "Custom Pages" extension
- Fix #153: Anonymous badge wrong color

1.3.8 (June 30, 2025)
---------------------
- Enh #142: Reduce translation message categories
- Enh #143: Enable the feature to move a content to another space
- Enh #145: Updated wording for clarity
- Enh #151: Extension for module "Custom Pages"

1.3.6 (September 13, 2024)
--------------------------
- Enh #137: Use PHP CS Fixer
- Fix #141: Fix visibility of the creating form for administrator

1.3.5 (June 18, 2024)
----------------------
- Fix #129: Fix memory usage on integrity check
- Fix #136: Fix wall stream horizontally scrollable

1.3.4 (November, 10, 2023)
--------------------------
- Enh #127: Tests for `next` version
- Fix #128: Remove unused events from config

1.3.1 (May 26, 2023)
--------------------
- Fix #123: Fix double insertion of answers

1.3.0 (May 1, 2023)
-------------------
- Fix #122: Hard delete records on disable module

1.2.2 (Unreleased)
-------------------------
- Fix #117: Fix responsive layout bug

1.2.1 (December 21, 2022)
-------------------------
- Enh #113: Update translations 

1.2.0 (December 12, 2022)
-------------------------
- Enh #113: Update single item wording from `Question` to `Poll` 
- Enh #113: Changed module icon to `bar-chart` 


1.2.0-beta.2 (November 21, 2022)
-------------------------------
- Enh #101: Improved Content Form Support


1.2.0-beta.1 (November 7, 2022)
-------------------------------
- Enh #101: Implemented new HumHub v1.13 Content Form Support


1.1.1 (November 7, 2022)
------------------------
- Enh #99: Remove deprecated checkbox "regular" style
- Enh #86: Add REST API Support
- Enh #5274: Deprecate CompatModuleManager
- Fix #91: Added separator for concatenated search attributes
- Fix #93: Fixed sample data for galera compatibility
- Enh #95: Allow update content topics
- Enh #96: Change icon in sidebar menu
- Fix #10: Fix yii console Help without installed Rest module
- Fix #107: Make field "Question" mandatory


1.0.1 (February 5, 2021)
------------------------
- Enh #4670: Enable default permissions
- Fix #77: Make permission settings translatable
- Enh #80: Exclude from Mail Summary (Activity)
- Fix #82: Fix install sample content


1.0.0 (November 30, 2020)
---------------------
- Enh #71: Wall Stream Layout Migration (HumHub 1.7+)
- Enh: Rename the attribute "Question" to "Description"
- Enh: Add an attribute "Question" as simple short text


0.9.20 - October 16, 2020
-------------------------
- Enh #15: Implement user profile polls
- Fix: Poll create form rendered for users without create poll permission
- Enh #56: Use of new richtext editor in poll question
- Fix #50: Poll stream filter not working
- Chng: Updated min HumHub min version to 1.6

0.9.19 - October 16, 2019
-------------------------
- Fix: 1.4 compatibility removed deprecated content usage
- Enh: 1.4 csp nonce support
- Enh: Raised minimum HumHub version to 1.3 


0.9.18 - June 17, 2019
-----------------------
- Enh: Updated translations
- Enh: Updated docs


0.9.17 - November 07, 2018
--------------------------
- Fix: Empty answer submission not intercepted


0.9.16 - July 25, 2018
-----------------------
- Fix: #49 Added stream topic filter for HumHub >= v.1.3


0.9.15 - July 25, 2018
-----------------------
- Fix: Closing polls removing answers


0.9.14 - July 13, 2018
-----------------------
- Fix: #39 Saving poll after removing all old answers failed


0.9.13 - July 2, 2018
-----------------------
- Fix: PHP 7.2 compatibility issues


0.9.12 - 17 April, 2018
------------------------
- Enh: Updated translations


0.9.11 - 12 April, 2018
------------------------
- Enh: Added `Hide results until poll is closed?` option.
