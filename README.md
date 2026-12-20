# awesome-objective-c

Objective-C maintenance resources for UIKit applications.

**Developer preview · MIT**

## Choose a starting point

- [Foundation](https://developer.apple.com/documentation/foundation) — Use URL loading and caching APIs for the transport boundary.
- [SDWebImage](https://github.com/SDWebImage/SDWebImage) — Prefer an image pipeline when you need decoding and memory caching.
- [Masonry](https://github.com/SnapKit/Masonry) — Read existing constraint blocks in older projects before migrating views.
- [OCMock](https://ocmock.org/) — Stub protocol collaborators to check callbacks without real network requests.
- [XCTest](https://developer.apple.com/documentation/xctest) — Use expectations to detect missing or duplicate completions.

## Try it

Wrap a thumbnail fetch behind a protocol. Scroll rapidly while returning responses in reverse order. A reused cell must never show the previous item, even if cancellation arrives late.

Search the [catalog](resources.json) with Python 3. Tests check local links and filtering. Verify compatibility, license and availability upstream before adopting.

## Check locally

```sh
python3 -m unittest
python3 search.py 'Foundation'
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
