# Rodrigo Davila

Software developer focused on **C# and .NET**, with projects spanning REST APIs, web applications, desktop software, and game development.

[Portfolio](https://davilarodrigo.github.io/portfolio/) · [GitHub](https://github.com/davilarodrigo) · [Email](mailto:rodrigosebastiandavila@gmail.com)

## Featured .NET & C# projects

### [MarketWatch](https://github.com/davilarodrigo/MarketWatch)

**C# · ASP.NET Core · REST API**

Backend that consumes an external financial data API and exposes REST endpoints for managing stock watchlists.

### [Virtual Wallet](https://github.com/pgClipfs/proyecto-clip-money-c-gr5c)

**C# · ASP.NET MVC · Angular**

Wallet application with an ASP.NET MVC backend and Angular frontend, built as an internship project.

### [Waiting Times Simulator](https://github.com/davilarodrigo/Final-Simulacion)

**C# · .NET Framework**

Desktop application that simulates waiting times in a queue. Developed as a college simulation course project.

### [Service Request](https://scurra-studios.itch.io/service-request)

**C# · Unity · Blender**

Self-developed horror game published on itch.io, with around 200 hours of development. [Unity project files](https://drive.google.com/file/d/146_NdTFWpWIM0J0f18DFhn4c93FX8lEK/view?usp=sharing).

## Other projects

- [Automated AI YouTube Channel](https://github.com/davilarodrigo/Automated-AI-Youtube-Channel) — Python, local AI models, FFmpeg, and the YouTube API.
- [Minesweeper](https://github.com/davilarodrigo/minesweeper) — Vue game deployed with GitHub Actions.
- [Tic-Tac-Toe](https://github.com/davilarodrigo/Tic-Tac-Toe) — C++ console game with three AI difficulty levels.
- [More projects and live demos](https://davilarodrigo.github.io/portfolio/).

## About this portfolio

A static portfolio site that builds its project cards from `projects.csv`. It can be hosted directly with GitHub Pages or opened through any local web server.

### Project structure

- `index.html` contains the page layout, card styles, and optional hardcoded cards.
- `project_parser.js` loads `projects.csv` and renders one card per row.
- `projects.csv` is the project data source.
- `img/` contains optional project images referenced by the CSV.

Projects tagged with `C#`, `.NET`, or `ASP.NET` are automatically shown first in the **.NET & C# Projects** section. All remaining projects appear under **My other projects**.

### Adding or editing a project

Add one semicolon-separated row to `projects.csv`. The header defines the field order:

```text
file;order;title;description;link;button_text;tags;repo_link;image;height;width
```

Example:

```text
app.py;1;MarketWatch;REST API for stock watchlists.;https://example.com/demo;View demo;Python,.NET;https://github.com/username/marketwatch;marketwatch.png;2;2
```

Field reference:

| Field | Purpose |
| --- | --- |
| `order` | Numeric display order. Lower numbers appear first. |
| `title` | Card title. |
| `description` | Short project summary. |
| `link` | URL opened by the project button. |
| `button_text` | Text shown on the project link button. Defaults to `view project` when blank. |
| `file` | Label shown in the card header, such as `app.py`. |
| `tags` | Comma-separated technologies, such as `HTML,CSS,JavaScript`. |
| `repo_link` | Optional URL for the **view repo code** button. Leave blank to hide it. |
| `image` | Optional filename in `img/`, such as `marketwatch.png`. Do not include `./img/`. |
| `height` | Optional. Any value makes the card span two grid rows. |
| `width` | Optional. Any value makes the card span two grid columns. On a one-column layout it automatically becomes one column wide. |

Keep text fields free of semicolons (`;`), since semicolons separate CSV columns. Tags use commas instead.

### Images and card layout

Place image files in `img/`, then use the filename in the `image` column. For example, `channel.png` renders from `./img/channel.png`. Images are cropped to fit their card with `object-fit: cover`.

The project grid adapts to the available screen width: it shows one column on narrow screens and can expand to three or four columns on wide monitors. Cards default to 1×1. Use the `height` and `width` fields to make a card span two rows or columns.

Hardcoded cards inside the `#projects` element in `index.html` are preserved after the CSV cards render. They should use the same `card` markup if you add more.
