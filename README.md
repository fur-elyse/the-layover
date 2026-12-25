# The Layover

An end of year reflection for two, set in an airport. It's a pause between leaving one year and landing in the next. Look back on the good parts of the year, compare how each of you saw it, then weigh up what matters for the next one.

The whole game is one file, `index.html`. There is nothing to install or build.

## Play

1. Download `index.html` and open it in a browser.
2. Set the year and your two names.
3. Play. Everything saves in that browser, on that computer.

To look around first, choose **Try the sample year**.

This is version 1.0.2. See [what changed](CHANGELOG.md), or read the [design guide](DESIGN.md) before you change how it looks.

## What you do

**Departures: leaving the old year**

1. **Flight diary:** mark how far last year's resolutions got, then compare planes. Each resolution's weight counts for as far as it flew, so 10 kg that got halfway lands 5 kg. This appears from your second year.
2. **Collection point:** read the letters you left yourselves last year. This also appears from your second year.
3. **Packing:** upload your calendar and write your own highlights. One upload can hold 1,000 entries.
4. **Check-in desk:** score points for guessing when things happened.
5. **Security:** take turns to pick your top five memories, two each and the last one together. Talk about each one before the next.
6. **Customs:** declare six good things about the year, in secret.
7. **Departure lounge:** sit down and turn over your answers together.

**Arrivals: landing in the new year**

8. **Baggage claim:** list your resolutions and share out your own 23 kg. Heavier means it matters more. From your second year, you can carry over the ones you didn't finish.
9. **Lockers:** leave a letter to yourself. It stays shut until 1 November next year, so you can play any time near the end of the year. Then you can both read each other's. It turns up at the collection point when you play the next year.
10. **Arrivals hall:** see your whole trip on one page. Opening it once everything else is done ends the trip.

The Collection point, Security, Departure lounge and Arrivals hall are for both of you, on one screen. The rest you each fill in on your own. Use **Playing as** on the page to switch between you.

Each activity moves on once you've done it or pressed **Skip**. Skipped ones look different on the board and in the summary, and you can still do them later.

## Keep your records from year to year

1. When you finish a year, go to **Setup** and choose **Export**. The file is named after the players, such as `the-layover-ann-and-bo.json`, and it holds every year so far.
2. Store that file somewhere private.
3. Next year, open the game, go to **Setup**, choose **Import** and pick that file.
4. Choose **Start another year** and play.
5. Export again. The new file replaces the old one, because it contains all your years.

An export and an import always match: the game checks each file before it downloads, and checks your saved years after an import. Finds you haven't sorted yet aren't included, and the game warns you about them first.

Finished answers save by themselves. Half-written ones are kept in your browser as you type, and **Save** at the top saves everything at once. Half-written answers aren't in the export.

The game is text only for now. Photos would make every export large and slow, and text comes back exactly as it left.

The export is plain text and includes secret answers and letters. Don't put it in a public repository. The `.gitignore` here stops Git from adding it by accident, but it doesn't stop a file you upload through the GitHub website.

## Put it online with GitHub Pages

In the repository, go to **Settings > Pages** and publish from the main branch. Anyone with the link can then play. Each person's answers stay in their own browser, so two devices don't see each other's.

## Play across two devices

Attach `index.html` to a chat with Claude and ask it to publish the file as an artifact. The comment at the top of the file lists the settings it needs.

## Switched-off features

These are still in the code, each behind a constant near the top of the script:

- `PHOTOS`: photo uploads. Before you switch this on, change `backup()` so it doesn't compress photos again on every export.
- `GROUPS`: 1 to 10 players.
- `GMAIL`: Gmail search. This works only in the Claude version.

`PHOTOS` and `GMAIL` also need extra settings in the Claude version. The comment at the top of `index.html` lists them.

## Ideas

Nothing here is built or promised. It's a place to park good thoughts.

**New things**

- **Photos:** find a way to brighten up the game with pictures, such as one on each suitcase or a collage on the boarding pass. They're left out for now so that export and import stay small, simple and exact. A small picture made once and never compressed again might work.
- **Safety card:** a short "what is this?" card, like the one in the seat pocket. It could open from the title, which doesn't link anywhere today.
- **Crew roles:** light role play. One person is the passport officer, another the baggage handler, and so on, swapping every year.

**Improvements**

- Edit a resolution or a memory after adding it.
- Pick favourites before the quiz, so a big calendar doesn't fill it with routine events.
- Add a "Pass the screen" button when one person finishes an activity.
- Check before sending the Flight diary if some planes haven't moved.
