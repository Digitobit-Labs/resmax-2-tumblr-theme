# Resmax 2.0 --- Tumblr Theme

A modern, responsive Tumblr theme featuring a masonry-style post layout,
an off-canvas sidebar, system-aware light and dark appearance, and
native Tumblr post actions. Designed by Neeraj Mourya and developed by
Digitobit.

> **Status:** Active development. Resmax 2.0 is a separate theme from
> the original Resmax theme. The original theme is intentionally left
> unchanged.

## Features

-   **Responsive masonry layout** that accommodates Tumblr posts with
    different content heights.
-   **Tumblr post formats** including text, photo, photoset, video,
    audio, quote, link, chat, and answer posts.
-   **Edge-to-edge media** for photo, video, photoset, and link
    thumbnail content, while retaining card padding for other post
    content.
-   **Native Tumblr actions** using Tumblr's own Like and Reblog
    controls.
-   **Post tags and dates** with theme customization options.
-   **Off-canvas sidebar** for smaller screens and a sidebar show/hide
    control across desktop, tablet, and mobile layouts.
-   **Light and dark appearance**, following the operating system
    preference by default, with a manual switch in the sidebar.
-   **Search, navigation, archive, and about links**.
-   **Tumblr theme customization options** for colors, profile role,
    social links, post metadata, and footer credit.
-   **RSS feed and favicon support** using Tumblr theme variables.

## Repository contents

  -------------------------------------------------------------------------
  File                                  Description
  ------------------------------------- -----------------------------------
  `resmax-2.0-tumblr-theme-v1.7.html`   Complete Tumblr theme HTML source.

  `README.md`                           Project overview and installation
                                        instructions.
  -------------------------------------------------------------------------

The theme is delivered as a single HTML file containing Tumblr theme
markup, CSS, and JavaScript.

## Installation

1.  Download the latest theme HTML file from this repository.
2.  Sign in to Tumblr and open **Settings**.
3.  Select the blog you want to customize.
4.  Open **Custom theme** and choose **Edit HTML**.
5.  Back up your current theme code before making changes.
6.  Replace the editor contents with the complete contents of the Resmax
    2.0 HTML file.
7.  Preview the theme and check the layout, post formats, navigation,
    appearance switch, and Tumblr actions.
8.  Save only after confirming that the preview behaves as expected.

Tumblr's theme editor and available customization options may change.
Always use Tumblr's current theme customization interface.

## Customization

Open the theme in Tumblr's **Edit HTML** editor or inspect the HTML
source in this repository.

The theme exposes customization settings through Tumblr theme metadata,
including:

-   Accent color
-   Dark and light background colors
-   Dark and light surface colors
-   Dark and light text colors
-   Profile role
-   Social profile URLs
-   Website URL
-   Footer credit
-   Visibility options for search, social links, post dates, post tags,
    notes count, Like button, Reblog button, and sidebar credit

The appearance mode follows the visitor's system preference by default.
Visitors can override it using the appearance switch in the sidebar.

## Development notes

-   Keep Tumblr template blocks intact, including their opening and
    closing tags.
-   Preserve Tumblr's native `{LikeButton}` and `{ReblogButton}` output
    so the controls remain functional.
-   Test each Tumblr post type in the Tumblr theme preview and on the
    published blog.
-   Test with short and long posts, missing media thumbnails, delayed
    image loading, and different viewport widths.
-   Masonry positions are recalculated as cards resize; verify the
    layout after media has loaded.
-   Do not assume that a successful HTML or JavaScript syntax check
    guarantees that Tumblr-specific template tags or interactions work
    in the live Tumblr environment.

## Browser testing checklist

-   [ ] Desktop: sidebar visibility toggle works.
-   [ ] Tablet and mobile: sidebar opens and closes as an off-canvas
    drawer.
-   [ ] System light/dark preference is detected on first visit.
-   [ ] Manual appearance switch overrides the system preference.
-   [ ] Text, photo, photoset, video, audio, quote, link, chat, and
    answer posts render correctly.
-   [ ] Like and Reblog controls work while signed in to Tumblr.
-   [ ] Post tags and dates appear when enabled and available.
-   [ ] Media reaches the card edges where intended.
-   [ ] Masonry spacing remains consistent after images and videos load.
-   [ ] Search, navigation, archive, RSS, and permalink links work.

## Credits

-   **Design:** Neeraj Mourya
-   **Development:** Digitobit
-   **Website:** [digitobit.com](https://digitobit.com)

## License

No license has been specified yet. Unless a license is added to this
repository, all rights are reserved by the respective copyright holder.
Please contact the project owner before redistributing or reusing the
theme.
