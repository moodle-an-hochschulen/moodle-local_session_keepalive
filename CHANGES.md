moodle-local_session_keepalive
==============================

Changes
-------

### Unreleased

* 2026-12-31 - Align README.md and SECURITY.md with our organization's revised documentation standards.

### v5.3-r3

* 2026-11-16 - Docs: Update the description of the similar mechanism in Moodle core in the README, as the mentioned YUI module and AJAX script were removed from Moodle core in Moodle 3.8 already (see MDL-34498).
* 2026-11-16 - Improvement: Let the keepalive endpoint reject requests from guests and not-logged-in users as long as session keepalive is not enabled for them, so pages which were loaded before the setting was disabled stop their keepalive requests as well.
* 2026-11-16 - Improvement: Add a setting to control if session keepalive should also be active for guests and not-logged-in users. The setting is disabled by default. Please note that this changes the existing behaviour: Up to now, session keepalive was also active for guests and not-logged-in users. If you rely on that, please enable the new setting after the upgrade.
* 2026-11-15 - Bugfix: Support keepalive time slots which span midnight (i.e. where the end time is earlier than the start time). Up to now, session keepalive was silently never active with such a configuration. Such a time slot belongs to the weekday on which it starts.
* 2026-11-15 - Bugfix: Evaluate the configured keepalive weekdays and the keepalive time slot in the server timezone as documented, instead of in the timezone of the current user.

### v5.3-r2

* 2026-11-01 - Improvement: Guard against an undefined $USER->sesskey to avoid PHP warnings for not-logged-in users.
* 2026-10-31 - Improvement: Insert the keepalive JavaScript code with Moodle core's before_footer_html_generation output hook instead of abusing the *_extend_navigation() callback, so session keepalive is also active on pages which do not build the navigation.
* 2026-10-31 - Improvement: Log a debug message to the browser console when the session was kept alive successfully.
* 2026-10-31 - Bugfix: Return a valid JSON response from the keepalive endpoint as the client expects JSON.

### v5.3-r1

* 2026-10-05 - Prepare compatibility for Moodle 5.3.

### v5.2-r1

* 2026-04-20 - Prepare compatibility for Moodle 5.2.

### v5.1-r1

* 2025-10-26 - Prepare compatibility for Moodle 5.1.

### v5.0-r2

* 2025-10-15 - Make codechecker happy again
* 2025-10-15 - Tests: Switch Github actions workflows to reusable workflows by Moodle an Hochschulen e.V.

### v5.0-r1

* 2025-04-14 - Prepare compatibility for Moodle 5.0.

### v4.5-r1

* 2024-10-14 - Upgrade: Adopt changes from MDL-82183 and use new \core\output\html_writer
* 2024-10-14 - Upgrade: Adopt changes from MDL-81960 and use new \core\url class
* 2024-10-07 - Prepare compatibility for Moodle 4.5.

### v4.4-r1

* 2024-08-24 - Development: Rename master branch to main, please update your clones.
* 2024-08-22 - Upgrade: Replace deprecated Behat steps.
* 2024-08-20 - Prepare compatibility for Moodle 4.4.

### v4.3-r2

* 2024-08-11 - Add section for scheduled tasks to README
* 2024-08-11 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.3-r1

* 2023-10-20 - Prepare compatibility for Moodle 4.3.

### v4.2-r1

* 2023-09-01 - Prepare compatibility for Moodle 4.2.

### v4.1-r2

* 2023-10-14 - Add automated release to moodle.org/plugins
* 2023-10-14 - Make codechecker happy again
* 2023-10-10 - Updated Moodle Plugin CI to latest upstream recommendations
* 2023-04-30 - Tests: Updated Moodle Plugin CI to use PHP 8.1 and Postgres 13 from Moodle 4.1 on.

### v4.1-r1

* 2023-01-21 - Prepare compatibility for Moodle 4.1.

### v4.0-r2

* 2023-03-19 - Respect the sessiontimeoutwarning setting in the plugin settings description.
* 2022-11-28 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.0-r1

* 2022-07-12 - $.now() is deprecated, replace with Date.now()
* 2022-07-12 - Fix Behat tests which broke with Moodle 4.0
* 2022-07-12 - Prepare compatibility for Moodle 4.0.

### v3.11-r3

* 2022-07-10 - Add Visual checks section to UPGRADE.md
* 2022-07-10 - Add Capabilities section to README.md

### v3.11-r2

* 2022-06-26 - Make codechecker happy again
* 2022-06-26 - Updated Moodle Plugin CI to latest upstream recommendations
* 2022-06-26 - Add UPGRADE.md as internal upgrade documentation
* 2022-06-26 - Update maintainers and copyrights in README.md.

### v3.11-r1

* 2021-12-05 - Fix Behat tests which broke in 3.11
* 2021-10-26 - Prepare compatibility for Moodle 3.11

### v3.10-r3

* 2021-09-29 - Remove the deprecated print_error() function

### v3.10-r2

* 2021-02-05 - Make codechecker fully happy
* 2021-02-05 - Move Moodle Plugin CI from Travis CI to Github actions

### v3.10-r1

* 2021-01-09 - Prepare compatibility for Moodle 3.10.
* 2021-01-06 - Change in Moodle release support:
               For the time being, this plugin is maintained for the most recent LTS release of Moodle as well as the most recent major release of Moodle.
               Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.
* 2021-01-06 - Improvement: Declare which major stable version of Moodle this plugin supports (see MDL-59562 for details).

### v3.9-r1

* 2020-09-01 - Fixed broken Behat scenario due to upstream changes for modal dialogues.
* 2020-09-01 - Prepare compatibility for Moodle 3.9.

### v3.8-r1

* 2020-02-26 - Fix a behat test and added some details to the plugin settings page after the 'Extend session' popup was introduced upstream in MDL-34498.
* 2020-02-26 - Ship the simple Ajax endpoint sessionkeepalive_ajax.php with this plugin as it was removed upstream in MDL-34498.
* 2020-02-26 - Prepare compatibility for Moodle 3.8.

### v3.7-r1

* 2019-08-05 - Added Behat tests.
* 2019-08-05 - Prepare compatibility for Moodle 3.7.

### v3.6-r1

* 2019-01-23 - Check compatibility for Moodle 3.6, no functionality change.
* 2018-12-05 - Changed travis.yml due to upstream changes.

### v3.5-r1

* 2018-06-01 - Check compatibility for Moodle 3.5, no functionality change.

### v3.4-r2

* 2018-05-16 - Implement Privacy API.

### v3.4-r1

* 2017-12-21 - Check compatibility for Moodle 3.4, no functionality change.

### v3.3-r1

* 2017-12-12 - Check compatibility for Moodle 3.3, no functionality change.
* 2017-12-05 - Added Workaround to travis.yml for fixing Behat tests with TravisCI.
* 2017-11-08 - Updated travis.yml to use newer node version for fixing TravisCI error.

### v3.2-r4

* 2017-06-30 - Improvement: Add really short keepalive intervals - Credits to Alexey Lustin

### v3.2-r3

* 2017-05-19 - Bugfix: String in language pack didn't work for Moodle installed in subdirectories - Credits to David Mudrák
* 2017-05-29 - Add Travis CI support

### v3.2-r2

* 2017-05-19 - Bugfix: Plugin didn't work for Moodle installed in subdirectories - Credits to David Mudrák

### v3.2-r1

* 2017-04-25 - Initial version
