# Changelog

What changed in each version of The Layover, newest first. Files exported from an older version still import into the newest one.

## 1.0.2 (25 December 2026)

### Changed

- **Arrivals hall:** it now finishes. Once you've both done or skipped every other stop, opening it marks the trip as **Landed**. Before that, it says **Waiting**.
- **Save:** the message is shorter.

## 1.0.1 (25 December 2026)

### Added

- **Collection point:** read the letters you left yourselves last year.
- **Top five memories:** at Security, take turns to pick two memories each, then the last one together. A question after each pick gets you talking.
- **Carry over:** Baggage claim lists the resolutions you didn't finish last year.
- **Playing as:** switch between players from a luggage tag on the page.
- **Who each page is for:** every activity says whether you do it together or on your own.
- **Previous:** go back one activity without returning to the board.
- **Save:** save everything at once. Half-written answers now survive a refresh in the same browser.
- **Hover colours:** buttons fill with colour when you point at them. Underlined ones, such as **Clear**, only change their text colour.

### Changed

- **Flight diary:** a resolution's weight now counts, so 10 kg that got halfway lands 5 kg. The heaviest resolutions come first.
- **Lockers:** you write one letter to yourself, instead of answering four questions. Letters open from 1 November of the next year, not on 25 December.
- **Boarding pass:** it is white, and shows only your names, the years, the date and a boarding time. It stays in one piece on phones.
- **Setup:** it has a tile for each year and one **Backup** row. The sample year is only here now, not on the board.
- **Names:** they are shared by every year, so a change shows everywhere.
- **Weight bar:** each resolution has its own colour. Point at one, or tap it, to see its name and weight.
- **Export file:** it is named after the players, such as `the-layover-ann-and-bo.json`. The privacy warning appears when you press **Export**.
- **Export and import:** the page locks until they finish.
- **Less text:** the board, Setup and Backup say less.
- **Code:** every colour, text size and shape is now defined in one place, and all the styles are in one block. `DESIGN.md` explains the rules. A few text sizes that were almost the same became one.

### Fixed

- Clearing a big year no longer gets stuck. It shows progress, tries again after a failed request, and continues where it stopped.
- The title no longer disappears on narrow screens.
- Every **Back to the board** button looks the same.
- A selected text box is outlined in blue, so it no longer looks like an error.
- The plane's engine is attached to its wing.

### Removed

- Writing a memory for each suitcase at Security, and the choice to carry it or send it to lost luggage. Anything you already wrote still shows.
- **Clear everything:** each year has its own **Clear** link instead.

## 1.0.0 (25 December 2026)

- First version: departures for the year you're leaving, arrivals for the next one, a sample year, and export and import.
