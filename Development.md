# Creating a release

To create a published release, follow these steps:

1. Update the following files to match the target release version:

| File                                         | What to update                                                      |
| :------------------------------------------- | :------------------------------------------------------------------ |
| CMakeLists.txt                               | 1 change: project version near the top                              |
| src/rpc/client/ts/package.json               | 1 change: version near the top                                      |
| src/rpc/client/ts/tests/specs/client.spec.ts | 1 change: in the Version test near the top, update expected_version |

2. After making those changes, be sure to rebuild and test locally.  The generated file `src/rpc/client/ts/package-lock.json` will be updated by the build.

1. Create a pull request (PR) with these 4 files.  When the PR is merged, be sure to include `[node_publish]` in the commit message.

1. Once merged, tag the main repo with a tag in the form `v#.#.#`.