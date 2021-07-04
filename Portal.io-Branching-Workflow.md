## Branching Workflow      
This set of rules are developed to standardise our use of Git branching for Portal.io.     

## Rules
1. Anything on the `main` branch is deployable.
2. To work on something new, branch off from `main` and give a descriptive name. Do not work on several things on any one branch, keep the features to be implemented true to the branch name given. If you are working on several features simultaneously, work on separate branches.
3. Commit to the branch locally and regularly. Push to the same named branch on GitHub. Run `yarn test` before each commit to enforce code style and ensure that the code passes all tests.
4. Open a pull request once you think the branch is ready for merging.
5. The other person will review the code and verify that it is ready for merging. Check against the CI test to ensure that code style is followed and code passes all tests.
6. Once the branch is merged and pushed to `main`, deploy immediately via Expo. The only exception to this rule is during the milestone evaluation and user testing stages, where the same version of Portal.io will be kept published till all evaluations/testings have been completed.