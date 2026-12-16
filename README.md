# Make WordPress Community Homepage

Block pattern source and WordPress Playground blueprint for the top welcome section of [make.wordpress.org/community](https://make.wordpress.org/community/) (see [WordPress/Community-Team#1149](https://github.com/WordPress/Community-Team/issues/1149)).

## Preview in WordPress Playground

Open the live preview directly from `blueprint.json`:

https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/chekle/Community-Homepage/main/blueprint.json

## Repository layout

- `patterns/community-welcome.html`: WordPress block markup for the welcome section.
- `assets/`: Source images referenced by the pattern.
- `blueprint.json`: WordPress Playground blueprint that loads the pattern and images as the front page.

## Editing workflow

1. Edit `patterns/community-welcome.html` directly or paste updated block markup from the WordPress block editor.
2. Replace any image in `assets/` using the same filename.
3. Open a pull request so reviewers can inspect line-by-line diffs on GitHub.
