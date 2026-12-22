# RustManga sites

A list of sites for [RustManga](https://github.com/maximumsw/RustManga).
In the app, open Browse, "Add sites", "Add a list" and enter:

    https://raw.githubusercontent.com/maximumsw/RustManga-sites/main/sites.json

The list only describes sites: their name, language, address and the engine
the app uses to read them. It holds no code and no manga, and this project is
not affiliated with any of the sites.

Each entry is `{"name", "lang", "url", "engine", "path"?, "urls"?, "pause"?, "id"?}`.
`engine` is `madara`, `mangathemesia`, `iken`, `keyoapp` or `grouple` for sites
made with those, or the engine of one site (`mangadex`, `mangaworld`, `komiku`,
`truyenqq`, `dgmanga`, `mangainua`, `honeymanga`, `zenko`, `mangakatana`,
`mangatown`, `weebcentral`). `path` is the folder that Madara and MangaThemesia
sites keep their titles in, `manga` when left out. `urls` gives a site's other
addresses (`api`, `search`, `images`), `pause` the seconds to wait between
requests, and `id` the number of the site's Mihon extension where it does not
follow from the name. MangaDex is there once for each language.

`grouple`, `mangadex`, `mangaworld`, `komiku`, `truyenqq` and `dgmanga` need
RustManga 0.13.1; older versions leave those sites out.
