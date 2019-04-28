With 2019 well under way, it's about time to open this year's Call For Papers.

## Our goal

Our mission with Vimways is to publish one high quality article on Vim every day from December 1 to December 24. 

## What to contribute?

You can submit articles, screencasts, comic strips, tutorials, feedback from past experience, etc. as long as it satisfies the following criteria:

* Your submission must be wholly or partially created by you. If it's a group effort, make sure:

  * the others are OK with their work being published on Vimways,
  * proper attributions are made.

* Your submission must be primarily about Vim, Elvis, Vi, Ex, or Ed. Other editors, IDEs, and tools can be mentioned *in relation with one of the editors listed above* but they can't be the main focus of your submission. For example, talking about Tmux/Vim integration is perfectly fine but talking exclusively about Tmux is not. Similarly, you can talk at length about the hardships of switching from `$EDITOR` to Vim but we are not interested in hearing about how to replicate Vim features in `$EDITOR`.

* Your submission must use English as its primary language. If you are not a native speaker, do your best and we will help you make it perfect.

* etc.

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

* Avoid unnecessary visual pollution. If you are showing the effect of a custom refactoring macro, for example, your colorscheme, your terminal multiplexer, your fancy statusline, and all your plugins are irrelevant so they have nothing to do here.

* Be considerate of your readers' bandwidth, optimize your images for use on the web.

[md-ref]: https://commonmark.org/
[md-ext]: https://github.com/russross/blackfriday/wiki/Extensions
[vimways-repo]: https://github.com/vim-advent-calendar/vimways.org
[vimways-pulls]: https://github.com/vim-advent-calendar/vimways.org/pulls