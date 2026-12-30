# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- initialized project with readme, changelog, and action file to get things
  started.
- publish new version flow
- add files to the action to be committed along with the version bump
- fixed all of the linting, build, and validation issues across all of the
  linters

### Fixed

- a repository with no version tags bumps from 0.0.0 and its release notes skip
  the previous tag
- tags that are not full SemVer versions, such as a floating `v1` major tag, are
  skipped instead of failing the bump with `Invalid Version: 1`
