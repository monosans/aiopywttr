# Changelog

[Semantic Versioning](https://semver.org/)

## [3.1.6] - 2026-12-23

- Type checkers accept `weather()` without a `language` again, as in `await wttr.weather("Paris")`, and see the English model it returns.

## [3.1.5] - 2026-11-15

- Declare typing-extensions as a dependency on Python before 3.13, where aiopywttr takes `TypeVar` from it. It used to come only through pydantic.

## [3.1.4] - 2026-11-15

- Require pydantic 2.5 and aiohttp 3.8 or newer. 3.1.3 asked for pydantic 2.10 and aiohttp 3.12.4, more than aiopywttr needs. Before pydantic 2.5, `aiopywttr.Wttr()` fails with `AttributeError`, because `validate_call` can't wrap `__init__` of a class with `__slots__`.

## [3.1.3] - 2026-11-15

- Require pydantic 2.10 or newer. Older versions don't work: with 2.0 aiopywttr doesn't import, from 2.4 to 2.7.1 the response models don't load once typing-extensions 4.12 or newer is installed, and up to 2.9 `inspect.iscoroutinefunction(Wttr.weather)` is `False` and a validation error of `Wttr.weather` is titled "weather" instead of "Wttr.weather".
- Require aiohttp 3.12.4 or newer. Before it, closing the session left its TLS connections open, and every request ended in `ResourceWarning: unclosed transport`.
- Describe the package on PyPI as a typed asyncio Python client for the wttr.in weather API, with keywords, classifiers and links to the changelog and the issue tracker.

## [3.1.1] - 2026-11-07

- Load only the models of the language a request asks for, not those of all 76, which takes roughly 400 ms off `import aiopywttr`. pywttr-models 2.1.1, now required, imports each language's models the first time they are used, and `Wttr.weather` no longer has pydantic evaluate its return type, `pywttr_models.AnyModel`, on import.

## [3.1.0] - 2026-11-04

- Support all 76 languages wttr.in has. pywttr-models 2.1.0, now required, adds the 41 that were missing, such as `Language.ES` (Spanish), `Language.JA` (Japanese) and `Language.PT` (Portuguese). wttr.in translates most of them only in part, and gives untranslated descriptions in English. Each one has a `weather()` overload, so type checkers know its model.

## [3.0.8] - 2026-11-03

- With the default base URL, requests go to `https://wttr.in/<location>` again instead of `https://wttr.in//<location>`, which wttr.in answered with a redirect. This saves a round trip on every request.
- Declare pydantic as a dependency, since aiopywttr imports it directly.

## [3.0.7] - 2026-10-15

- The examples in the `Wttr` and `Wttr.weather` docstrings run as written: they now wrap `async with` in `asyncio.run`.

## [3.0.6] - 2026-10-15

- New documentation at <https://monosans.github.io/aiopywttr>: a guide with an example for each task and an API reference that describes every response field with its unit.
- Shorter docstrings that describe every argument, the error raised for an unknown location, and that `close()` also closes a session you passed.

## [3.0.5] - 2026-10-15

- Upload [PEP 740](https://peps.python.org/pep-0740/) attestations to PyPI, so you can verify that the distributions were published from the GitHub Actions workflow of this repository.

## [3.0.4] - 2026-10-14

- Drop support for Python 3.10.
- Don't require typing-extensions.

## [3.0.3] - 2026-06-08

- Drop support for Python 3.9.
- Migrate docs to GitHub Pages.

## [3.0.2] - 2025-10-09

- Improve JSON parsing performance.

## [3.0.1] - 2024-12-12

- Add stricter default request timeout.

## [3.0.0] - 2024-12-08

- New context manager based API focusing on correct and performant HTTP session management.
- Switch to Pydantic v2. This also improves performance.
- Previously all model fields were strings, now some are int or float.

## [2.3.0] - 2023-09-05

- Raise the minimum required version of Python from 3.7 to 3.8.
- Add a new more flexible and simpler API consisting of `aiopywttr.get_weather` function and `aiopywttr.Language` enum. The old `aiopywttr.Wttr` API still works, but is marked deprecated.

## [2.2.2] - 2023-07-08

- Lower minimum required Python version from 3.7.2 to 3.7.

## [2.2.1] - 2023-07-06

- Add documentation.

## [2.2.0] - 2023-04-22

- Reexport models from pywttr-models.

## [2.1.0] - 2022-11-26

- Add support for Galician language.

## [2.0.2] - 2022-11-26

- Allow keyword-only arguments of public methods to be positional.

## [2.0.1] - 2022-08-15

- Raise minimum required Python version from 3.7 to 3.7.2.
- Add docstring to `__init__.py`.
- Add `from __future__ import annotations` to all modules.
- Use relative imports.

## [2.0.0] - 2022-06-13

- Remove unsupported languages.

## [1.0.2] - 2022-06-03

- Update dependencies.

## [1.0.1] - 2022-04-16

- Use `__slots__`.

## [1.0.0] - 2022-02-21

- Rewrite everything.

## [0.1.3] - 2022-01-26

- Use `parse_obj` method for models.
- Automatically call `raise_for_status`.
- Check if session is not closed.

## [0.1.2] - 2022-01-02

- Raise `ClientResponseError` if status_code >= 400.

## [0.1.1] - 2021-12-12

- Initial release.
