# jest-runtime

## 31.0.0-next.0

### Major Changes

- Drop support for Node.js versions 18, 20 and 25. The supported range is `^22.22.2 || ^24.15.0 || >=26.0.0` ([#16628](https://github.com/jestjs/jest/pull/16628))
- Drop support for `typescript@5.4`, `5.5` and `5.6`, minimum version is now `5.7` ([#16628](https://github.com/jestjs/jest/pull/16628))
- Load Jest's own modules and their dependencies with the default resolver, so a custom `resolver` no longer has to handle them ([#16656](https://github.com/jestjs/jest/pull/16656))

### Patch Changes

- Remove support for the `assert` form of import attributes, the async evaluation path for synthetic modules, and the check for `process.getBuiltinModule` ([#16628](https://github.com/jestjs/jest/pull/16628))
- Update `@types/node` to v22 and use `@tsconfig/node22` ([#16628](https://github.com/jestjs/jest/pull/16628))
- Updated dependencies [[`33a06b7`](https://github.com/jestjs/jest/commit/33a06b799320dc1d729fc07534d31e14c80a9ea0), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`4b85fca`](https://github.com/jestjs/jest/commit/4b85fca625bcb71a9b21d43972c3a99a0c717eee), [`4b85fca`](https://github.com/jestjs/jest/commit/4b85fca625bcb71a9b21d43972c3a99a0c717eee), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7)]:
  - jest-haste-map@31.0.0-next.0
  - jest-resolve@31.0.0-next.0
  - @jest/environment@31.0.0-next.0
  - @jest/fake-timers@31.0.0-next.0
  - @jest/globals@31.0.0-next.0
  - @jest/source-map@31.0.0-next.0
  - @jest/test-result@31.0.0-next.0
  - @jest/transform@31.0.0-next.0
  - @jest/types@31.0.0-next.0
  - jest-message-util@31.0.0-next.0
  - jest-mock@31.0.0-next.0
  - jest-regex-util@31.0.0-next.0
  - jest-snapshot@31.0.0-next.0
  - jest-util@31.0.0-next.0
