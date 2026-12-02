# Writing for the Semiotic Systems sites

These rules hold for everything written for a Semiotic Systems site: its
pages, the doc comments its API reference is made from, and the READMEs and
other documents it publishes.  Each site's project imports this file into
its CLAUDE.md, so it is read in every session there, and is kept short for
that reason.  What is particular to one project, like who a booklet's
reader is, is in that project's CLAUDE.md.

## Prose

- American spelling: "color", "honor", "canceled".
- The serial comma: "Snap, Crackle, and Pop".
- The project names are proper nouns in prose: Gizmo, Jinx, Jiggle, Juke,
  NerfJournal, TaskMaster, Loose Threads, and imprint, which is lowercase
  on purpose.  A literal name is left as it is: the `jiggle` command, a path
  like `../jiggle`, a repository URL.
- Write straight quotes, and never type curly ones.  The sites curl them as
  they are built, but not in code, where they must stay straight.

## What the sections are called

A site has up to four kinds of section, and each is called the same thing
on every site, in its nav, its home page, its README, and its code:

- The **manual** is prose that says what the software is and how to use
  it.  It is written by hand.
- The **API reference** is made from the doc comments of the project's
  public declarations, and says how to use its libraries.  A project with
  libraries in more than one language has one for each, called the "Go API
  reference", the "Swift API reference", and so on.
- The **protocol** specifies what the software says on the wire, like the
  JMAP object types and methods a server defines, for whoever writes the
  other end.
- The **learning material** teaches a language by way of the project, and
  is called by its own name, like "NerfLearning" or "Learning Go from
  Gizmo", never just "Learning".

An API reference is never called a "manual", nor a manual a "reference".

A section's pages are in a directory named for it: `manual/`,
`reference/`, `protocol/`, and `learning/`.  Several API references are in
`reference/go/`, `reference/swift/`, and the like.  A section of one page
is that page, named for it, like `manual.md`.

## Titles and headings

- Headings, page titles, and menu entries are in sentence case: "Code
  tour", not "Code Tour".  A proper noun keeps its capital, and the word
  after a colon does not get one.
- A site is titled with the bare name of its software, where that will do.
- A numbered unit or chapter is titled "2. Types, methods, and errors",
  with no "Unit", though prose still says "Unit 2".

## Markdown

The sites are built by Zensical, whose Markdown is Python-Markdown's, which
is stricter than most:

- A list needs a blank line before it.
- A second paragraph or a code block inside a list item is indented four
  spaces.

Each site is built with `doc/web/build.sh`, which builds strictly: a link
to a page or an anchor that doesn't exist fails the build.  Build before
committing a change to a page.

## Doc comments

A site's API reference is made from the doc comments of its project's
public declarations, so these are published prose, and follow the rules
above.

- A doc comment carries no signature, like "-- claude".
- A doc comment names another declaration as a link, in the language's own
  form: `[Name]` or `[pkg.Name]` in Go, and ``` ``Name`` ``` in Swift's
  DocC.  The site's build, or DocC, fails on one that doesn't resolve.
