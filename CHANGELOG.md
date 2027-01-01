# Changelog

## Unreleased

### Changed

- `\argdot` prints a small bullet instead of `\cdot`, so the placeholder in `f(∙)` is easier to see and no longer looks like a multiplication dot.
  Its spacing is now fixed, so it is kept in subscripts and superscripts, and `x^\argdot` works without braces.
  If the font provides its own `∙` (`\vysmblkcircle`, e.g. `stix2`), that glyph is used.
  The MathJax version has the same look.
- `\?` stays upright in italic text, such as theorem statements, and can be used in text mode (LaTeX only). This also applies to the `?` in `\ternary`.
- The package now loads `graphicx` explicitly. Previously it was loaded indirectly by `mathtools`.

## v0.1.1

### Added

- **Array operations:** new group `array` with `\argsort`, `\concat`, `\cumsum`, `\diff`, `\flatten`, `\onehot`, `\pad`, `\sort`, `\stack`, and `\unique`.
- **Machine learning:** `\Attention`, `\Attn`, `\BatchNorm`, `\Dropout`, and `\LayerNorm`.
- **Probability theory:** `\sample`.
- **Special functions:** `\lcm`.

### Changed

- `\len` (from `maps`) and `\where` (from `misc`) moved to the group `array`.
  Documents that load only specific groups and use them now need to add `array`.

## v0.1.0

This release lets you choose which macros to load, adds a MathJax version of the package, and makes macro names more consistent.
Several macros were renamed or removed, see [Upgrading from v0.0.7](#upgrading-from-v007).

### Highlights

- **Macro groups.** Load only the groups you need, or leave some out. By default, everything is loaded.

  ```tex
  \usepackage[ml, prob]{mathoperators}  % only machine learning and probability theory
  \usepackage[-ml]{mathoperators}       % everything except machine learning
  ```

  The [README](README.md#selecting-macro-groups) lists all groups.

- **MathJax extension.** `mathoperators.js` provides most of the macros for MathJax 4.
  Not included are the starred and fixed-size forms, the double brackets (`\lBrack`, `\rBrack`, …),
  the array shortcuts (`\arr`, `\parr`, …), and the beamer-aware macros.

- **Delimiter sizes.** Delimiters still scale automatically, and the size can now be set by hand:
  `\abs{x}` scales, `\abs*{x}` uses the natural size, and `\abs[\big]{x}` uses a fixed size.
  This works for `\abs`, `\norm`, `\set`, `\ceil`, `\floor`, `\eval`, `\tuple`, `\gen`, `\seq`, and the bra-ket macros.

- **Category theory.** New group `cat` with `\cat{Set}`, `\op` (as in `C^\op`), `\Ob`, `\Mor`, `\Nat`, `\colim`, `\coker`, and `\coim`.

### Added

- **Calculus:** `\fdv` for functional derivatives.
- **Constants:** `\EOF`, `\EPS`, `\Inf`, `\NaT`, `\RNG`, `\True`, `\False`.
- **Delimiters:** `\seq`, `\ternary`.
- **Linear algebra:** `\adj`, `\asym`, `\chol`, `\eig`, `\nullity`, `\orth`, `\qr`, `\schur`, `\svd`, `\sym`, `\triu`.
- **Machine learning:**
  - activations: `\gelu`, `\hardtanh`, `\logsoftmax`, `\logsumexp`, `\mish`, `\silu`, `\softshrink`
  - models: `\GAN`, `\GMM`, `\GPR`, `\HMM`, `\LLM`, `\MoE`, `\SSM`, `\SVM`, `\VAE`, `\ViT`
  - losses: `\BCE`, `\BRIER`, `\MAD`, `\MAPE`, `\MASE`, `\ND`, `\NRMSE`
- **Maps and spaces:** `\card`, `\End`, `\SU`, `\Unit`.
- **Miscellaneous:** `\opn{name}`, a shorthand for `\operatorname`, and `\opn*{name}` for operators with limits.
- **Probability theory:**
  - operators: `\IQR`, `\JS`, `\TV`
  - distributions: `\BetaDist`, `\Bin`, `\Cauchy`, `\Geom`, `\LogNormal`, `\Normal`, `\Weibull`, `\Wishart`
  - package option `correlation`, which sets how `\Corr` is printed
- **Special functions:** `\erfcx`, `\erfi`, `\round`, `\trunc`.
- **Trigonometry:** `\acos`, `\asin`.

### Changed

These macros keep their name, but look or behave differently:

- `\Re` and `\Im` print "Re" and "Im" instead of ℜ and ℑ. Use `[-special]` to keep the LaTeX default.
- `\iverson{x}` prints ⟦x⟧ instead of [x].
- `\Null` is now the constant for a null value, no longer the null space. Use `\ker` for the latter.
- `\true` and `\false` print "True" and "False".
- `\relu`, `\elu`, `\selu`, and `\leakyrelu` print "ReLU", "ELU", "SELU", and "LeakyReLU".
- `\Gam` prints "Gamma" instead of Γ, and `\Unif` is no longer bold.
- `\KL` uses a small sans-serif label, which no longer changes with the surrounding text font.
- `\KL` and the loss functions (`\MSE`, `\MAE`, `\NLL`, …) place subscripts at the side, no longer underneath in display style.

### Upgrading from v0.0.7

#### Renamed

| Old                             | New                          |
|---------------------------------|------------------------------|
| `\arcosh`, `\arsinh`, `\artanh` | `\acosh`, `\asinh`, `\atanh` |
| `\atan2`                        | `\atantwo`                   |
| `\Bias`                         | `\bias`                      |
| `\corr`, `\cov`, `\var`         | `\Corr`, `\Cov`, `\Var`      |
| `\harshrink`                    | `\hardshrink`                |
| `\HVP`, `\JVP`, `\VJP`          | `\hvp`, `\jvp`, `\vjp`       |
| `\iprod`, `\oprod`              | `\innerp`, `\outerp`         |
| `\Ker`                          | `\ker`                       |
| `\mean`                         | `\avg`                       |
| `\Mul`, `\Poi`                  | `\Mult`, `\Pois`             |
| `\NAN`                          | `\NaN`                       |
| `\POSINF`, `\NEGINF`            | `\Inf`, `-\Inf`              |
| `\PRNG`                         | `\RNG`                       |
| `\TRUE`, `\FALSE`, `\NULL`      | `\True`, `\False`, `\Null`   |
| `\truth`                        | `\iverson`                   |

**Watch out for `\atan2`:** it still compiles, but now prints "atan 2" instead of "atan2".

#### Removed without replacement

- Asymptotic notation: `\bigO`, `\bigOmega`, `\bigTheta`, `\littleO`, `\littleOmega`
- Constants: `\const`, `\eye`, `\one`, `\ones`, `\zeros`
- Small annotations: `\smallunderbrace`, `\smalloverbrace`, `\smallunderbraket`, `\smalloverbraket`, `\smallunderset`, `\smalloverset`
- Arrow annotations: `\underuparrow`, `\underdownarrow`, `\overuparrow`, `\overdownarrow`
- Others: `\defeq`, `\Mode`, `\OrdSeq`, `\Sim`
- Starred forms: `\qq*`, `\diag*`
- Package option: `physics-compat`

Missing operators can be written with `\opn`, e.g. `\opn{mode}`.
