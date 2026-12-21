# Contributing

Open an issue or a focused pull request for a broken example, clearer documentation or a genuinely useful public-data workflow. Explain what changed and how you verified it.

Use public market reads only in demonstrations. Keep API credentials, private workspace content, copied job descriptions and personal information out of commits and issue reports. Preserve source URLs, timestamps, location classes and unknown values. Avoid automatic bulk requests and distinguish bounded search pages from complete snapshots.

Run the affected Python examples and all notebook code cells from the repository root. Examples need Python 3.10+ and curl. Respect service rate limits; external requests are not deterministic tests. Code contributions use the repository’s MIT License; it does not grant rights over third-party API data.

## Update the job-search skill

The [production discovery artifact](https://withpanta.com/.well-known/agent-skills/panta-job-search/SKILL.md) is the source for this repository's installable copy. Make instruction changes in Panta first. After those changes are released, refresh the copy from production and include it in a pull request.

```sh
curl --fail --silent --show-error \
  https://withpanta.com/.well-known/agent-skills/panta-job-search/SKILL.md \
  -o skills/panta-job-search/SKILL.md
```

Check the file against the digest in the [Agent Skills index](https://withpanta.com/.well-known/agent-skills/index.json) and verify a local installation with the Skills CLI.
