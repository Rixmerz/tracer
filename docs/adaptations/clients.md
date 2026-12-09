# Adaptation: clients you cannot update

TRACER separates deploying from releasing with flags, and rolls back by
deploying the previous version. Both assume the team controls what runs.
Mobile apps, desktop apps, devices, SDKs and integrations installed by
customers break that assumption: a store review delays every release, old
versions stay in use for months, and a release cannot be taken back. This
adaptation answers how to keep slices deployable and releases reversible
when the client is in the user's hands.

## 1. Principles

1. **The server decides, the client shows.** Behaviour that may change
   lives on the server or in remote configuration, not in the binary.
2. **Every flag is remote.** A client feature is shipped dark and turned on
   from the server, per version and per group.
3. **Old versions are users.** The API keeps serving every supported
   version; the oldest supported version is a decision, not an accident.
4. **A client release is a train.** Slices land in the trunk continuously;
   the client ships on a fixed rhythm with whatever is ready and dark.

## 2. Supported versions

- Publish a **support window** (default: the versions released in the last
  6 months, or those used by more than 2 % of active users).
- Every API change is compatible with every supported version, or uses
  expand and contract (shared pieces adaptation, section 5) spread over the
  window.
- Contract tests run against the API with each supported client version's
  expectations.
- **Forced update** is a written rule: which versions, what the person sees,
  and how they continue. Used for security or broken payments, not for
  convenience.

## 3. Releasing

- **Release train:** a fixed rhythm (default: every two weeks), with a
  cut-off and the store's review time in the forecast.
- **Staged rollout** in the store (a percentage of users) plus remote flags
  per group (method, phase 5, partial releases).
- **Rollback** is turning the flag off. When code cannot be hidden, the fix
  is a new version through an expedited review, so the release lane names
  who asks for it.
- **Kill switch:** each new client feature can be turned off remotely
  without a new version.

## 4. Testing

- Critical flows run on the supported versions of the client against the
  trunk of the server, at least before each server release.
- The device matrix (systems, sizes, slow networks, offline) comes from
  real usage data, not guesses.

## 5. Metrics

| Metric | Shows |
| --- | --- |
| Users on unsupported versions | Whether the window and forced update work |
| Time from trunk to users, per client | Real cycle time with review and adoption |
| Crashes and errors per version | Whether a version must be stopped |
| API changes that broke an old version | Missing contract tests |

## 6. Edge cases

| Situation | Response |
| --- | --- |
| A store rejects the version | The train moves; the slices stay dark in the trunk; the next version carries them |
| A field user cannot update (no network, managed device) | Count them in the support window; the server keeps the old shape until they age out |
| Web and mobile share an MEV | The MEV's release step names each client; the metric is read per client |
