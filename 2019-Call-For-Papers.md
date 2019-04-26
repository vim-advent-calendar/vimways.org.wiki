With 2019 well under way, it's about time to open this year's Call For Papers.

## Our goal

xoxoxox

## What to contribute?

You can contribute articles, screencasts, comic strips, tutorials, feedback from past experience, etc. as long as it satisfies the following ACs:

* xoxoxoxo

## When to contribute?

The CFP opens on May 1 2019 and closes on October 31 2019.

## How to contribute?

1. Fork [this repo][vimways-repo].
2. Clone your fork somewhere on your machine.
3. Move into the project and do `$ hugo new --kind vimways 2019/my-cool-article-about-macros` to bootstrap a new post.
4. Start the server with `$ hugo server -DF` and visit `http://localhost:1313/`.
5. Be creative.
6. Commit and push your work to your fork.
7. Create a Pull Request [here][vimways-pulls].

### Directory structure

Your post exists as a directory under `content/2019/`:

    content/
      └─ 2019/
          └─ my-cool-article-about-macros/
              ├─ assets/
              └─ index.md

* Whatever you do must be done in that directory and that directory alone.

* The only mandatory file in that directory is `index.md` so you can remove/rename `assets/` or add any directory or file, as needed.

### Markdown

`index.md` is seeded with fake content to give you an idea of what your post is expected to look like. Of note:

* You don't have to provide any personal information under `author` beyond a name.

* You don't have to open your post with a citation.

* We prefer "reference links" (`[foo bar][foo]`) over "inline links" (`[foo bar](https://example.com)`) but you are free to use any style as long as it works.

* We use fenced code blocks to present code snippets:

      ```
      console.assert(0, "Well… what did you expect?");
      ```

  If you want your snippet to be highlighted, just add the desired language:

      ```javascript
      console.assert(0, "Well… what did you expect?");
      ```

* Refer to [this document][md-ref] and [this one][md-ext] if your Markdown-fu is rusty.

* Hard-wrapped Markdown is nice to the eyes but hard to diff correctly. Please use soft-wrapping.

### Images

* Images are displayed within a 666px-wide column so you should make sure your screenshots and diagrams are readable at that size.

* Avoid unnecessary visual pollution. If you are showing the effect of a custom refactoring macro, for example, your colorscheme, your terminal multiplexer, your fancy statusline, and all your plugins are irrelevant so don't show them.

* Be considerate of your readers' bandwidth, optimize your images for use on the web.

### Videos

xoxoxoxo

### Audio

xoxoxoxo

### Asciicasts

The default script tag provided by [asciinema][asciinema] looks like this:

    <script id="asciicast-117813" src="https://asciinema.org/a/117813.js" async></script>

To make sure your asciicast works correctly across devices, you will have to add a very specific `data-size` attribute to adjust the font size:

```diff
- <script id="asciicast-117813" src="https://asciinema.org/a/117813.js" async></script>
+ <script id="asciicast-117813" src="https://asciinema.org/a/117813.js" data-size="1.3vw" async></script>
```

[md-ref]: https://commonmark.org/
[md-ext]: https://github.com/russross/blackfriday/wiki/Extensions
[vimways-repo]: https://github.com/vim-advent-calendar/vimways.org
[vimways-pulls]: https://github.com/vim-advent-calendar/vimways.org/pulls
[asciinema]: https://asciinema.org/