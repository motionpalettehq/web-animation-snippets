# Scroll, parallax and hover effects to copy

Seven small web effects in plain HTML, CSS and JavaScript. Each one is a single file with no libraries, no build step and
no image files. Open a file in your browser, see how it moves, then take the part you need.

Try them all live on [Motion Palette](https://motionsites.tech/motion/scroll-animation/?utm_source=github&utm_medium=readme&utm_campaign=snippets#code).

## Hover and cursor

### A lens that turns day into night

![A round lens follows the cursor over a daytime town and shows the same town at night](docs/lens.webp)

Two versions of the same town sit on top of each other, and a round `clip-path` shows the night one under the cursor.
You can put two of your own pictures there instead.

[Code](effects/lens.html) · [Live](https://motionsites.tech/motion/hover-effect/?utm_source=github&utm_medium=readme&utm_campaign=snippets#code)

### A card that tilts toward the cursor

![A bright card with a floating planet tilts in 3D](docs/tilt.webp)

The card turns in 3D, a band of light crosses it, and the parts inside float at different heights. Use smaller numbers
than `50` and `-40` for a calmer tilt.

[Code](effects/tilt.html) · [Live](https://motionsites.tech/motion/hover-effect/?utm_source=github&utm_medium=readme&utm_campaign=snippets#code)

## Parallax

### Hills that move at different speeds

![A title sinks behind purple hills at sunset](docs/hills.webp)

Far layers move slowly and near ones move with the page. Change `data-speed` on each layer to set the depth.

[Code](effects/hills.html) · [Live](https://motionsites.tech/motion/parallax-website/?utm_source=github&utm_medium=readme&utm_campaign=snippets#code)

### A night sea with depth

![A pink moon and dark waves shift as the pointer moves](docs/depth.webp)

Six layers shift by different amounts as the pointer moves, and glide to a stop. `data-depth` sets how far a layer may
travel, in pixels.

[Code](effects/depth.html) · [Live](https://motionsites.tech/motion/parallax-website/?utm_source=github&utm_medium=readme&utm_campaign=snippets#code)

## Scroll

### Animated sections that rise in

![Sections of a sea trip rise into place](docs/reveal.webp)

Each section settles into place when about a third of it is on screen. It uses `IntersectionObserver`.

[Code](effects/reveal.html) · [Live](https://motionsites.tech/motion/scroll-animation/?utm_source=github&utm_medium=readme&utm_campaign=snippets#code)

### Words that light up as you scroll

![A sentence lights up one word at a time](docs/words.webp)

The screen stays pinned while the sentence lights up. The height of `.track` sets how long that takes.

[Code](effects/words.html) · [Live](https://motionsites.tech/motion/scroll-animation/?utm_source=github&utm_medium=readme&utm_campaign=snippets#code)

### Scroll down, move sideways

![Four panels from dawn to midnight slide sideways](docs/sideways.webp)

Scrolling down slides a row of panels to the left. When you add or remove an `article`, adjust the height of `.track` too.

[Code](effects/sideways.html) · [Live](https://motionsites.tech/motion/scroll-animation/?utm_source=github&utm_medium=readme&utm_campaign=snippets#code)

## Phones and reduced motion

- The pointer effects also follow a finger on a touch screen.
- `reveal`, `hills` and `depth` stay still for people who have turned on "reduce motion". The other four move only while
  the visitor scrolls or moves the pointer.

## Using the code

You can use these files in the websites you build, including commercial work and work for clients. Please don't republish
or sell them as a code collection. The full text is in [LICENSE.md](LICENSE.md).

## Want a whole page?

[Motion Palette](https://motionsites.tech/?utm_source=github&utm_medium=readme&utm_campaign=snippets) has animated website
samples you can watch before you copy anything. Each comes with a prompt for Claude Code, and many of the prompts are free.
We also share [two free Claude Code skills](https://github.com/motionpalettehq/claude-code-skills).

Made by Mina at Motion Palette. New work goes up on [X](https://x.com/motionpalette_).
