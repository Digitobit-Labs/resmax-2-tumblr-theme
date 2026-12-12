# Resmax 2.0 — Tumblr Theme

Resmax 2.0 is a modern, responsive Tumblr theme for publishing stories,
images, audio, and video. It pairs an editorial post layout with flexible
appearance controls, mobile-friendly navigation, and Tumblr-native post
actions. Designed by Neeraj Mourya and developed by Digitobit.

> **Status:** Active development. Resmax 2.0 is separate from the original
> Resmax theme; the original theme remains unchanged.

## Features

### Layout and Tumblr content

- Responsive masonry layout that adapts to post height, viewport size, and
  media loading.
- Infinite loading of older posts as readers reach the end of the page.
- Support for Tumblr text, photo, panorama, photoset, video, audio, quote,
  link, chat, and answer posts, including reblog trails and embedded NPF
  content.
- Edge-to-edge post media and link thumbnails, with captions and text kept
  within the card layout.
- Custom accent-colored HTML5 audio controls for Tumblr audio embeds, with
  play/pause, seeking, track title, elapsed and total time, and mute controls.
- Custom accent-colored controls for Tumblr-hosted HTML5 video, including
  play/pause, seeking, elapsed and total time, mute, and fullscreen. Third-party
  video embeds retain their provider's controls.
- Tumblr-native Like and Reblog actions, post dates, tags, note counts, and
  permalink links.
- Per-post sharing menu with Facebook, X/Twitter, Pinterest, Reddit, email,
  embed, copy link, and open post actions.

### Navigation and appearance

- Desktop sidebar with a visibility toggle and a mobile off-canvas navigation
  drawer.
- Optional Search, Archive, Social Links, and Sidebar Credit controls. Archive
  visibility is synchronized across desktop, sidebar, and mobile navigation.
- Search opens and focuses from the desktop header; the mobile drawer includes
  its own search form.
- System-aware light and dark appearance, with a manual switch whose selection
  is remembered in the browser.
- Customizable accent, light and dark background, surface, and text colors.
- Uploadable background image that covers the screen, with adjustable image
  blur, overlay opacity, and separate light- and dark-theme overlay colors.
- Shared glass blur and transparency controls for the header, sidebar, post
  cards, notes, and comments surfaces.
- Respect for Tumblr's built-in Show Title, Show Description, and Show Avatar
  appearance settings.
- Optional Google Analytics 4 integration. Analytics loads only when a valid
  measurement ID is configured.
- Optional Disqus comments on post permalink pages.
- RSS feed, Tumblr favicon, and description metadata support.

### Tumblr Customizer options

- Font family and font size controls for the site title, site description,
  headings, and paragraphs.
- Editable Profile Role and Journal Heading text. The journal heading appears
  on the index page, and the old journal description is removed.
- Visibility switches for Search, Archive Link, Social Links, Post Dates,
  Post Tags, Notes Count, Like Button, Reblog Button, and Sidebar Credit. These
  switches are enabled by default and control the corresponding theme features.
- Footer credit is fixed in the theme and is not a Customizer option.

## Repository contents

| File | Description |
| --- | --- |
| `theme.html` | Complete Tumblr theme source, including Tumblr template markup, CSS, and JavaScript. |
| `README.md` | Project overview, feature list, installation instructions, and development notes. |

## Installation

1. Download `theme.html` from this repository.
2. Sign in to Tumblr and open **Settings**.
3. Select the blog you want to customize.
4. Open **Custom theme** and choose **Edit HTML**.
5. Back up the existing theme code.
6. Replace the editor contents with the complete contents of `theme.html`.
7. Preview the theme and check the layout, post formats, navigation, media
   controls, appearance switch, and Tumblr actions.
8. Save after confirming the preview behaves as expected.

Tumblr's theme editor and available customization options may change. Use the
current Tumblr customization interface.

## Customization

Open the theme in Tumblr's **Edit HTML** editor or inspect `theme.html` in this
repository. The Tumblr Customizer exposes:

- Accent, light and dark background, surface, text, and overlay colors.
- Background image upload, image blur, overlay opacity, shared glass blur, and
  shared glass transparency.
- Font families and sizes for the site title, site description, headings, and
  paragraphs.
- Profile Role and Journal Heading text.
- Social profile URLs for Facebook, Instagram, YouTube, LinkedIn, GitHub, and a
  personal website.
- Optional GA4 measurement ID and Disqus shortname.
- Visibility switches for Search, Archive Link, Social Links, Post Dates, Post
  Tags, Notes Count, Like Button, Reblog Button, and Sidebar Credit.

The appearance follows the visitor's system preference initially. Visitors can
choose light or dark mode manually using the appearance switch.

## Development notes

- Preserve Tumblr template tags and matching block pairs when editing the
  theme.
- Preserve Tumblr's native Like and Reblog output so those actions remain
  functional.
- Test both legacy Tumblr post formats and NPF content, including audio and
  video embeds inside text posts.
- Provider-hosted iframe media may use controls that the theme cannot style;
  the custom media controls apply to HTML5 audio and Tumblr-hosted HTML5 video.
- Test short and long posts, missing media thumbnails, delayed media loading,
  infinite loading, and different viewport widths.
- A successful HTML, CSS, or JavaScript syntax check does not guarantee that
  Tumblr-specific template tags and live Tumblr interactions work correctly.

## Browser testing checklist

- [ ] Desktop sidebar visibility toggle and desktop header search work.
- [ ] Tablet and mobile navigation opens and closes as a drawer; drawer search
      works.
- [ ] System light/dark preference is applied on first visit; manual selection
      overrides it and persists.
- [ ] Search and Archive switches control every navigation location.
- [ ] Profile title, description, and avatar follow Tumblr's built-in display
      options.
- [ ] Text, photo, panorama, photoset, video, audio, quote, link, chat, and
      answer posts render correctly, including reblogs and NPF embeds.
- [ ] Custom controls work for Tumblr-hosted HTML5 audio and video; provider
      embeds remain usable.
- [ ] Like, Reblog, sharing, post dates, tags, note counts, and permalink links
      work as configured.
- [ ] Background image, overlay, blur, glass, and typography options affect
      their intended surfaces and text.
- [ ] GA4 does not load without a valid measurement ID; Disqus appears only
      when configured on a post permalink.
- [ ] Masonry spacing remains consistent after media loads and older posts are
      appended.
- [ ] RSS, favicon, archive, and Tumblr page links work.

## Credits

The theme credits in `theme.html` are:

- **Design:** Neeraj Mourya
- **Development:** Digitobit — [digitobit.com](https://digitobit.com)

The fixed footer reads “Designed by Neeraj Mourya · Developed by Digitobit”
and includes the blog's RSS link.

## License

No license has been specified yet. Unless a license is added to this
repository, all rights are reserved by the respective copyright holder.
Please contact the project owner before redistributing or reusing the theme.
