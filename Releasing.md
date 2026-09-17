# Releasing

```bash
git tag v0.1.0
git push origin v0.1.0
```

The tag name must start with `v`. GitHub Actions builds `Sonoscribe.app` and attaches `Sonoscribe-macos-arm64.zip` to the GitHub Release.
