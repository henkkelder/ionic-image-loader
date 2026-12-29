# Changelog

## 22.0.2 - 2026-12-29

- The `img-loader` spinner now disappears after the image has loaded. `isLoading` is updated from an async callback; `markForCheck()` makes Angular refresh the view (Angular 22).

## 22.0.1 - 2026-12-28

- Angular 22 support.
- `ChangeDetectionStrategy.Default` on `img-loader`, so spinner state from an async callback stays visible.
- Peer dependency `@awesome-cordova-plugins/file` extended to `^9.0.0`.
- `tslib` restored as a dependency.

## 22.0.0 - 2026-12-28

- First release for Angular 22.
