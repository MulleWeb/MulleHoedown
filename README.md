# MulleHoedown

#### 💃🏼 Markdown support for mulle-objc

Converts [markdown](https://en.wikipedia.org/wiki/Markdown) to HTML.



| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/MulleWeb/MulleHoedown.svg) [![Build Status](https://github.com/MulleWeb/MulleHoedown/workflows/CI/badge.svg)](//github.com/MulleWeb/MulleHoedown/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for MulleHoedown](https://deepwiki.com/MulleWeb/MulleHoedown)






## API

The API shared with [MulleCMarkGFM](//github.com/MulleWeb/MulleCMarkGFM)
is:

``` objc
- (NSString *) markdownedString;
- (NSData *) markdownedData;
```

plus the flagged variants `markdownedStringWithHTMLFlags:extensions:tocIndent:`
and `markdownedDataWithHTMLFlags:extensions:tocIndent:`. The method names and
flags are shared with MulleCMarkGFM, so source can be moved between the two;
each backend renders with its own native rules, so the output is not meant to be
identical. The flags are the `MULLE_MARKDOWN_HTML_*` and `MULLE_MARKDOWN_EXT_*`
constants.

MulleHoedown also keeps its original methods:

``` objc
- (NSString *) hoedownedString;
- (NSData *) hoedownedData;
```


## Documentation & Guides

* [API Summary](asset/dox/api/toc)


### You are here

![Overview](overview.dot.svg)


## Add

Use [mulle-sde](https://mulle-sde.github.io/) to add MulleHoedown to your project:

``` sh
mulle-sde add github:MulleWeb/MulleHoedown
```

## Install

### Install with mulle-sde

Use [mulle-sde](https://mulle-sde.github.io/) to build and install MulleHoedown and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com//MulleHoedown/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [MulleFoundationBase](https://github.com/MulleFoundation/MulleFoundationBase)             | 🧱 MulleFoundationBase amalgamates Foundations projects
| [mulle-objc-tools](https://github.com/mulle-objc/mulle-objc-tools)             | 📒 Lists mulle-objc runtime information contained in executables.

Download the latest [tar](https://github.com/MulleWeb/MulleHoedown/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/MulleWeb/MulleHoedown/archive/refs/tags/latest.zip) archive and unpack it.

Install **MulleHoedown** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
       -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```

### Platforms and Compilers

All platforms and compilers supported by
[mulle-c11](//github.com/mulle-c/mulle-c11).


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  

