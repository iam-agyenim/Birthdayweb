# Birthday page for Sir Eastwood

A single-page birthday tribute to "Sir Eastwood", a music head, with photos,
written wishes, floating balloons, a particles.js background and a song
(`May His favor be upon you and a thousand generations!.mp3`).

Everything is in `index.html` (HTML, CSS and JavaScript in one file); the
photos and the song sit next to it.

`TODO(you):` add who this was for in a sentence of context (choir, church
or school), the live link if it is on GitHub Pages, and credit the song.

## Run it

Open `index.html` in a browser.

## Known problem

particles.js is loaded over `http://`
(`http://cdn.jsdelivr.net/particles.js/...`). Browsers block `http` scripts
on `https` pages, so on GitHub Pages the particle background will not load.
Changing it to `https://` fixes that.

`TODO(you):` if you used AI coding assistants on this, add the line "Built with help from AI coding assistants."
