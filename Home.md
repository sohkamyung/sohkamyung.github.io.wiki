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

- **entry**: (**required**) start of an entry. Also used to separate multiple entries (containing author / title / anchor) in a file for short stories in an anthology / collection.
- **title**: title of the short story. May be repeated if found in multiple places. Must be present.
- **book**: title of the book. Multiple **title** entries can follow in an anthology / collection.
- **author**: author of the story. May be more than one author per story. At least one must be present.
- **editor**: editor of the book. Maybe more than one editor per story. At least one must be present.
- **anchor**: anchor link. Used when linking to a story (via the anchor) found in a collection / anthology / magazine. Optional in other context.

### Examples of tags:

#### On-line short story:

```
[entry]: #
[author]: # "Smith Smith"
[title]: # "A story"
```

#### Collection of stories:

The anthology "Best Stories", edited by Editor Editor, has:

```
- [Story 1](#Story1) by Smith Smith
- [Story 2](#Story2) by Jane Jane and Joe Joe
```

Metadata entries:

```
[entry]: #
[book]: # "Best Stories"
[editor]: "Editor Editor"
[entry]: #
[title]: # "Story 1"
[author]: # "Smith Smith"
[anchor]: # "Story1"
[entry]: #
[title]: # "Story 2"
[author]: # "Jane Jane"
[author]: # "Joe Joe"
[anchor]: # "Story2"
```

> [!NOTE]
> A story can have multiple entries spread over multiple locations, since it can appear multiple times in a magazine, on-line, or anthology

### Example JSON databases from entries

Short stories:

```
{
  author: "Author 1",
  titles:
  [
    {
      "title": "Title 1",
      "ref":
      [
        {
          "type": "online"
          "location": "<path to file>",
        }
      ],
      "title": "Title 2",
      "ref":
      [
        {
          "type": "online"
          "location": "<path to file>"
        },
        {
          "type": "collection",
          "location": "<path to file>#anchor-id"
        },
        {
          "type": "anthology",
          "location": "<path to file>#anchor-id"
        }
      ]
    }
  ]
}
```

> [!NOTE]
> Yet to be verified if JSON is valid

# Ignoring directories

Github Pages should ignore directories (like directory containing the backend database) when generated pages.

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
