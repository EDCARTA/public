# EDCARTA Platform Changelog

All notable changes to the EDCARTA project management platform will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.14.0] - 2026-12-28

This release adds a new Internal role for EDCARTA employees, who can work on the courses they are contracted for and the projects they have tasks in. It also lets course descriptions be formatted with a rich text editor.

### Added

- New Internal user role for EDCARTA employees. System administrators can add Internal users from the Users page. Internal users see only the Courses and Project Management tabs, and their Courses list shows only the courses they have a contract for.
- Internal users can open any course in a project they work on. Courses they are not contracted for open as view-only with a notice at the top, and only contracted courses can be edited. The project's course list shows which courses are editable and which are view-only.
- Internal users have an account filter in the top bar that narrows the Courses and Projects lists to one account. It starts on "All accounts".
- A new "Send invitation" switch on the Add Contract form (system administrators). It is on by default and, when on, the contract amount is required. For Internal users it is locked off: their contract is accepted automatically and has no amount.
- Tasks in Project Management now link to their course. On a project's task board and on the Project Management Tasks page, the course name opens that course's Tasks tab, and the task page has a new "Open course tasks" link next to the Course field. Tasks without a course have no link.
- The course description on the Course Details page now uses a rich text editor, so it can hold formatted text such as bold, lists, links, images and tables. This is useful for recording details that have no field of their own, for example the weighted grading categories of a course.

### Fixed

### Changed

- Users who have multi-factor authentication enabled now stay signed in for longer. Users without it are still signed out after 24 hours.

### Removed

## [1.13.0] - 2026-10-11
 
This release adds new ways to plan and organize project work, improves file handling, and makes a number of usability improvements.

### Added

- Tasks can now have a start date in addition to a due date. It can be set when a task is created and on the task detail page, and a start date cannot be later than the due date.
- Courses have a new Tasks tab (system administrators, account managers and account members) that shows the tasks linked to the course in any project, either as a Kanban board or as a Gantt chart. From the course a task's name, description, status and checklist can be updated and comments can be added; everything else is still done in the project.
- The Tasks page of a project now has a Gantt chart view next to the Kanban board. Use the Board and Gantt buttons to switch between them. The chart shows each task over time, from its start date to its due date, and the search, owner and course filters apply to both views.
- Files attached to an account or a project can now be previewed. A new Preview button next to Download opens the file in a new browser tab, where PDFs, images and other files the browser can display are shown directly.
- Images and videos in course content can now be aligned left, center or right using the editor's alignment buttons.
- Projects can now be pinned with a star button in a new Actions column of the projects table. Pinned projects stay at the top of the table, and your pins are saved in your browser, so they are not shared between devices.
- When adding a course to a project and duplicating the tasks of another course, checklist items can now be copied too, using the new "Include checklist items" option. Copied items start as not completed.
- Files can now be attached to project tasks. A new Files section below the checklist on the task page lets you upload files, preview and download them, edit their descriptions and delete them.
- Checklist items on a project task can now be reordered by dragging them with the handle next to each item. Items can be moved within the open items and within the completed items, and the new order is saved.

### Fixed

### Changed

- The platform web app is no longer available on mobile web browsers. Phones, and any browser window narrower than 600 pixels, now see a message asking users to open the platform from a desktop or laptop computer.
- On a project task, a checklist item that is marked complete now moves to the bottom of the checklist, and moves back up if it is marked incomplete again.
- Tasks duplicated from another course when adding a course to a project now appear below the existing tasks, in the same order as the originals.

### Removed

## [1.12.1] - 2026-10-10

This version aligns the minimum password requirements with other EDCARTA resources such as Office 365. Passwords must now consist of 8 or more characters, including one upper case letter and one number. It also addresses dependency vulerabilities identified by GitHub Dependabot.

### Added

- Feedback is given to a user if a new password entered does not conform with the new standard.

### Fixed

### Changed

- Creating a password now requires 8 or more characters, including one upper case letter and one number.

### Removed

## [1.12.0] - 2026-09-08

The current release is focused on adding MFA to the user login workflow. It also addresses dependency vulerabilities identified by GitHub Dependabot.

### Added

