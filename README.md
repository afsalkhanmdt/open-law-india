# Temporary staging branch — do not merge

This branch was created as a staging workaround when GitHub's API timed out writing to the large legal archive. It is **not** the proposal workflow and must never be merged into `main`: the branch does not include the inherited legal corpus.

[The original archive on main](https://github.com/afsalkhanmdt/open-law-india/tree/main) remains unchanged and is the intended default branch.

## Intended workflow

Every public legislative proposal receives its own branch based on `main` and an open pull request against `main`. Do not merge draft legislation. After official enactment, verify the official published text and commencement dates and update the pull request before merging.

The [draft bill](proposals/india/software-security-and-user-protection-bill.md) and [revised contribution guide](CONTRIBUTING.md) are preserved here solely as staging material until the proper branches can be created. Do not target this temporary branch for new public submissions.
