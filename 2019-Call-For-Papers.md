With 2019 well under way, it's about time to open this year's Call For Papers.

## Our mission

Our mission with Vimways is to significantly increase the general quality of Vim-centric content available on the Web. To do that, we intend to publish one high quality article on Vim every day from December 1 to December 24. Among other issues, [the first edition][first-edition] suffered from a short submission window that was too close to the publication period. This year's CFP starts much earlier and lasts six months.

## What to contribute?

You can submit articles, screencasts, comic strips, tutorials, feedback from past experience, etc. as long as it satisfies the following criteria:

* Your submission must be wholly or partially created by you. If it's a group effort, make sure:

  * the others are OK with their work being published on Vimways,
  * proper attributions are made.

* Your submission must be primarily about Vim or its "ancestors": Elvis, Vi, Ex, or Ed. Other editors, IDEs, and tools can be mentioned *in relation with one of the editors listed above* but they can't be the main focus of your submission. For example, talking about Tmux/Vim integration is perfectly fine but talking exclusively about Tmux is not and talking mainly about Tmux is dubious at best. Similarly, you can talk at length about the hardships of switching from `$EDITOR` to Vim but we are not interested in hearing about how to replicate Vim features in `$EDITOR`.

* Your submission must be written or spoken primarily in English. If you are not a native speaker, do your best and we will help you make it perfect.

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

`index.md` is seeded with fake content to give you an idea of what your post is expected to look like.

* Refer to [this document][md-ref] and [this one][md-ext] if your Markdown-fu is rusty.

* Hard-wrapped Markdown is nice to the eyes but hard to diff correctly. Please use soft-wrapping.


[md-ref]: https://commonmark.org/
[md-ext]: https://github.com/russross/blackfriday/wiki/Extensions
[vimways-repo]: https://github.com/vim-advent-calendar/vimways.org
[vimways-pulls]: https://github.com/vim-advent-calendar/vimways.org/pulls
[first-edition]: https://vimways.org/2018/