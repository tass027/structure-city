<div align="center">

<img src="assets/banner.png" alt="Structure City" width="100%">

<br>

![HTML5](https://img.shields.io/badge/HTML5-7c3aed?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-a855f7?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-d946ef?style=flat-square&logo=javascript&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-ec4899?style=flat-square&logo=vercel&logoColor=white)

**Learn the 7 structural design patterns by exploring a city, one story at a time.**

[Overview](#overview) · [The 7 patterns](#the-7-structural-patterns) · [How it works](#how-it-works) · [Installation](#installation) · [Applications](#applications) · [Team](#team)

### 👉 [Visit Structure City](https://structure-city.vercel.app/)

</div>

---

## Overview

Structure City is an interactive, story-driven website built during the **GL & AGL** course. Each structural design pattern becomes a short story set in a city, so you remember the pattern because you remember its story, not because you memorised a definition.

**Problem.** Design patterns are usually taught through abstract definitions and UML diagrams, which makes them hard to remember and easy to confuse with each other.

**Solution.** A creative, narrative learning path: 7 stories for 7 patterns, with an animated intro, sound and a fullscreen mode. The site is written in French.

<div align="center">

<img src="assets/city-map.png" alt="The Structure City map: 7 buildings, 7 patterns" width="100%">

</div>

## Screenshots

<div align="center">

<img src="assets/screenshot-intro.png" alt="Structure City: animated intro" width="48%">
<img src="assets/screenshot-story-1.png" alt="Structure City: a pattern story" width="48%">
<img src="assets/screenshot-story-2.png" alt="Structure City: another pattern story" width="48%">
<img src="assets/screenshot-fullscreen.png" alt="Structure City in fullscreen mode" width="48%">

</div>

### Features

| Feature | Description |
|---|---|
| 7 stories | One short story for each structural pattern |
| Animated intro | Sets the mood, with a "Skip the intro" button |
| Fullscreen mode | Immersive experience in one click |
| Sound | Ambient sound that can be switched on or off |
| Zero install | Runs in the browser, a link is enough |

## The 7 structural patterns

<div align="center">

<img src="assets/patterns-grid.png" alt="The 7 structural patterns in diagrams" width="100%">

</div>

| Pattern | In one sentence |
|---|---|
| **Adapter** | Makes two incompatible interfaces work together |
| **Bridge** | Separates an abstraction from its implementation so both can evolve independently |
| **Composite** | Treats a single object and a group of objects the same way (tree structure) |
| **Decorator** | Adds behavior to an object dynamically, without changing its class |
| **Facade** | Provides a simple interface in front of a complex subsystem |
| **Flyweight** | Shares the common parts of many objects to save memory |
| **Proxy** | Stands in for another object to control access to it |

## How it works

<div align="center">

<img src="assets/journey.png" alt="Journey: home, animated intro, 7 stories, remember the pattern" width="100%">

</div>

1. Click **Start the story** on the home screen (or skip the intro).
2. Follow the **7 stories**, one for each pattern.
3. Remember each pattern through the story that illustrates it.

### Technologies

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling and animations |
| JavaScript | Story navigation, intro and sound |
| [Vercel](https://vercel.com) | Hosting and continuous deployment |

## Installation

**Prerequisites**

- A modern web browser
- Git (to clone the repository)

```bash
# Clone the repository
git clone https://github.com/tass027/structure-city.git
cd structure-city
```

Then open `index.html` in your browser. No build step or dependencies are required.

## Usage

- Open the live site: https://structure-city.vercel.app/
- Click **Start the story** to begin, or **Skip the intro** to go straight to the content.
- Use the **Fullscreen** button for the best experience.
- Toggle **Sound** on or off at any time.

## Project structure

```
structure-city/
├── assets/            # README graphics
├── index.html         # The whole website (HTML, CSS and JavaScript)
├── vercel.json        # Vercel configuration
├── .gitignore
└── README.md
```

## Applications

| Domain | Use case |
|---|---|
| Education | An original way to teach and revise design patterns |
| Software engineering | Understand when to use Adapter, Bridge, Composite, Decorator, Facade, Flyweight or Proxy |
| Exam revision | Memorise each pattern through a story instead of a definition |
| Teaching | A ready-to-share support for GL and software design classes |

## Troubleshooting

<details>
<summary><b>No sound</b></summary>

- Check that **Sound** is switched on.
- Browsers often block audio until you click on the page: click **Start the story** first.
- Check your device volume and that the tab is not muted.

</details>

<details>
<summary><b>Animations are slow or choppy</b></summary>

- Close unnecessary tabs and background applications.
- Use an up-to-date version of Chrome, Edge, Firefox or Safari.
- Try fullscreen mode.

</details>

<details>
<summary><b>Fullscreen does not work</b></summary>

- Some browsers or embedded views block fullscreen. Open the site directly in a normal browser tab.

</details>

## Roadmap

- [ ] English version of the stories
- [ ] End-of-journey quiz
- [ ] Creational and behavioral patterns
- [ ] Mobile layout improvements

## Team

| Name |
|---|
| Tasnim Elmehrabi ([GitHub](https://github.com/tass027)) |

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request.

## Acknowledgments

- The **GL & AGL** course, for the idea behind the project
- The "Gang of Four" book *Design Patterns*, the reference for the 7 structural patterns
- The Vercel team for free and simple hosting

## Contact

Project: [github.com/tass027/structure-city](https://github.com/tass027/structure-city) · Live site: [structure-city.vercel.app](https://structure-city.vercel.app/) · Issues: [GitHub Issues](https://github.com/tass027/structure-city/issues)
