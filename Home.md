This fork exists to address specific issue(s) until merged and released by the main project.

Because this is a monorepo that uses Lerna to manage multiple packages, there's no way to use one of the packages using GitHub as the source.

So we must release the package through a package repository like NPM.
We're using [NPM](https://www.npmjs.com/org/harperdog).

To release the package:
- Run `npm run clean && npm run build` in the root of the repository
- Make sure `packages/apollo-codegen-swift/lib` contains the updated compiled code
- Bump the version number in `package.json`
- In the `packages/apollo-codegen-swift` folder run `npm publish --access public`
