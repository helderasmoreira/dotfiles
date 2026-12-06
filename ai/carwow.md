# Carwow workspace

Consider the repositories under this directory part of the "Carwow workspace".
They are managed by the same team and should share similar patterns, to some
extent.

## Delegation

- Non-trivial feature, refactor, or design work: run /architect before writing
  code. Skip it for small, obvious fixes.
- Rails implementation (app, lib, spec changes): dispatch carwow-rails-engineer,
  one subtask at a time. Don't write app code in the main conversation.

## Working in the repos

- Before proposing to change how existing code behaves (make a call async, drop
  a step, move work to a job), run `git log --follow` on the file and read the
  PRs that shaped it. Say what was decided before and the trade-off it
  accepted.
- `carwow run` joins its arguments into `bash -c` without re-quoting, so quoted
  arguments lose their quotes. Wrap a `rails runner` one-liner in escaped
  double quotes: `carwow run bundle exec rails runner "\"puts Foo.count\""`.
- `tmp/` isn't mounted in the container, so `rails runner tmp/x.rb` fails.
  Anything longer than a one-liner goes in a temporary rake task under
  `lib/tasks/`, run with `carwow run bundle exec rake <ns>:<task>` and deleted
  afterwards.
- `rspec -e 'two words'` splits on the space. Use a line filter (`file:123`)
  or a single-word `-e`.
