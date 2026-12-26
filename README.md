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

Everything is in the browser's `localStorage`, on one device. Nothing is uploaded. Clearing browser data deletes it.

| Key | Contents |
| --- | --- |
| `plant-log.plants` | Plants and their watering logs |
| `plant-log.sort` | The chosen sort order |
| `plant-log.photo.<id>` | Each plant's photo, shrunk to at most 560 px |