- The user details page (admin access only) now includes a toggle for enabling MFA
- The users table (admin access only) now includes a column for MFA status
- When a user has MFA enabled, when they login they are presented with a MFA code input box in addition to the password input box
- When a user has MFA enabled, a login attempt triggers an email that includes an MFA code

### Fixed

### Changed

### Removed

## [1.11.2] - 2026-08-31

This release was focused on resolving dependency findings generated by GitHub Dependabot and the Qualys vulnerability scanner. There were no new features or fixes.

### Added

### Fixed

### Changed

### Removed

## [1.11.1] - 2026-07-29

This release was focused on resolving dependency findings generated by GitHub Dependabot. There were no new features or fixes.

### Added

### Fixed

### Changed

### Removed

## [1.11.0] - 2026-07-21

This release introduced a security feature and added some minor UI improvements.

### Added

- A user that submits 3 failed login attempts is now locked out of the platform and can only have access restored by a sys admin
- A new gantt view for projects
- Included task status in My Tasks table view
- User enabled flag can now be directly set by a sys admin (used to reset access after a lockout)

### Fixed

### Changed

### Removed

## [1.10.0] - 2026-06-17

This release was focused on incremental improvements to the project management module and other general updates.

### Added

- Visual indiciation of projects coming due within 3 days
- Tasks can now have comments
- Tasks can be duplicated
- Removed character limit on project notes
- Added task checklists
- Added My Tasks page
- Enhancements to project filters
- Invited users can now access private projects

### Fixed

- Long project names no longer result in an unintended indentation in the projects table view
- Cleared due date on project tasks no longer shows as late on kanban

### Changed

### Removed

## [1.9.0] - 2026-06-01

This release was focused primarily on enhancements to projects and tasks.

### Added

- Projects can now be marked private
- Email notifications when tasks are assigned to a user
- Email notifications when a project note has been added
- Tasks can be reordered
- Accounts can now have files

### Fixed

- Question details text no longer exceeds the textbox boundary and becomes scrunched, making it difficult to read.

### Changed

### Removed

## [1.8.0] - 2026-05-18

This release added task management to the web app.

### Added

- New projects pages
- New tasks pages

### Fixed

- Long quiz questions now longer cause input boxes in quizzes to expand horizontally

### Changed

### Removed

## [1.7.0] - 2026-04-21

This release was focused on backend infrastructure changes. No new features were added.

### Added

### Fixed

### Changed

### Removed

## [1.6.0] - 2026-03-26

This release was primarily focused fixing issues found in the quizzes and test implementation.

### Added

- Answer textbox will expand to accomodate more text
- Warning on unsaved test configuration
- Enhanced the rich text editor within content blocks to support adding video links

### Fixed

- Limit number of correct choices to 1 for multiple choice questions
- Limit number of correct choices to 1 for true/false questions
- Fixed multiple formatting issues when reducing browser size
- Course guide no longer fails to generate when video is used in rich text editor

### Changed

### Removed

## [1.5.0] - 2026-02-02

This release was primarily focused on adding support for quizzes and tests.

### Added

- New questions page
- New tags page
- A default program is now set when a new course is created
- New quiz page
- New tests page

### Fixed

- Super admins are now able to login to the standard platform UI
- Course points cannot be set to value less than 0
- Selecting a rich text editor formatting option in quiz notes no longer triggers quiz submission

### Changed

### Removed

## [1.4.0] - 2025-11-20

This release consisted primarily of infrastructure changes needed to adapt to the recent introduction of Cloudflare. No new features were added.

### Added

### Fixed

### Changed

### Removed

## [1.3.0] - 2025-11-13

### Added

- Available templates can be retrieved and displayed in a list when creating a course (instead of a textbox input)
- Added Context text input box for the Course entity
- Modified course guide generator to ignore instructor guide content
- Course guide generator now produces instructor guide document (if content is present)

### Fixed

- Various minor UI fixes and improvements

### Changed

### Removed

## [1.2.0] - 2025-10-10

### Added

- Courses can be created from a template
- Modules can be deleted
- The label previously named "Carnegie Hours" has been changed to "Hours" wherever it appears in the course editor

### Fixed

- Various minor UI fixes and improvements

### Changed

### Removed
