With 2019 well under way, it's about time to open this year's Call For Papers.

## Our goal

xoxoxox

## What to contribute?

You can contribute articles, screencasts, comic strips, tutorials, feedback from past experience, etc. as long as it satisfies the following ACs:

* sdsdsd
* sdsdsd
* sdsdsdsdsdsd
* sdsdsdsds

## When to contribute?

The CFP opens on May 1 2019 and closes on October 31 2019.

## How to contribute?

1. Fork [this repo](https://github.com/vim-advent-calendar/vimways.org).
2. Clone your fork somewhere on your machine.
3. Move into the project and do `$ hugo new --kind vimways 2019/my-cool-article-about-macros` to bootstrap a new post.
4. Start the server with `$ hugo server -DF` and visit `http://localhost:1313/`.
5. Be creative.
6. Commit and push your work to your fork.
7. Create a Pull Request [here](https://github.com/vim-advent-calendar/vimways.org/pulls).

### Directory structure

Your post exists as a directory under `content/2019/`:

    content/
      L 2019/
          L my-cool-article-about-macros/
              L assets/
              L index.md

* Whatever you do must be done in that directory and nowhere else.
* The only mandatory file in that directory is `index.md` so you can remove/rename `assets/` or add any directory or file, as needed.

### Markdown

`index.md` is seeded with fake content to give you an idea of what your post is expected to look like. Of note:

* You don't have to provide any personal information under `author` beyond a name.

* You don't have to open your post with a citation.

* We prefer "reference links" (`[foo bar][foo]`) over "inline links" (`[foo bar](https://example.com)`) but you are free to use any style.

* We use fenced code blocks to present code snippets:

        ```
        console.assert(0, "Well… what did you expect?");
        ```

  If you want your snippet to be highlighted, just add the desired language:

        ```javascript
        console.assert(0, "Well… what did you expect?");
        ```

* https://github.com/russross/blackfriday/wiki/Extensions

### Assets

* weight
* dimensions
* kinds

### Embeds

* pure html
* asciinema
<script id="asciicast-117813" src="https://asciinema.org/a/117813.js" loop="loop" data-size="1.3vw" async></script>