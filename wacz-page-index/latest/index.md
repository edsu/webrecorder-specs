# WACZ Page Index

## Status of This Document

**Note:** this draft was written by Claude, an AI model from Anthropic, working with Ed Summers, from a reading of the wabac.js prototype's code. It has not yet been reviewed by the prototype's author.

This document is a draft of a potential specification. It has no official standing of any kind and does not represent the support or consensus of any standards organization.

It describes a format prototyped in wabac.js (the `wacz-index-work` branch), so that it can be discussed and implemented elsewhere. Where the prototype and this document differ, or where the prototype leaves a choice open, the difference is listed under [Open Questions](#open-questions).

Feedback on this proposal is strongly encouraged. Please open <a href="https://github.com/webrecorder/specs/issues/">GitHub issues</a> with any questions or to suggest use cases.

## Abstract

A WACZ Page Index lets a replay client find which of many [[WACZ]] files holds a given page, by reading a few small blocks of a sorted index over HTTP Range requests. It is packaged as a WACZ of its own, the *index WACZ*, which sits on the same static web host as the WACZ files it indexes. A collection of any number of WACZ files can then be replayed from static files, without a server to answer page queries and without the client opening every WACZ first.

## Conformance

As well as sections marked as non-normative, all authoring guidelines, diagrams, examples, and notes in this specification are non-normative. Everything else in this specification is normative.

The key words MAY, MUST, MUST NOT, SHOULD and SHOULD NOT in this document are to be interpreted as described in BCP 14 [[RFC2119]] [[RFC8174]] when, and only when, they appear in all capitals, as shown here.

## Terminology

- **WACZ**: a web archive package, as defined in [[WACZ]].
- **Content WACZ**: a WACZ that holds archived web content, listed in a page index.
- **Index WACZ**: a WACZ, as defined in this document, that holds a page index.
- **Page index**: a sorted, gzip-compressed file of page index lines.
- **Page index line**: one line of a page index, mapping one captured page to the content WACZ that holds it.
- **Summary**: the `pages.idx` file, which lists the first key and location of each block of the page index.
- **Searchable URL**: the normalized, sortable form of a URL used as a CDXJ key, also called SURT, as defined in [[CDXJ]].

## Introduction

*This section is non-normative.*

A web archive is often too large for one WACZ. It may be crawled on a schedule, split to fit storage limits, or assembled from separate crawls of related sites, and [[MULTI-WACZ]] describes a manifest that groups such files. To replay a page from a group of WACZ files, a client needs to know which file holds it.

There are two common answers today:

1. **The client opens the files.** It reads each WACZ's `pages/pages.jsonl`, or searches each WACZ's own CDXJ index, until it finds the page. Opening a remote WACZ takes several round trips (the end of the ZIP, the directory, the index summary, an index block), so a first page view gets slower with every file in the group, and a group of thousands of files is impractical.
2. **A server answers.** The manifest gives a `pagesQueryUrl`, and a server looks the page up in its own index. This is fast, but the collection can no longer be served as static files.

A page index is a third answer. It is a CDXJ-like index of pages, built once for the whole group and stored as one more file next to the content WACZs. It uses the same structure as a WACZ's own compressed CDXJ index: lines sorted by searchable URL, compressed in independent gzip blocks, with a small summary of each block's first key, as in a ZipNum sharded index [[PYWB-ZIPNUM]]. A client reads the summary once, then one block per lookup, and opens only the content WACZ that holds the page.

<pre class="example" title="A collection on a static host">
epa-archive/
├── index.wacz
├── archive.epa.gov-001.wacz
├── archive.epa.gov-002.wacz
├── ...
└── www.epa.gov-001.wacz
</pre>

## Index WACZ

An index WACZ is a ZIP file laid out like a [[WACZ]], with these differences:

- Its `datapackage.json` MUST set `profile` to `page-index-wacz`.
- It MUST contain a summary at `pages.idx`, at the root of the ZIP.
- It MUST contain the page index file or files that the summary refers to.
- It is not required to contain the `archive` and `indexes` directories or `pages/pages.jsonl`. A client MUST NOT look for archived content in an index WACZ.

The `resources` list in `datapackage.json` MUST include the summary and every page index file, with `path`, `bytes` and `hash`, as in [[WACZ]]. The `datapackage.json` MAY include the descriptive properties defined in [[WACZ]], such as `title`, `description` and `created`, which describe the collection as a whole.

Files in the index WACZ SHOULD be stored without ZIP compression, since the page index is already gzip compressed and a client reads it by byte range.

<pre class="example" title="datapackage.json of an index WACZ">
{
  "profile": "page-index-wacz",
  "title": "EPA Web Archive",
  "created": "2026-12-20T12:00:00Z",
  "resources": [
    {
      "name": "pages.idx",
      "path": "pages.idx",
      "hash": "sha256:…",
      "bytes": 48213
    },
    {
      "name": "pages.pdx.gz",
      "path": "pages.pdx.gz",
      "hash": "sha256:…",
      "bytes": 21934871
    }
  ]
}
</pre>

## Page Index

A page index is a text file of page index lines in UTF-8, sorted in the same order as a [[CDXJ]] file: by searchable URL, then by timestamp.

Each page index line MUST have three components separated by single spaces (0x20):

1. the searchable URL of the page
2. the 14-digit timestamp of the capture
3. a JSON block, serialized on one line

The JSON block MUST contain:

- `url`: the URL of the page as captured
- `source`: the content WACZ that holds the capture, as described in [Locating Content WACZ Files](#locating-content-wacz-files)

The JSON block MAY contain other properties, such as `title`, as long as they do not interfere with these.

<pre class="example" title="Page index lines">
gov,epa)/climate-change 20261107182243 {"url":"https://www.epa.gov/climate-change","source":"www.epa.gov-001.wacz"}
gov,epa,archive)/ 20261031111501 {"url":"https://archive.epa.gov/","source":"archive.epa.gov-004.wacz"}
</pre>

