<!-- markdownlint-disable-file MD041 -->
## Summary

<!-- What does this PR change, and why? Link the issue it addresses. -->

## Safety invariants

<!-- Does this change touch a README invariant (capability scope, single use,
expiry, revocation, ledger commit before execution, human approval)? If so,
say how, per CONTRIBUTING.md. Otherwise write "None touched." -->

## Testing

- [ ] `ruff check .`
- [ ] `mypy src`
- [ ] `pytest` (offline; no external API calls)
- [ ] `python examples/example.py`

## Checklist

- [ ] Conventional commit messages (`feat:`, `fix:`, `docs:`, `chore:`)
- [ ] `CHANGELOG.md` updated if behavior changed
- [ ] Version changes threaded through `PartitionKey` where applicable
