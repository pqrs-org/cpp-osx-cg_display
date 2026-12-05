[![Build Status](https://github.com/pqrs-org/cpp-osx-cg_display/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-cg_display/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-cg_display/blob/main/LICENSE.md)

# cpp-osx-cg_display

Utilities of `Quartz Display Services`.

## Requirements

cpp-osx-cg_display depends the following classes.

- [pqrs::osx::cg_event](https://github.com/pqrs-org/cpp-osx-cg_event).

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
