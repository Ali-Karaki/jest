# @jest/core

## 31.0.0-next.0

### Major Changes

- Make the completed `coverageMap` available before calling reporters' `onRunComplete`, without changing reporter output order ([#16431](https://github.com/jestjs/jest/pull/16431))
- Drop support for Node.js versions 18, 20 and 25. The supported range is `^22.22.2 || ^24.15.0 || >=26.0.0` ([#16628](https://github.com/jestjs/jest/pull/16628))
- Drop support for `typescript@5.4`, `5.5` and `5.6`, minimum version is now `5.7` ([#16628](https://github.com/jestjs/jest/pull/16628))

### Patch Changes

- Remove the `--detectOpenHandles` fallback for environments without `WeakRef` ([#16628](https://github.com/jestjs/jest/pull/16628))
- Update `@types/node` to v22 and use `@tsconfig/node22` ([#16628](https://github.com/jestjs/jest/pull/16628))
- Updated dependencies [[`33a06b7`](https://github.com/jestjs/jest/commit/33a06b799320dc1d729fc07534d31e14c80a9ea0), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`4b85fca`](https://github.com/jestjs/jest/commit/4b85fca625bcb71a9b21d43972c3a99a0c717eee), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7)]:
  - jest-haste-map@31.0.0-next.0
  - jest-resolve@31.0.0-next.0
  - @jest/reporters@31.0.0-next.0
  - @jest/console@31.0.0-next.0
  - @jest/pattern@31.0.0-next.0
  - @jest/test-result@31.0.0-next.0
  - @jest/transform@31.0.0-next.0
  - @jest/types@31.0.0-next.0
  - jest-changed-files@31.0.0-next.0
  - jest-config@31.0.0-next.0
  - jest-message-util@31.0.0-next.0
  - jest-regex-util@31.0.0-next.0
  - jest-resolve-dependencies@31.0.0-next.0
  - jest-runner@31.0.0-next.0
  - jest-runtime@31.0.0-next.0
  - jest-snapshot@31.0.0-next.0
  - jest-util@31.0.0-next.0
  - jest-validate@31.0.0-next.0
  - jest-watcher@31.0.0-next.0
  - pretty-format@31.0.0-next.0
