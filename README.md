# The Dirichlet generalized Riemann hypothesis

The 337-page manuscript presents a complete, unconditional natural-language
proof of the Dirichlet generalized Riemann hypothesis. It compares two bounds
for the squared covolume of the same family of theta lifts. The prime number
theorem for a fixed modulus converts the resulting prime-power estimate to
the form needed for the zero criterion.

**Authors:** Levent Alpöge and Claude

**Lean-to-natural-language translation:** Kaiwen Jin ([yui.ui.siki@gmail.com](mailto:yui.ui.siki@gmail.com))


## Sources

- [Levent Alpöge's website](https://alpo.ge/) and [original announcement](https://alpo.ge/remark.pdf).
- [Lean formalization (`grh-compact` in `lsernau/grh-lean`)](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/README.md), pinned to commit [`72fead102f663d5c7a407964a13dc0cf9d977207`](https://github.com/lsernau/grh-lean/commit/72fead102f663d5c7a407964a13dc0cf9d977207).
  The fixed-modulus step follows [the prime number theorem argument in the `grh` edition](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeNumberTheorem.lean) at the same commit.
- [Andrew Sutherland's independent verification of this Lean commit](https://math.mit.edu/~drew/shortgrh/).

## Files and build

- [proof-of-GRH.pdf](proof-of-GRH.pdf) is the typeset manuscript.
- `main.tex` is the entry point. The manuscript sections are in `sections/`,
  and `references.bib` is in the repository root.

See [CHANGELOG.md](CHANGELOG.md) for revision history.

From the repository root, generate `main.pdf` with XeLaTeX and BibTeX.

```sh
xelatex main.tex && bibtex main && xelatex main.tex && xelatex main.tex
```

<details>
<summary>Reproduce the release PDF byte for byte</summary>

```sh
(
  set -e
  export SOURCE_DATE_EPOCH=1795708800 FORCE_SOURCE_DATE=1 TZ=UTC
  paper_dir=$PWD
  build_dir=$(mktemp -d)
  trap 'rm -rf -- "$build_dir"' EXIT

  run_xelatex() {
    xelatex -no-pdf -interaction=nonstopmode -halt-on-error -no-shell-escape \
      -output-directory="$build_dir" main.tex
  }

  run_xelatex
  (cd "$build_dir" && BIBINPUTS="$paper_dir:" bibtex main)
  run_xelatex
  run_xelatex
  (cd "$build_dir" && xdvipdfmx -q -E -o main.pdf main.xdv)
  mv "$build_dir/main.pdf" proof-of-GRH.pdf
)
```

If XeLaTeX requests another pass, repeat `run_xelatex` before PDF conversion.

</details>

## License

The English exposition (LaTeX and PDF) and the original repository
documentation are available under Creative Commons Attribution 4.0
International, to the extent the contributors are authorized to grant
these rights. Credit Levent Alpöge and Claude for the proof and Kaiwen Jin
for the English exposition.
[License text](LICENSE) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Material adapted from the upstream Lean projects is subject to the
Apache License, Version 2.0.
[Apache license text](LICENSES/Apache-2.0.txt) · [Upstream notices](LICENSES/NOTICE)

## Acknowledgements

We thank @RayzorYv for pointing out the dimension mismatch and
@cyjin-yl for proposing the correction and providing reproducible Lean checks.

We thank Professor Baiying Liu (Purdue University) for his careful reading
of the manuscript and detailed mathematical feedback.

We thank @rongyulin for pointing out the reversal of the two scales in
the Introduction.
