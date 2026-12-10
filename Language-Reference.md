> This page is a snapshot of the [maintained repository source](https://github.com/j-balkovec/Lemma/blob/main/docs/reference/index.md). Update the source first when changing the documentation.

# Lemma language reference

This reference describes the implemented language through [v0.17](https://github.com/j-balkovec/Lemma/blob/main/docs/specs/v0.17.md), including exact mechanical quantities, sampled integration, root-bracketing and earlier packets.
The plain-text program executes one line at a time, in order, in a session. Each
`lemma` code block is an independent example: a `# =>` comment pins the exact
plain-text result of the preceding expression. Error messages include a location
and a suggested repair. The language version v0.17 is distinct from the VS Code
extension version.

- [Syntax and precedence](https://github.com/j-balkovec/Lemma/wiki/Syntax-and-Precedence)
- [Scalar functions](https://github.com/j-balkovec/Lemma/wiki/Scalar-Functions)
- [Calculus](https://github.com/j-balkovec/Lemma/wiki/Calculus)
- [Algebra and substitution](https://github.com/j-balkovec/Lemma/wiki/Algebra-and-Solving)
- [Structures and linear algebra](https://github.com/j-balkovec/Lemma/wiki/Structures-and-Linear-Algebra)
- [Exact mechanical quantities](https://github.com/j-balkovec/Lemma/wiki/Exact-Mechanical-Quantities)
- [Logic and domains](https://github.com/j-balkovec/Lemma/wiki/Logic-and-Domains)
- [Constants](https://github.com/j-balkovec/Lemma/wiki/Constants)
- [Diagnostics](https://github.com/j-balkovec/Lemma/wiki/Diagnostics)
- [Infoview operation labels](https://github.com/j-balkovec/Lemma/wiki/Infoview-Operation-Labels)

The source and tests take precedence if an older specification differs. See
[the language guide](https://github.com/j-balkovec/Lemma/wiki/Getting-Started) for a practical introduction,
[versioned specifications](https://github.com/j-balkovec/Lemma/blob/main/kernel/specs/README.md) for historical
contracts, [the VS Code guide](https://github.com/j-balkovec/Lemma/wiki/VS-Code) for the host, and
[ADR 0012](https://github.com/j-balkovec/Lemma/blob/main/docs/decisions/0012-exact-calculation-only.md) for the removal of
plotting. No plotting syntax is built in: `plot` is an ordinary identifier.
