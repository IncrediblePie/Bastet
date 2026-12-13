# Changelog

Notable project changes are recorded here, newest first.

## Unreleased

### Movie details fixes (2026-12-14)

- Mobile banners and details now share one scroll-responsive scrim instead of stacking a separate dimming layer over the fade. Darkness follows the content and reverses when scrolling back, with no artwork movement, blur or delayed animation. Restored pages also refresh the fade for their current scroll position.
- Mobile artwork stays fixed in a stable viewport frame as browser controls expand or collapse; scrolling no longer changes its blur or crop.
- Mobile backdrops retain their original brightness above the title area, with a gradual fade beginning above the logo, darkening through the title area and reaching the page background at the synopsis for readability. The fade follows content through image loading, resizing and scrolling instead of stacking image dimming with a full-screen dark tint.
- Hero trailer autoplay now requires Autoplay previews to be enabled and respects both the app's Reduce motion setting and the system motion preference, including preference changes from another tab.
- Title details become usable without waiting for logo or backdrop requests; artwork still loads independently with the existing failure fallbacks.
- Trailer dialogs constrain playback to the available viewport height and keep the close control accessible on short screens.
- Failed trailer thumbnails retain playable cards with the existing placeholder surface and play icon.
- Reloading details recreates the hero trailer player and discards stale requests and callbacks so eligible previews can autoplay again.
- Retry controls remain hidden for invalid links and titles hidden by preferences.
- Error-card margins stay inside the full-height content area so the back control remains at the top of the page on desktop and mobile.
- Trailer publication years now display for TMDB's ISO timestamps; missing and invalid dates remain omitted.
- Expanded synopses retain their state when the viewport is resized.

### Added

- Added a Library view backed by the shared watchlist and viewing-history storage.
- Added watchlist controls to the featured title and poster cards, with collection counts, empty states, history clearing, and cross-tab refresh.
- Centralized Settings preference persistence through the shared storage module.

### Changed

- Settings confirmations and Profile placeholder messages now use the shared Library toast.
- Added a centered, scroll-linked zoom and subtle parallax to the hero backdrop, with reduced-motion support.
- Watchlist updates now reconcile Library cards in place, preventing unrelated cards from replaying their entrance animation.
- Favorite icons are outlined for unsaved titles and filled when titles are in the watchlist.
- Active navigation, saved hero, and selected Discover filter icons use chromatic theme accents; white and gray accents retain muted gray icons.
- Centered watchlist heart icons and collection-count digits in their circular controls.
- Library notifications use the shared feedback entrance and slide down while fading out; reduced-motion preferences disable both animations.

### Fixed

- Settings now returns to defaults when preferences are cleared in another tab.
