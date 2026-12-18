# RustManga sites

A list of sites for [RustManga](https://github.com/maximumsw/RustManga).
In the app, open Browse, "Add sites", "Add a list" and enter:

    https://raw.githubusercontent.com/maximumsw/RustManga-sites/main/sites.json

The list only describes sites: their name, language, address and the engine
the app uses to read them. It holds no code and no manga, and this project is
not affiliated with any of the sites.

Each entry is `{"name", "lang", "url", "engine", "path"?}`. `engine` is
`madara`, `mangathemesia`, `iken` or `keyoapp`; `path` is the folder that
Madara and MangaThemesia sites keep their titles in, `manga` when left out.
