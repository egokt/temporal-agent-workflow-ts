This package is built on [package-template commit 596cabc](https://github.com/egokt/package-template/tree/596cabcd463fca3d0c1333d64dc079710e70cc2e). See its readme for the base setup for this package.

[ In progress: this package is under development. ]

# Development

This package is designed only to be used together with [temporal-agent-ts](https://github.com/egokt/temporal-agent-ts).

To develop the examples in the temporal-agent-ts repo while changing the code for this package, you can
run the following command after replacing the path to your local copy of temporal-agent-ts:

```
TEMPORAL_AGENT_TS_PATH=<path to your temporal-agent-ts copy> ; \
npx concurrently "npm run build:watch" "npm run insall:local:watch -- ${TEMPORAL_AGENT_TS_PATH}/example/temporal-worker"
```

Alternatively, you can run `npm run build:watch` and
`npm run install:local:watch -- <path to temporal-worker in example>` in two separate terminals.

These commands are needed for temporal-worker to be able to use your local copy of temporal-agent-workflow-ts without
symlinks, which would cause the container for temporal-worker example to fail (because symlink target is not available
in the container).
