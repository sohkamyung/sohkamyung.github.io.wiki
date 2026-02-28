My wiki for sohkamyung.github.io.

# Custom Metadata

## Reason for adding metadata

To do additional processing on reviews, possibly auto-generating indexes:

- index of short stories (with links) by author. These links may be from:
  - on-line short stories
  - books with short stories (anthologies, collections)
  - magazines
- index of books (with links) by author

## How to add custom metadata

According to this [StackOverflow thread](https://stackoverflow.com/questions/44215896/markdown-metadata-format), one possible format is:

```
[_metadata_:author]: # "daveying"
[_metadata_:tags]: # "markdown metadata"
```

This is to be tested

## Possible metadata tags:

- **title**: title of the short story. May be repeated if found in multiple places (online and in collections / anthologies / magazine). Must be present.
- **book**: title of the book. It may contain multiple **title** stories.
- **author**: author of the story. May be more than one author per story. At least one must be present.
- **editor**: editor of the book. Maybe more than one editor per story. At least one must be present.
- **anchor**: anchor link. Used when linking to a story (via the anchor) found in a collection / anthology / magazine. Optional in other context.
- **entry**: start of an entry. Used to separate multiple entries (containing author / title / anchor) in a file. Meant for multiple entries in a collection / anthology / magazine.

### Examples of tags:

#### On-line short story:

```
[author]: # "Smith Smith"
[title]: # "A story"
```

#### Collection of stories:

The collection has:

```
- [Story 1](#Story1) by Smith Smith
- [Story 2](#Story2) by Jane Jane
```

Metadata entries:

```
[entry]: #
[title]: # "Story 1"
[author]: # "Smith Smith"
[anchor]: # "Story1"
[entry]: #
[title]: # "Story 2"
[author]: # "Jane Jane"
[anchor]: # "Story2"
```

# Ignoring directories

Github Pages should ignore directories (like backend database directories) when generated pages.

Two ways to make Github Pages [ignore directories](https://stackoverflow.com/questions/40104627/ignore-a-path-on-a-github-pages-site):

- add an underscore `_` to the directory name
- add an `exclude` setting to `_config.yml`

[entry]: #
[title]: # "Story 1"
[author]: # "Smith Smith"
[anchor]: # "Story1"
[entry]: #
[title]: # "Story 2"
[author]: # "Jane Jane"
[anchor]: # "Story2"
