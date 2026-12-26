# Plant log

A minimal watering log for your plants. Live at https://akshat-52.github.io/plant-log/

- Add a plant with a photo from the camera or gallery
- Tap a plant, type a note (such as "200 ml") and press **Log** to save the date and time
- Sort by last watered or name, in either direction. Plants that have waited longest come first by default
- Search, edit, delete and undo
- Export everything, photos included, to one JSON file, and import it on any device. Importing only adds what's missing

## Run it

It's one file with no build step. Open `index.html` in a browser.

## Where the data is stored

Everything stays in the browser, on one device. Plants and logs are in `localStorage`. Photos are in IndexedDB, because `localStorage` only holds about 5 MB. Nothing is uploaded. Clearing browser data deletes it.

| Key | Contents |
| --- | --- |
| `plant-log.plants` | Plants and their watering logs |
| `plant-log.sort` | The chosen sort order |
| IndexedDB `plant-log`, store `photos` | Each plant's photo, shrunk to at most 560 px |

Older versions kept photos in `localStorage` as `plant-log.photo.<id>`. The app moves them over when it opens, and deletes an old copy only after checking the new one.
