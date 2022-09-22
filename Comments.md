Comments are a way to add information to the Fluent file that does not interfere with the content itself. Comments are "ignored" by the parser and can be used for anything that shouldn't be the messages or terms themselves. They can be used to describe the outline of the file or document messages.

In Fluent comments are declared by using a `#`-Symbol at the start of a line and end at the end of that line.

```ftl
# This Source Code Form is subject to the terms of the Mozilla Public
# License, v. 2.0. If a copy of the MPL was not distributed with this
# file, You can obtain one at http://mozilla.org/MPL/2.0/.

### Localization for Server-side strings of Firefox Screenshots

## Global phrases shared across pages

my-shots = My Shots
home-link = Home
screenshots-description =
    Screenshots made simple. Take, save, and
    share screenshots without leaving Firefox.

## Creating page

# Note: { $title } is a placeholder for the title of the web page
# captured in the screenshot. The default, for pages without titles, is
# creating-page-title-default.
creating-page-title = Creating { $title }
creating-page-title-default = page
creating-page-wait-message = Saving your shot…
```