<div align="center">

<img src="assets/banner.png" alt="Structure City" width="100%">

<br>

![HTML5](https://img.shields.io/badge/HTML5-7c3aed?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-a855f7?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-d946ef?style=flat-square&logo=javascript&logoColor=white)
![SVG](https://img.shields.io/badge/Animated%20SVG-ec4899?style=flat-square&logo=svg&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-7c3aed?style=flat-square&logo=vercel&logoColor=white)

**Learn the 7 structural design patterns through 7 everyday stories, one neighbourhood at a time.**

[Overview](#overview) · [Screenshots](#screenshots) · [The 7 stories](#the-7-stories) · [Cheat sheet](#pattern-cheat-sheet) · [How it works](#how-it-works) · [Under the hood](#under-the-hood) · [Installation](#installation) · [Applications](#applications) · [Team](#team)

### 👉 [Visit Structure City](https://structure-city.vercel.app/)

</div>

---

## Overview

Structure City is an interactive, story-driven website built during the **GL & AGL** course. Each structural design pattern is told as a small everyday story (a travel charger, a restaurant waiter, a custom coffee...), so you remember the pattern because you remember its story, not because you memorised a definition.

**What are structural patterns?** They are design patterns that organise classes and objects together to build a software structure that is more flexible, reusable and easy to maintain.

**Problem.** Design patterns are usually taught through abstract definitions and UML diagrams, which makes them hard to remember and easy to confuse with each other.

**Solution.** A creative, narrative learning path with a guide, **Archi the architect**. In each chapter, an animated scene shows a problem, the scene transforms to show the pattern solving it, then the diagram draws itself. The site is written in French.

### Features

| Feature | Description |
|---|---|
| 7 neighbourhoods, 7 stories | One everyday story for each structural pattern |
| 3 steps per chapter | The problem, the solution, then the diagram |
| Animated scenes | SVG scenes that transform when the pattern is applied |
| Archi the architect | A mascot who tells each story and explains the key idea |
| Typewriter intro | An animated intro, with a "Skip the intro" button |
| Recap page | "What to remember" cards, one for each pattern |
| Keyboard navigation | Arrow keys or space bar to move forward and back |
| Fullscreen and sound | Fullscreen mode and sound effects that can be switched on or off |

## Screenshots

<div align="center">

<img src="assets/screenshot-intro.png" alt="Animated intro with the typewriter story" width="48%">
<img src="assets/screenshot-map.png" alt="The 7 neighbourhoods of Structure City" width="48%">

<img src="assets/screenshot-problem.png" alt="Chapter 1: the problem" width="48%">
<img src="assets/screenshot-solution.png" alt="Chapter 1: the solution with the Adapter" width="48%">

<img src="assets/screenshot-schema.png" alt="Chapter 1: the diagram and the key idea" width="48%">
<img src="assets/screenshot-story-2.png" alt="Chapter 7: Flyweight, the video game forest" width="48%">

<img src="assets/screenshot-story-3.png" alt="Chapter 4: Proxy, the director's secretary" width="48%">
<img src="assets/screenshot-recap.png" alt="Recap page: what to remember" width="48%">

</div>

## The 7 stories

<div align="center">

<img src="assets/city-map.png" alt="The Structure City map: 7 buildings, 7 patterns" width="100%">

</div>

| # | Pattern | Story | In one sentence |
|---|---|---|---|
| 1 | **Adapter** | The travel charger | Makes two incompatible interfaces work together without changing either |
| 2 | **Facade** | The restaurant waiter | One simple entry point to a complex system |
| 3 | **Decorator** | The custom coffee | Adds options to an object by wrapping it, layer after layer |
| 4 | **Proxy** | The director's secretary | An intermediary in front of the real object to protect and control access |
| 5 | **Composite** | The moving boxes | Treats a single element and a group of elements the same way (tree structure) |
| 6 | **Bridge** | The remote controls | Separates two families that evolve independently and links them with a bridge |
| 7 | **Flyweight** | The video game forest | Shares what is identical between thousands of objects to save memory |

<div align="center">

<img src="assets/patterns-grid.png" alt="The 7 structural patterns in diagrams" width="100%">

</div>

## Pattern cheat sheet

A quick reference for each pattern: its goal, its UML diagram, a software example and the one idea to remember.

### 1. Adapter

> **Lets incompatible interfaces work together.**

```mermaid
classDiagram
    class Target {
        +request()
    }
    class Adaptee {
        +specificRequest()
    }
    class Adapter {
        +request()
    }
    Target <|.. Adapter
    Adapter --> Adaptee
```

- **Example:** adapt an old system to a new interface.
- **Remember:** *Adapt an interface!*

### 2. Bridge

> **Separates an abstraction from its implementation so both can evolve independently.**

```mermaid
classDiagram
    class Abstraction {
        +operation()
    }
    class RefinedAbstraction {
        +operation()
    }
    class Implementor {
        +operationImpl()
    }
    class ConcreteImplementor {
        +operationImpl()
    }
    Abstraction <|-- RefinedAbstraction
    Abstraction o-- Implementor
    Implementor <|-- ConcreteImplementor
```

- **Example:** support several types of databases (MySQL, PostgreSQL).
- **Remember:** *Separate to evolve better!*

### 3. Composite

> **Organises objects in a tree.**

```mermaid
classDiagram
    class Component {
        +operation()
    }
    class Leaf {
        +operation()
    }
    class Composite {
        +add(c: Component)
        +remove(c: Component)
        +operation()
    }
    Component <|-- Leaf
    Component <|-- Composite
    Composite "0..*" o-- Component
```

- **Example:** a folder containing files and other folders.
- **Remember:** *Treat the individual and the group the same way!*

### 4. Decorator

> **Adds functionality to an object without modifying its class.**

```mermaid
classDiagram
    class Component {
        +operation()
    }
    class ConcreteComponent {
        +operation()
    }
    class Decorator {
        +operation()
    }
    class ConcreteDecorator {
        +operation()
    }
    Component <|-- ConcreteComponent
    Component <|-- Decorator
    Decorator o-- Component
    Decorator <|-- ConcreteDecorator
```

- **Example:** add options to a coffee (milk, sugar...).
- **Remember:** *Decorate, don't modify!*

### 5. Facade

> **Provides a simple interface to use a complex system.**

```mermaid
classDiagram
    class Client
    class Facade
    class SubsystemA
    class SubsystemB
    class SubsystemC
    Client --> Facade
    Facade ..> SubsystemA
    Facade ..> SubsystemB
    Facade ..> SubsystemC
```

- **Example:** a "Start" button that launches several services.
- **Remember:** *Simplify access!*

### 6. Flyweight

> **Reduces memory consumption by sharing similar objects.**

```mermaid
classDiagram
    class FlyweightFactory {
        +getFlyweight(key)
    }
    class Flyweight
    class ConcreteFlyweight
    class Client
    FlyweightFactory --> Flyweight
    Flyweight <|-- ConcreteFlyweight
    Client ..> Flyweight
```

- **Example:** share the repeated characters in a text editor.
- **Remember:** *Share to save!*

### 7. Proxy

> **Controls access to an object through an intermediary.**

```mermaid
classDiagram
    class Subject {
        +request()
    }
    class RealSubject {
        +request()
    }
    class Proxy {
        +request()
    }
    Subject <|-- RealSubject
    Subject <|-- Proxy
    Proxy --> RealSubject
```

- **Example:** access a heavy image through a proxy.
- **Remember:** *Control access!*

### Comparison table

| Pattern | Main idea | Simple example | Keyword |
|---|---|---|---|
| Adapter | Convert an interface | Plug adapter | Adapt |
| Bridge | Separate two dimensions | Shape + colour | Separate |
| Composite | Group in a tree | Folder + files | Group |
| Decorator | Add features | Coffee + options | Add |
| Facade | Simplify a system | "Start" button | Simplify |
| Flyweight | Share objects | Repeated letters | Save |
| Proxy | Control access | Intermediary | Control |

### How to choose the right pattern

| If you... | Use |
|---|---|
| Have two incompatible interfaces | **Adapter** |
| Have two dimensions to separate | **Bridge** |
| Manage a tree structure | **Composite** |
| Want to add features to an object | **Decorator** |
| Want to simplify a complex system | **Facade** |
| Have many similar objects | **Flyweight** |
| Want to control access to an object | **Proxy** |

## How it works

<div align="center">

<img src="assets/journey.png" alt="Journey: home, animated intro, 7 stories, remember the pattern" width="100%">

</div>

1. Read the animated intro, or click **Skip the intro**.
2. Pick a neighbourhood on the map, or start at chapter 1.
3. In each chapter, go through the **3 steps**: **the problem**, **the solution**, **the diagram**.
4. Finish on the **recap page** and click any card to replay its story.

### Technologies

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Neon night theme, animations and layout |
| JavaScript (vanilla) | Chapters, navigation, typewriter effect and transitions |
| SVG | Animated scenes and self-drawing diagrams |
| Web Audio API | Sound effects |
| Fullscreen API | Fullscreen mode |
| Google Fonts | Bangers, Special Elite and Poppins |
| [Vercel](https://vercel.com) | Hosting and continuous deployment |

## Under the hood

The whole site is a single `index.html` of about 500 lines, with no framework, no build step and no library. The only external resource is Google Fonts.

| Aspect | How it is done |
|---|---|
| Zero assets | No image tag and no audio file: every illustration is SVG generated by JavaScript, and every sound is synthesised with the Web Audio API |
| Data-driven chapters | Each chapter is a data object (story text, key idea, software example, scene, diagram model). One engine renders all 7 |
| Computed diagrams | Nodes and edges are placed from a model, and each arrow is clipped to the border of the boxes it connects |
| Reusable SVG helpers | Small generator functions (people, trees, boxes, arrows) build every scene |
| Animation | CSS keyframes, `clip-path` wipes and `stroke-dashoffset` for lines that draw themselves, plus a confetti effect |
| Accessibility | `prefers-reduced-motion` is respected, the narrator bubble is an `aria-live` region, chapter buttons have labels, and the whole story works with the keyboard |
| Responsive | Layout adapts at 1000 px and 600 px |

The Flyweight chapter practises what it teaches: its forest scene draws 14 trees from only 3 shared tree shapes, while a memory bar goes from "full" to "light".

## Installation

**Prerequisites**

- A modern web browser
- Git (to clone the repository)

```bash
# Clone the repository
git clone https://github.com/tass027/structure-city.git
cd structure-city
```

Then open `structure-city/index.html` in your browser. No build step or dependencies are required. An internet connection is only needed to load the Google Fonts.

## Usage

- Open the live site: https://structure-city.vercel.app/
- Click **Start the story**, or **Skip the intro** to go straight to chapter 1.
- Use the **← →** arrow keys (or the space bar) to move through the steps, or click the buttons.
- Click the dots at the top to jump to any chapter.
- Use **Fullscreen** for the best experience and toggle **Sound** on or off at any time.

## Project structure

```
structure-city/
├── assets/            # README graphics and screenshots
├── structure-city/
│   ├── index.html     # The whole website (HTML, CSS and JavaScript)
│   ├── vercel.json    # Vercel configuration
│   └── .gitignore
└── README.md
```

## Applications

| Domain | Use case |
|---|---|
| Education | An original way to teach and revise design patterns |
| Software engineering | Understand when to use Adapter, Facade, Decorator, Proxy, Composite, Bridge or Flyweight |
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
<summary><b>Fonts look different</b></summary>

- The fonts are loaded from Google Fonts. Without an internet connection, the site falls back to system fonts.

</details>

<details>
<summary><b>Animations are slow or choppy</b></summary>

- Close unnecessary tabs and background applications.
- Use an up-to-date version of Chrome, Edge, Firefox or Safari.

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
- The "Gang of Four" book *Design Patterns*, the reference for the structural patterns
- The Vercel team for free and simple hosting

## Contact

Project: [github.com/tass027/structure-city](https://github.com/tass027/structure-city) · Live site: [structure-city.vercel.app](https://structure-city.vercel.app/) · Issues: [GitHub Issues](https://github.com/tass027/structure-city/issues)
