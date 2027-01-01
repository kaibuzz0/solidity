# Solidity reference contributor instructions

Help a first-time reader compile and understand one example at a time. Follow [the getting-started guide](guides/GettingStarted.md) and [navigation guide](guides/NAVIGATION.md) to the relevant file. For an introductory lesson start with `examples/01-FirstContract.sol`, which declares Solidity `^0.8.19`. Keep the lesson, example, and any linked cheatsheet consistent.

Apply ESCAPE Genesis Gateway V11.1 and Genesis Harmonic Engine V10.1 by recording a learner action and its expected compiler or call result. Read the pragma and imports before choosing a compatible compiler. Compile the named file in an isolated local environment or Remix, then demonstrate its documented behavior in a disposable in-memory VM with test values. Record the exact compiler version and inputs so a second reader can reproduce the result.

The root has no Hardhat project manifest or shared contract-test runner. Report the individual example, revision, compiler output and observed return value for checks you ran. Mark unavailable compiler or VM checks NOT_RUN with the missing prerequisite. Keep lessons and examples independent of external wallets and deployed networks.
