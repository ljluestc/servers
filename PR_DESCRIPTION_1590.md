# Summary
Fix trailing whitespace problems in the filesystem server by adding configurable trailing-whitespace trimming for both `write_file` and `edit_file`.

This directly addresses issue #1590, where assistant-driven edits could introduce trailing spaces/tabs that then trigger lint failures and cleanup loops.

# Problem
The filesystem server currently writes text content exactly as provided in both:
- `write_file` (via `writeFileContent`)
- `edit_file` (via `applyFileEdits`)

When generated edits include trailing spaces/tabs, those are preserved in the file, which frequently causes lint failures in repositories that enforce no trailing whitespace.

# Root Cause
In commit `b477af5c0404bf53d6643f73fda1e126dd27a935`, the older edit matching/options pipeline was simplified. After that change, the write/edit path no longer had behavior users relied on to reduce whitespace-related churn, and both write/edit operations now preserve trailing whitespace from input by default.

# What Changed
## Code
- Added internal helper in `src/filesystem/lib.ts`:
  - `trimTrailingWhitespaceInContent(text)` to remove trailing spaces/tabs (`[ \t]+$` per line).
- Updated `writeFileContent(...)`:
  - New optional parameter `trimTrailingWhitespace` (default `true`).
  - Applies trailing-whitespace trimming before writing (including atomic rename path).
- Updated `applyFileEdits(...)`:
  - New optional parameter `trimTrailingWhitespace` (default `true`).
  - Applies trailing-whitespace trimming to final edited content before diff generation and write.

## API / Tool Schema
Updated `src/filesystem/index.ts`:
- `write_file`:
  - Added input: `trimTrailingWhitespace` (boolean, default `true`).
  - Handler now passes this option into `writeFileContent`.
- `edit_file`:
  - Added input: `trimTrailingWhitespace` (boolean, default `true`).
  - Handler now passes this option into `applyFileEdits`.

This preserves backward compatibility for typical usage while allowing explicit opt-out (`false`) when preserving trailing whitespace is intentional.

## Tests
Updated `src/filesystem/__tests__/lib.test.ts` with regression coverage:
- `writeFileContent`:
  - trims trailing whitespace by default
  - preserves trailing whitespace when trimming is disabled
- `applyFileEdits`:
  - trims trailing whitespace in edited output by default
  - preserves trailing whitespace when trimming is disabled

## Documentation
Updated `src/filesystem/README.md`:
- `write_file` inputs now document `trimTrailingWhitespace`
- `edit_file` inputs now document `trimTrailingWhitespace`

# Validation
Executed in `src/filesystem`:
- `npm test` ✅
- `npm run build` ✅

# Impact
- Default behavior now produces cleaner edits/writes and reduces lint churn.
- Users who need to preserve trailing whitespace can explicitly set `trimTrailingWhitespace: false`.

Co-Authored-By: Oz <oz-agent@warp.dev>
