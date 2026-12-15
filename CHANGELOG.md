# CHANGELOG

> Package changelog.

<section class="release" id="unreleased">

## Unreleased (2026-12-15)

<section class="commits">

### Commits

<details>

-   [`963c77b`](https://github.com/stdlib-js/stdlib/commit/963c77b0686ecf6e7b281782797697637f7236a4) - **refactor:** use `constants/float32/nan` in `math/base/special/binomcoeff` [(#17487)](https://github.com/stdlib-js/stdlib/pull/17487) _(by Kartik)_
-   [`2b568bd`](https://github.com/stdlib-js/stdlib/commit/2b568bd727177f95feae9cd3f940084030631b50) - **build:** compile C++ Boost benchmarks with C++14 [(#16556)](https://github.com/stdlib-js/stdlib/pull/16556) _(by Mara Averick)_
-   [`b542995`](https://github.com/stdlib-js/stdlib/commit/b5429954e481f5f484fe45386d12ddd527157389) - **test:** migrate `math/base/special/binomcoeff` to ULP-based assertions [(#14572)](https://github.com/stdlib-js/stdlib/pull/14572) _(by Philipp Burckhardt)_
-   [`a092ede`](https://github.com/stdlib-js/stdlib/commit/a092edebd55a2514135088f5261375e8f83fdcde) - **test:** migrate `math/base/special/binomcoeff` to ULP-based testing [(#11720)](https://github.com/stdlib-js/stdlib/pull/11720) _(by Mandeep2333, Athan Reines)_
-   [`9229dd7`](https://github.com/stdlib-js/stdlib/commit/9229dd78fa82c5f863dbc51a9588314d53a97c44) - **bench:** refactor to use string interpolation in `math/base/special` [(#11386)](https://github.com/stdlib-js/stdlib/pull/11386) _(by Karan Anand)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 6 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Karan Anand
-   Kartik
-   Mandeep2333
-   Mara Averick
-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.1.1">

## 0.1.1 (2026-02-08)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.1.0">

## 0.1.0 (2026-01-30)

<section class="features">

### Features

-   [`35f5f7a`](https://github.com/stdlib-js/stdlib/commit/35f5f7a596e36f3faca5977838ee681df521139c) - add `math/base/special/binomcoeff` [(#7000)](https://github.com/stdlib-js/stdlib/pull/7000)

</section>

<!-- /.features -->

<section class="reverts">

### Reverts

-   [`4a75f6d`](https://github.com/stdlib-js/stdlib/commit/4a75f6df054e6d718e40a37737938996ddd43006) - undo commits adding tests for full code coverage

</section>

<!-- /.reverts -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`72d37f3`](https://github.com/stdlib-js/stdlib/commit/72d37f32cd8f38d0a073abe5180969af294dc975): update signature to accept floats

    -   User code should behave similarly in the primary case of providing integer-valued input values. However, no longer will real-values truncate. Now, real-valued inputs will result in `NaN`, which is, arguably, better behavior, as real-to-integer truncation can be a source of silent bugs.

</section>

<!-- /.breaking-changes -->

<section class="commits">

### Commits

<details>

-   [`4a75f6d`](https://github.com/stdlib-js/stdlib/commit/4a75f6df054e6d718e40a37737938996ddd43006) - **revert:** undo commits adding tests for full code coverage _(by Philipp Burckhardt)_
-   [`f275965`](https://github.com/stdlib-js/stdlib/commit/f275965c27882f0dcae4b9caf28e12c7f9b834ad) - **test:** add tests to achieve full coverage in `binomcoeff` _(by Philipp Burckhardt)_
-   [`72d37f3`](https://github.com/stdlib-js/stdlib/commit/72d37f32cd8f38d0a073abe5180969af294dc975) - **refactor:** modify C implementation to accept `float` values instead of `int32` in `math/base/special/binomcoeff` [(#7946)](https://github.com/stdlib-js/stdlib/pull/7946) _(by Gunj Joshi, Athan Reines)_
-   [`6b79837`](https://github.com/stdlib-js/stdlib/commit/6b7983771d584610fb460be6d521a98976e4da5e) - **bench:** fix C target in Makefile _(by Karan Anand)_
-   [`999cdb2`](https://github.com/stdlib-js/stdlib/commit/999cdb245ef44457920ac1fdc0d0e4dc67862e75) - **test:** remove non-number inputs from `NaN` test cases _(by Karan Anand)_
-   [`dc36e99`](https://github.com/stdlib-js/stdlib/commit/dc36e99948cf35b754e3038323926ba8a0f50d04) - **refactor:** remove redundant `f32` conversions _(by Karan Anand)_
-   [`26cd960`](https://github.com/stdlib-js/stdlib/commit/26cd96031731d66badef65b3c7160491d7b12ba6) - **bench:** move PRNG out of loop and update Makefiles _(by Karan Anand)_
-   [`35f5f7a`](https://github.com/stdlib-js/stdlib/commit/35f5f7a596e36f3faca5977838ee681df521139c) - **feat:** add `math/base/special/binomcoeff` [(#7000)](https://github.com/stdlib-js/stdlib/pull/7000) _(by Karan Anand, stdlib-bot)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 4 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Gunj Joshi
-   Karan Anand
-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

