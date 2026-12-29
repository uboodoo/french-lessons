# French with Gribouille

## For the family
- `try-it-here.html` is every lesson in one file. Open it in Edge or Chrome on a computer. It works without the internet.
- The website version is at https://uboodoo.github.io/french-lessons/ and is the one to use on the iPad.
- Lessons open one after another. To unlock them all, open "My French book", then "For grown-ups".
- Her book is stored in the browser she uses. Press "Save a copy" after each lesson and keep the file somewhere safe.
- Never upload the `french-book` files to the website: they contain her voice.

## The website
The `website` folder holds everything the site needs: `index.html`, `french-lesson.js` and the `audio` folder. It works on any https site.

## Changing the lessons (in source.zip)
- `src/week1.js` and so on: the story, activities and words for each week.
- `src/art.js`, `src/cast.js` and `src/cast2.js`: the pictures.
- `audio/`: one mp3 for each French line. Replace any of them with your own recording under the same name.
- `node build.mjs` checks everything and makes the finished files in `dist/`.

## Credits
French voices are computer-made: Piper "siwis" (CC BY 4.0, SIWIS French Speech Synthesis Database) and Piper "upmc" (CC BY-SA 4.0, MaryTTS UPMC), with a few words from Kokoro (Apache 2.0).
Fonts: Andika and Grandstander (SIL Open Font License 1.1). Pictures were drawn for these lessons.
