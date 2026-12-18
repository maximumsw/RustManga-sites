# RustManga sites

A list of sites for [RustManga](https://github.com/maximumsw/RustManga).
In the app, open Browse, "Add sites", "Add a list" and enter:

    https://raw.githubusercontent.com/maximumsw/RustManga-sites/main/sites.json

The list only describes sites: their name, language, address and the engine
the app uses to read them. It holds no code and no manga, and this project is
not affiliated with any of the sites.

Each entry is `{"name", "lang", "url", "engine", "path"?, "urls"?, "pause"?}`.
`engine` is `madara`, `mangathemesia`, `iken` or `keyoapp` for sites made with
those, or the engine of one site (`mangainua`, `honeymanga`, `zenko`,
`mangakatana`, `mangatown`, `weebcentral`). `path` is the folder that Madara and
MangaThemesia sites keep their titles in, `manga` when left out. `urls` gives a
site's other addresses (`api`, `search`, `images`), and `pause` the seconds to
wait between requests.
