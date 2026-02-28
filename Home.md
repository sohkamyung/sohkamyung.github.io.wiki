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

- **title**: title of the story. May be repeated if found in multiple places (on line and in collections / anthologies / magazine). Must be present.
- **author**: author of the story. May be more than one author per story. At least one must be present.
- **anchor**: anchor link. Used when linking to a story (via the anchor) found in a collection / anthology / magazine. Optional in other context.
- **entry**: start of an entry. Used to separate multiple entries (containing author / title / anchor) in a file. Meant for multiple entries in a collection / anthology / magazine.

### Examples of tags:

#### On-line short story:

```
[_metadata_:author]: # "Smith Smith"
[_metadata_:title]: # "A story"
```

#### Collection of stories:

The collection has:

```
- [Story 1](#Story1) by Smith Smith
- [Story 2](#Story2) by Jane Jane
```

Metadata entries:

```
[_metadata_:entry]: # "1"
[_metadata_:title]: # "Story 1"
[_metadata_:author]: # "Smith Smith"
[_metadata_:anchor]: # "Story1"
[_metadata_:entry]: # "2"
[_metadata_:title]: # "Story 2"
[_metadata_:author]: # "Jane Jane"
[_metadata_:anchor]: # "Story2"
```

[_metadata_:entry]: # "1"
[_metadata_:title]: # "Story 1"
[_metadata_:author]: # "Smith Smith"
[_metadata_:anchor]: # "Story1"
[_metadata_:entry]: # "2"
[_metadata_:title]: # "Story 2"
[_metadata_:author]: # "Jane Jane"
[_metadata_:anchor]: # "Story2"
