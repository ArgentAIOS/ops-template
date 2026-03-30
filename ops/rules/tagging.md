# Release Tag Conventions

## Format

```
v<year>.<month>.<day>.<sequence>
Example: v2026.4.1.1
```

- Sequence starts at 1 and increments for each release on that day
- Beta tags: `v2026.4.1.1-beta.1`

## Rules

1. **Tags are immutable.** Once pushed, NEVER move or delete.
2. **Always increment.** If v2026.4.1.3 exists, the next is v2026.4.1.4.
3. **Build and verify before tagging.**
4. **Every tag should have release notes** (GitHub Release or changelog).

<!-- Customize the tag format for your project if needed -->
