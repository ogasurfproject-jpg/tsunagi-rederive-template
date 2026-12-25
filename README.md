# tsunagi-rederive-template

Make one night's [TSUNAGI](https://github.com/ogasurfproject-jpg/tsunagi) board again in your own repository, from
the commits that night's board names, and get a signed receipt of what came out.

## Three steps

1. **Use this template** (top right), then **Create repository**. Make it public (see "Cost" below).
2. In your new repository: **Actions**, then **rederive**, then **Run workflow**. Leave `board_commit` empty for the
   latest night.
3. Read the result in the run's summary: the verdict (`same`, `differs` or `not_re_derivable`), the night's board core
   and the one your run made.

Only if you want your run shown on the board's page: the last job prints one line. Either

- add it to `ops/tsunagi/rederivations.json` of ogasurfproject-jpg/tsunagi by pull request, with a comma after the line
  before it, and sign off the commit (`git commit -s`: the project asks a DCO sign-off of every commit). The pull
  request is checked at once, the way the board will read the line; or
- open an issue on ogasurfproject-jpg/tsunagi holding that line, from the account that owns your repository (for an
  organization, one of its public members), and it is added for you.

A line is added only at the request of its repository's owner.

## What runs

- **night**: finds the night's board commit (read only).
- **rederive**: `tsunagi-rederive.yml` of ogasurfproject-jpg/tsunagi at one pinned commit. One job per row of that
  night's board runs that row's own code, its authors' code, at the commit the board names, with a read only token
  and no secret. A scoring job runs no row's code: it rebuilds each row's record from that job's own log, scores the
  board and compares its board core with the night's. A last job attests the result with `actions/attest`
  (Sigstore: no key, no secret).
- **receipt**: prints the line for `rederivations.json`.

The rows' jobs get a token that can only read this repository, which holds these three files. Each job has only the
permissions it needs; they are written next to each job in `.github/workflows/rederive.yml`.

If your account or organisation allows only selected actions, allow the reusable workflow `ogasurfproject-jpg/tsunagi`
and the actions it pins: `actions/checkout`, `actions/setup-python`, `actions/setup-node`, `actions/setup-dotnet`,
`actions/setup-go` and `actions/attest`.

## Time and cost

Measured on 2026-12-25 (the board of 2026-12-24, 51 rows): about 4 minutes on the clock, 31 runner minutes in all,
54 jobs. GitHub's standard hosted runners are free in public repositories. In a private repository the minutes count
against your plan, attestations may not be offered on your plan, and an attestation that is made is not in the public
log; this template is meant to be used as a public repository.

## What `same` shows, and what it does not

`same`: from the commits the night's board names, your run made a board whose core (the board without the times and
the raw printed output, defined in tools/tsunagi/REDERIVE.md, section 1) has the same sha256 as the night's.

It does not show that the corpora or the referee are right, or that anyone is independent of anyone. `differs` lists
the cells that came out different; `not_re_derivable` lists the rows that could not run. Either is a finding, and the
run stays green. A red run means no board could be made at all.

## The attestation is public and permanent

For a public repository the attestation goes to the public Sigstore transparency log (Rekor) and cannot be removed. Its
certificate names your repository, the workflow and its commit, and the run. Its content is the result: commits,
board cores, the verdict and the cells that differ. It holds no secret.

## The pin

`rederive.yml` calls `tsunagi-rederive.yml` at one commit, written twice (after `@` and as `tools_commit`, the same
40 hex). When the definition of the board core changes, a result made at an older commit is named on the board's page
but not compared. Then set both to the latest commit of ogasurfproject-jpg/tsunagi main.

## License

MIT, the same as ogasurfproject-jpg/tsunagi.
