# Vantage updates

The newest Vantage APK and its version file, read by the app to offer updates.

- Version: 5.0.7 (2026-12-24)
- SHA-256: `5169a9f248f92f13db9bfc246ae9e64ad4d3df964d53a268450c9eee93663789`

What changed:

- 5.0.7
- A file saved to a key right after a failed deletion, containing exactly the same data as before, is now kept on restart.
- The void note (vantage.void) now carries a generation counter. The side with the higher counter wins when the app starts; equal or absent counters fall back to 5.0.6's merge. Any file noted after a successful save is never removed by the retry at startup.
