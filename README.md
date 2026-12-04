Utility functions for icelandic social security numbers (kennitolur).
Written in TypeScript. Supports both CommonJS and ES Modules.

###### types...

```javascript
export declare function format(kt: string): string;
export declare function makeKennitala(birthdate: Date): string;
export declare function clean(kt?: string | number): string;
export declare function isValid(kt: string | number): boolean;
export declare function cleanAndValidate(kt?: string | number): string;
export declare function isValidDate(kt: string | number): boolean;
export declare function getBirthdate(kt?: string | number): Date;
export declare function getAge(kt: string | number, referenceDate?: Date): number;
export declare function isKennitalaPart(str?: string): boolean;
export declare function isCompany(kt?: string): boolean;
```

## CI/CD

The pipeline runs on [GitHub Actions](https://github.com/tryggingamidstodin/kennitala-utility/actions) (see `.github/workflows/ci.yml`):

1. `test` - runs on pull requests and pushes to `master`. Installs dependencies, then builds and tests (`npm run ci`).
2. `publish` - runs on pushes to `master` after `test` succeeds. Publishes the package to npm unless the version in `package.json` is already published, so bump the version (`npm version`) to release.

Publishing uses npm [trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC), so no npm token is stored. The trusted publisher on npmjs.com must point to this repository and the workflow file `ci.yml`.

## Changes

[changelog.md](https://github.com/tryggingamidstodin/kennitala-utility/blob/master/CHANGELOG.md)
