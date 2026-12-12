# Tidy the repo for general use

## Conversation Evidence

> user (turn 1): "there is some new work to tidy up the repo and make this ready for general consumption"
> user (turn 1): "Clean up comments, simplify comments that are overly explanatory, remove comments that would guide future agents in the wrong direction such as reinforcing work on top of workarounds or hacks"
> user (turn 1): "Review the README.me for any false statements and flag them for review"
> user (turn 1): "Brevity is king, assume the reader has at least some basic understanding of OIDC, Docker and Tailscale and remove cruft or overly wordy explanations"
> user (turn 1): "Humanize the README.md file and any comments still remaining using the skill"
> user (turn 1): "Check that the health check for Goldfinger is valid and not hallucinated by comparing with code and fixing it if it's wrong"
> user (turn 1): "Update the coderabbit config to ignore all files in the .flow directory and descendants in code reviews"
> user (turn 2, correction): "Something smells in the docker-compose.yaml file at line 106, it references `ko-app`. The spec should also plan to investigate this as a problem as the standard pattern is to land binaries in `/app`"
> user (turn 3, correction): "Another claim to validate in this spec is whether the healthcheck on the Fly.io example will keep the app running despite the warm start claims and configuration, and whether these are conflicting use cases that need clarification in docs or the IaC YAML."
> user (turn 3, correction): "Fix the release.yml line 67 issue too within the scope of this spec."

## Goal & Context

The repository is being prepared for general use by operators and contributors outside the original author's sessions. Its comments, README and review configuration were written during development, mostly by and for coding agents, and carry process residue, over-explanation and claims nobody has re-checked against the code. This work makes the repository read as a finished project. [paraphrase] [strategy:Documentation]

<!-- Source: 40% user / 50% [paraphrase] / 10% [inferred] -->

## Architecture & Data Models

No new components. The change touches comments and prose in the existing source files, configuration files, workflows and example deployments, the README, and the CodeRabbit configuration. The Goldfinger health check has three parts that must agree: the `--healthcheck` command line flag, the `/healthz` endpoint it probes, and the health check settings in the Docker Compose and Fly.io examples. [inferred]

## Edge Cases & Constraints

- A comment that records a non-obvious reason (a constraint, a trade-off, a security decision) is shortened, not removed. Only comments that restate the code, narrate its history or point a future change toward building on a workaround are removed. [inferred]
- A workaround or hack that a comment currently justifies is reported, never changed, because this work is not a behaviour change. [inferred]
- A README statement that a reader must be able to rely on (an environment variable, a flag, a default, an endpoint, a security warning) keeps its meaning through the brevity and humanizing passes. [inferred]
- Files owned by tooling or by flow-next are out of scope: `CHANGELOG.md`, `.flow/`, `STRATEGY.md`, `SPEC.md`, lockfiles and generated SARIF or coverage output. [inferred]

## Acceptance Criteria

- **R1:** Comments in the Go source, tests, workflows, `mise.toml`, `hk.pkl`, `rumdl.toml`, `.ko.yaml`, and the Docker Compose and Fly.io examples are shortened where they over-explain, and removed where they would steer a future change toward building on a workaround or hack. No code, configuration value or test assertion changes. Errors: a comment whose removal would leave a non-obvious constraint undocumented stays, shortened. [paraphrase]
- **R2:** Every factual statement in the README is compared with the code, configuration and examples it describes. Each statement that is false or unsupported is listed for review, with the file and line that contradicts it, in the pull request description and the task summary. The listed statements are not silently rewritten. Errors: a statement that cannot be checked from the repository is listed as unverified, not as false. [paraphrase] [strategy:Documentation]
- **R3:** The README is cut for a reader who already knows OIDC, Docker and Tailscale: explanations of those technologies and repeated or ceremonial prose are removed. Every flag, environment variable, default, endpoint and warning an operator needs remains. Errors: no error surface beyond R2, since a removed fact would show as a README statement the code still needs documented. [paraphrase] [strategy:Documentation]
- **R4:** The README and the comments that remain after R1 are passed through the humanizer skill. [paraphrase]
- **R5:** The Goldfinger health check is verified against the code: the `--healthcheck` flag, the `/healthz` endpoint and its responses, the exit codes, the README description, and the Compose and Fly.io health check settings all agree with what the code does. The container health check is shown to work in the built image, which has no shell. Anything that disagrees with the code is corrected to match the code. Errors: a disagreement that only a code change can resolve is reported, not changed. [paraphrase]
- **R6:** The CodeRabbit configuration excludes every file in the `.flow` directory and its descendants from code reviews, and the configuration still validates. Errors: no error surface beyond validation. [paraphrase]
- **R7:** The `/ko-app/goldfinger` path in the Compose health check is investigated as a suspected problem, because the usual place for a container's binary is `/app`. The finding states what path the published image actually uses (its entrypoint is `/ko-app/goldfinger`, as read from `ghcr.io/arrrgi/goldfinger:latest`), why, whether the Compose health check and every other reference to the binary path work with it, and what it would take to land the binary in `/app` instead, with a recommendation. The finding is delivered in the pull request description and the task summary. Errors: if the path is wrong for the image, the reference is corrected to match the image; the image layout and the publish workflow are not changed here. [paraphrase]
- **R8:** The Fly.io example's health check is validated against Fly's documentation for two questions: whether it keeps the machine running, and whether it conflicts with the scale-to-zero settings and the "quick cold start" claim. The answer is stated where the example is described, in the `fly.toml` comments and the README, and in the pull request description. Errors: a point Fly's documentation does not settle is marked as inferred, and a configuration value that the finding suggests changing is reported with a recommendation, not changed. [paraphrase]
- **R9:** The `uses:` reference on line 67 of `release.yml` is checked against GitHub's workflow syntax documentation. A reference that is invalid is corrected to the documented form; a valid one is left as written, and either way the finding is recorded in the pull request description and the task summary. Errors: no error surface beyond the documentation check. [paraphrase]

## Boundaries

- No change to runtime behaviour, dependencies, workflow logic, image layout or test assertions. [inferred]
- `CHANGELOG.md`, `.flow/`, `STRATEGY.md`, `SPEC.md` and generated files are not edited. [inferred]
- README statements found false are flagged, not fixed, unless they are part of the health check (R5). [paraphrase]

## Decision Context

The health check is the one place where "flag for review" yields to "fix": the request asks for it to be corrected against the code, and a wrong health check breaks container orchestration. Comment cleanup only deletes or shortens text, so workarounds that comments currently justify surface as reported follow-ups and are never changed in this work. [inferred]
