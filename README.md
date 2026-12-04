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

The pipeline runs on [CircleCI](https://app.circleci.com/pipelines/github/tryggingamidstodin/kennitala-utility) (see `.circleci/config.yml`):

1. `test` - installs dependencies, then builds and tests (`npm run ci`).
2. `deploy` - runs after `test` succeeds and publishes the package to npm.

The `tryggingamidstodin` github user is the administrator of both the CircleCI project and the GitHub repository.

## Changes

[changelog.md](https://github.com/tryggingamidstodin/kennitala-utility/blob/master/CHANGELOG.md)
