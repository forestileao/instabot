# AGENTS.md

## Overview
Insta Bot automates Instagram follow/unfollow through the website's private
`graphql` and `web/friendships` endpoints, not the official API. `start()`
logs in with a username and password, starts two background threads, and
returns. `main.py` passes only `target_username` and `verbose=False`, leaving
`hoped_foll=2000` and `unfollow_all_not_followers=True`.
- Target follow path: a non-empty `target_username` sets `self.other_user`
  true, so `while ... or self.other_user` repeats the same mapped target
  followers indefinitely.
- Suggested-user follow path: an empty target maps the logged-in account's
  followers, but follows suggestions rather than that list. The loop uses
  the initial `self.foll_num` snapshot; follows do not increase it, so
  `hoped_foll` does not measure progress. A snapshot already `>= hoped_foll`
  skips the loop. The unfollow thread also remaps `self.foll_num`.
- Unfollow path: unfollows accounts you follow that do not follow you back.
  The default `unfollow_all_not_followers=True` keeps its loop condition true.

## Repository layout and execution context
- `insta_bot/main.py`: loads credentials and calls `InstaBot.start()`.
- `insta_bot/src/insta_bot.py`: all bot behavior and request helpers.
- `insta_bot/cache/`: cache files, resolved relative to the source file,
  not the process working directory.
- `setup.py`: installs `insta_bot` only, not `insta_bot.src`; installing the
  package does not install the `src` import path used by `main.py`.
- `tests/test_insta_bot.py`: offline tests with mocked requests and file I/O.

The application expects `insta_bot/` as its working directory for
`from src.insta_bot import InstaBot` and opening `./credentials.json`.
Do not run `main.py` during development checks: it logs into Instagram and
follows and unfollows real accounts.

## Checking changes
There are no linters and no CI. These offline checks need no credentials or
network, only Python 3 and `requests` installed.

Working directory: repository root (both commands).
```sh
python3 -m py_compile insta_bot/main.py insta_bot/src/insta_bot.py
python3 tests/test_insta_bot.py
```
`tests/test_insta_bot.py` inserts the package directory on `sys.path`
itself, so do not prescribe `python3 -m unittest`.

Working directory: `insta_bot/` (import check). From the repository root,
use a subshell so this check leaves your working directory unchanged:
```sh
(cd insta_bot && python3 -c "from src.insta_bot import InstaBot")
```

## Conventions and behavioral restrictions
- Reuse constants and helpers. Do not re-inline them.
- `_connection_url` must stay a compact variables string. Do not switch it
  to `json.dumps`. Suggested-user requests keep `json.dumps`.
- Follow and unfollow status lines print as `[status_code]` with no trailing
  newline.
- Standard library plus `requests` only; do not add other third-party
  dependencies without updating `setup.py`.
- All bot behavior lives on `InstaBot` with `snake_case` method names.
- Console progress uses a leading `>`, `***`, or `[*]` marker.
- Never hard-code usernames, passwords, or tokens in source. Credentials are
  read from `credentials.json` at runtime.
- Do not commit real values to `insta_bot/credentials.json`. It ships with
  placeholders and is not excluded by `.gitignore`.

## Known behavioral traps
Do not fix these or the loop behavior described above unless the task says so.
- Cache mapping stops and writes only when the collected count exactly
  equals the stop count (reported connection count, or the target `limit`);
  a failed response can also break mapping without a write. There is no
  next-page check. `target-followers.json` is dumped from `self.followers`,
  not `self.user_followers`. `.gitignore` lists `target-followes.json`: keep
  that typo; `target-followers.json` is not ignored.
- Stale hashes: `FOLLOWERS_QUERY_HASH`, `FOLLOWING_QUERY_HASH`, and
  `SUGGESTED_QUERY_HASH` are tied to Instagram's frontend build and can go
  stale.
- Dead unfollow cap: the 50-per-pass cap in `_unfollow_non_followers()` does
  nothing. `count = 1` is set inside the `for` loop, so `count >= 50` never
  breaks, and `count` is incremented only for accounts that already follow
  back.
- Bare `except:` in `_follow_batch` prints `> Error in suggested` and waits
  3 minutes, including on the target-follower path where the message is
  misleading.
- `map_followers()`, `map_user_followers()`, and `map_following()` read
  `self.verbose`, which only `start()` sets. Calling one before `start()`
  raises `AttributeError`.
- `login()` does not stop `start()` on authentication failure or
  `ConnectionError`. Both threads still start, and later use of
  `self.user_id` fails.
- Login prints `> Erron on login authentication`. Keep the `Erron` typo; do
  not correct it.