The lines MUST be compressed as a series of independent gzip members, each holding a run of whole lines, concatenated into one file, so that each member can be read and decompressed on its own. A member SHOULD hold no more than a few thousand lines, so that a lookup reads little data. The file SHOULD use the `.pdx.gz` extension.

### Summary

The summary, `pages.idx`, is an uncompressed text file with one line per gzip member of the page index, in the same order.

Its first line MUST be a metadata line: the text `!meta 0`, a space, and a JSON object that MUST contain:

- `format`: the string `pdxj-gzip-1.0`
- `filename`: the path of the page index within the index WACZ, used for every block that does not name its own

Every other line describes one block, with the same three components as a page index line:

1. the searchable URL of the first line in the block
2. the timestamp of the first line in the block
3. a JSON block that MUST contain `offset` and `length`, the byte position and size of the gzip member within the page index file, and MAY contain `filename`, to name a different page index file within the index WACZ, and `digest`, a hash of the member

<pre class="example" title="pages.idx">
!meta 0 {"format":"pdxj-gzip-1.0","filename":"pages.pdx.gz"}
com,example)/ 20250101000000 {"offset":0,"length":18803}
gov,epa)/climate-change 20261107182243 {"offset":18803,"length":17260}
gov,epa,archive)/ 20261020093412 {"offset":36063,"length":19114}
</pre>

## Locating Content WACZ Files

The `source` of a page index line MUST be either a fully qualified URL of a content WACZ, or a POSIX path relative to the URL of the index WACZ, as in [[MULTI-WACZ]].

A relative `source` keeps a collection portable: the index WACZ and the content WACZs can be moved to another host together without rebuilding the index.

## Processing Model

To replay a page from a collection with an index WACZ, a client:

1. Opens the index WACZ, reads `datapackage.json`, and finds that its `profile` is `page-index-wacz`.
2. Reads `pages.idx` in full, and checks that its `format` is `pdxj-gzip-1.0`.

To find the content WACZ for a page URL and a requested time, the client:

1. Computes the searchable URL of the page URL.
2. Finds the last summary line whose searchable URL is less than the page's, and every summary line after it whose searchable URL equals the page's. A block's summary line gives only its first key, so the page's lines can begin at the end of the block before the first exact match, and can continue across several blocks.
3. Reads each of those blocks from the page index by byte range, using its `offset` and `length`, and decompresses it.
4. Collects the page index lines whose searchable URL matches.
5. Chooses the line whose timestamp is closest to the requested time.
6. Opens the content WACZ named by its `source`, and replays the page from it as from any WACZ, using that WACZ's own CDXJ index.

A client MAY keep the lines it has read and the content WACZs it has opened, for later lookups.

If no line matches, the page is not in the collection, and the client SHOULD report it as not found rather than opening content WACZs to search them.

## Open Questions

*This section is non-normative.*

- **Subresources.** A page index lists pages, not every captured URL. When a page's stylesheet, script or image was captured in a different content WACZ from the page, for example in a collection made of separate crawls of related hosts, the index does not say where to find it. Should a page index be allowed to include subresources, or should there be a separate URL index with the same structure?
- **Resolving `source`.** The prototype passes `source` unchanged to the client as the content WACZ's name and path. This draft resolves a relative `source` against the URL of the index WACZ; this needs to be confirmed.
- **Referring to an index from a manifest.** The prototype loads the index WACZ as the replay source itself. A [[MULTI-WACZ]] manifest, or a `collection.json` with the `multi-wacz-package` profile, could instead name a page index, so that the same collection can be opened either way.
- **Packaged or bare files.** The prototype packages the page index in a WACZ, which lets a client open it with the same code as any WACZ, gives it metadata and hashes through `datapackage.json`, and means the summary and the blocks are replaced together. A bare `pages.idx` and page index file next to the content WACZs would work the same way over HTTP Range requests, could be built with ordinary tools, and could be named directly from a manifest. Should this document allow both, or require one?
- **Other content WACZ metadata.** The prototype adds a content WACZ by its `source` alone, so it has no `hash` to verify the file against. Should the index WACZ also list the content WACZs, with hashes and sizes, in its `datapackage.json`?
- **Summary format.** The prototype also accepts tab-separated summary lines (prefix, filename, offset, length), as in pywb's ZipNum format. Should this document allow both?
- **Name.** The prototype uses `page-index-wacz` for the profile and `pdxj-gzip-1.0` for the format. A future index of all captured URLs would need names that fit alongside these.

## Acknowledgements

The format was designed and prototyped by Ilya Kreymer in wabac.js.
