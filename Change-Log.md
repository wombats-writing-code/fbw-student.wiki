This page tracks the changes to the student app, made since August 2017, many of which are for accessibility. Note that many of the actual code changes are in the [fbw-platform-common repository](https://github.com/wombats-writing-code/fbw-platform-common), but are included here for ease of comprehension.

# Tagged releases
These can be found on the [release](https://github.com/wombats-writing-code/fbw-student/releases) page for this repository. They include tagged code releases for version control.

## 2017.08.r1
This is the [last release](https://github.com/wombats-writing-code/fbw-student/releases/tag/2017.08.r1) prior to any accessibility changes. It included the following changes:

### Added
* Some of the `spec` test files were not getting run; added those back and fixed them. Specifically `getStudentResult`, `authenticateGuest`, and the component tests.

### Fixed
* (instructor) Launching phase II works, when more than one phase II present.
* (instructor) Viewing individual student results for phase I and phase II works.
* (instructor) Correctly show all "failing" outcomes.
* (instructor) Automatically creates users for all students enrolled in the class (so they show up in the grade tables).

* Guest login button only activates when a valid username is typed into the box.
* Login screen scrolls vertically (so low-resolution devices can use guest login).
* Refactor guest login identifiers to avoid collisions (when guest users got logged in as an existing guest).

## 2017.08.r2
This is the [first attempt](https://github.com/wombats-writing-code/fbw-student/releases/tag/2017.08.r2) at including some minor accessibility changes, and it was deployed on production for Fall 2017 on August 25, around noon EDT. It included the following changes:

### Added
* Alt-text on the target carousel icons.
* Alt-text on the target / waypoint icons on the left of each question.
* Alt-text for the Fly-by-wire "home" link.
* `Hide / expand question` text next to the question card toggle.
* Empty alt-text for the Fly-by-wire "home" image.
* Increase all font-sizes on the main page (not login page) to 16pt.
* `Goal: ` label to the goal for teach question.
* Help button that opens the guide.

### Changed
* Removed italic fonts for the next question cue and goal texts.
* `Target` replaced with `Goal` throughout.

## 2017.09.r1
This update was released on [September 22](https://github.com/wombats-writing-code/fbw-student/releases/tag/2017.09.r1), around 9:30am EDT. It includes many fixes for accessibility, as well as progress information for the students. Changes include:

### Added
* Alt-text for the checkmark / red X next to the choices.
* Alt-text for the screenshots in the help guides.
* `aria-expanded` attribute on the toggle question card button.
* `aria-label` on the solution group, to quickly announce correct / incorrect.
* Bottom border to indicate the selected directive and targets.
* Correct / Incorrect text above the solution text.
* Document `title` that accurately describes each route, with `aria-live` announcement on load of new page.
* Focus ring outline for all links / buttons / MathJax menus.
* Focus ring on login page links / buttons / inputs.
* Focus ring on logout page link.
* Focus ring should automatically disable after the first click, when using a mouse, but appear when using tab / keyboard navigation.
* Improve the focus ring contrast in the nav bar.
* "More" indicator so that student knows there is more stuff at the bottom of the screen, so they scroll down.
* More padding below the `submit` button, so it is not on the edge of the screen.
* More descriptive `aria-label`s for the directive and target carousels, so it includes information about the number of questions remaining and tried / achieved status.
* New column "Goals Achieved" in the instructor app.
* "Pick a new goal" link at the bottom of the last target question route.
* Show the focus ring for the directive and target carousels.
* Skip-link that goes to the main content (the active question).
* Skip links back to the top of the page (directive carousel and target carousel), at the bottom of each route.
* Transcripts for the help guide videos

* Progress bar at the top of each mission
* Modal that appears when you finish a mission, with the overall score (also appears on closed missions)

### Changed
* After selecting a choice, the focus does not automatically go to the `submit` button. This works better with screen readers.
* After submitting a response, ~~the focus goes to the solution box, instead of the next question's first choice. Note that this also affects the scroll -- instead of scrolling all the way to the bottom of the page, the viewport stops with the solution box at the top.~~ Disabled all the auto-focus / scrolling. Currently, after submitting a response, focus remains where it was originally. The user is responsible for scrolling / moving down to the solution box and the next question.
* `aria-label` for the hide / expand control to just say "toggle the choices and solution".
* `Hide / expand question` now says `hide / show choices`.
* Help button is now a link, which is semantically more correct.
* Remove the `a`, `b`, `c`, `d` labels
* The "-- of 3" now says "Unfinished (3)".
* `Tried` and `Achieved` badges on the directive carousel are now styled text, instead of images.
* "Try next goal question" link text changed to instruct students to pick a different goal question, and scrolls back to the target carousel instead of auto-magically selecting the next goal question (confusing for screen readers).
* Use radio buttons for the choices instead of the custom widget.
* Use `fieldset` and `legend` for the question text & radio buttons.
* Wording in `NextCue.js`; removed `Not quite` from the cues.

### Completed TODOs

* ~~Need to test with kurzweil~~  Done -- reads okay.
* ~~Change the skip-link text to say "skip to active question" instead of just main content?~~ Don't do this, because the `skip to main content` is on the select-course and select-mission pages, too, so changing the text would be confusing.

## 2017.09.r2
[This release](https://github.com/wombats-writing-code/fbw-student/releases/tag/2017.09.r2) was pushed out on September 28, 2017 around 11am EDT. It includes the following minor fixes:

### Added
* (instructor) Ability to move outcomes up / down when editing a mission. **SHOULD NOT** edit a mission that students have seen, as this will break the student experience.

### Fixed
* Allow for one-word guest usernames (Phase II mission description, Nav bar, and student Home screen all relied on this).

## 2017.10.r1
[This small update](https://github.com/wombats-writing-code/fbw-student/releases/tag/2017.10.r1) shows the start time and deadline minutes on the "missions" page. It was pushed out on October 6, 2017 around 9am EDT.

### Changed
* Show hour and minutes, instead of just the hour, for each mission's start time and deadline.

## 2017.11.r1
[This update](https://github.com/wombats-writing-code/fbw-student/releases/tag/2017.11.r1) uses a scoped `fbw-platform-common` library and also generates the correct JWT tokens to talk to an updated backend. It was pushed out on November 14, 2017 around 9am EST.

[Also includes an update of the instructor app](https://github.com/wombats-writing-code/fbw-instructor/tree/01489fd5e95a199b0d23fee79792d0eed9230ebf).

### Changed
* Updated `fbw-platform-common` to be compatible with updated backend.

## 2018.01.r1
[This small update](https://github.com/wombats-writing-code/fbw-student/releases/tag/2018.01.r1) updates the help video links and transcripts. It was pushed out on January 11, 2018 around 2pm EST.

## 2018.01.r2
[This small update](https://github.com/wombats-writing-code/fbw-student/releases/tag/2018.01.r2) includes a route for the introduction video, so it can include subtitles and a transcript. It was pushed out on January 12, 2018 around noon EST.

## 2018.05.r1
[This update](https://github.com/wombats-writing-code/fbw-student/releases/tag/2018.05.r1) includes the MathJax a11y plugin to enable better screenreader support. It was pushed to production on May 16, 2018 around 9:15 am, EDT.

## 2018.07.r1
[This update](https://github.com/wombats-writing-code/fbw-student/releases/tag/2018.07.r1) includes the following changes:

* Shows all Fly-by-Wire sections, including the past ones.
* New guest registration / login system, relying on e-mail.
* Rename things to Attempt 1 and 2.
* Tried -> Completed.

This was pushed out to production on July 9, 2018 around 10am EDT.

## 2018.08.r1
[This update](https://github.com/wombats-writing-code/fbw-student/releases/tag/2018.08.r1) includes a hardcoded exception for Accounting 121, section 201 to show up in the course list for Fall 2018 only.

This was pushed out to production on August 6, 2018 around 8:30pm EDT.

## 2018.12.r1

[This update](https://github.com/wombats-writing-code/fbw-student/releases/tag/2018.12.r1) includes a hardcoded exception for Accounting 121, section 201 to show up in the course list for Spring 2019 only.

This was pushed out to production on ~December 13, 2018 around 8:20pm EDT~ January 12, 2019 around 5:25pm EDT.

## Work in progress

## TODOs
This is the list of remaining accessibility todo's, in no particular order:
* Check contrast on nav bar.
* Check contrast on login page (more complicated, because of more visual elements).
* Check font-size on login page, specifically the footer information.
* Better error messaging for invalid guest usernames on login page.

### Content-related
* Alt-text for images (algebra)
* `scope="row"` for tables (accounting)
* Change accounting equations to latex (accounting)