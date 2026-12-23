# Check a download

Two questions, two checks. The install script makes the first one always, and the second one where it can.

| Question | Check |
|---|---|
| Did the file arrive whole? | Its checksum, in `SHA256SUMS` |
| Did our project build it? | Its build attestation: a signed note from GitHub that says which project, version and workflow built this very file |

Releases from 0.1.0-beta.9 on have attestations. Older ones have none.

## Let the script do it

1. Install GitHub's own command, [`gh`](https://cli.github.com), and sign in with `gh auth login`.
2. Run the script as in [Getting started](Getting-started#1-install-the-anyway-command):

   ```
   sh install.sh --require-attestation
   ```

It says `build attestation ok`, or it installs nothing.

Without `--require-attestation`, and without `gh`, it says `build attestation: NOT checked` and installs after the checksum alone.

## Do it by hand

For the Windows `.zip` this is the only way. Download the file and `SHA256SUMS` from the [release page](https://github.com/Anyway-Audio/anyway-stream/releases/tag/v0.1.0-beta.13). Then, on Linux:

```
grep ' anyway-0.1.0-beta.13-x86_64-unknown-linux-gnu' SHA256SUMS | sha256sum -c
```

<!-- CHECKSUMS 0.1.0-beta.13: fill in here once the release page is out -->

On a Mac, use `shasum -a 256 -c` in place of `sha256sum -c`, and `aarch64-apple-darwin` in the name. It must end in `OK`. Then:

```
gh attestation verify anyway-0.1.0-beta.13-x86_64-unknown-linux-gnu.tar.gz \
  --repo Anyway-Audio/anyway-stream \
  --signer-workflow Anyway-Audio/anyway-stream/.github/workflows/release.yml \
  --source-ref refs/tags/v0.1.0-beta.13 \
  --deny-self-hosted-runners
```

If it ends with an error, do not use the file. Tell us.

## What this does not show

- That the program has no faults. It shows where it was built, and from which source.
- You still trust GitHub, the signing service (Sigstore), and us.
- The Mac command is not signed with an Apple Developer ID.
- With `cargo install`, cargo checks the crates against crates.io's checksums.

The whole story: [docs/verifying-downloads.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/verifying-downloads.md).
