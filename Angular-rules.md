The Angular rules run the Angular compiler (`ngc`) on individual packages. 

_Source location:_ Angular [bazel package].

_Issues:_ https://github.com/angular/angular/issues where we'll add a `comp: bazel` label.

# Setup

As with the TypeScript rules, we first install the npm dependency, eg.

```sh
$ bazel run @yarn//:yarn -- add -dev @angular/bazel
```

and install the Bazel dependency in `WORKSPACE`:

```python
local_repository(
    name="angular",
    path="node_modules/@angular/bazel"
)
```

We must also do an extra step to generate code for our dependencies. Since Angular libraries (including `@angular/common`) are distributed only with JavaScript and Angular Metadata, they are incomplete. In a non-Bazel setup, the `ngc` command compiles the whole world, including the libraries in `node_modules`. Since we only compile one package at a time in Bazel, we must bootstrap this by compiling the libraries first before any `ng_module` rules execute.

Currently we recommend doing this in your `package.json` as a `postinstall` script. We'll just run `ngc` like any standard non-Bazel application does, but with zero application sources. This will just leave the generated code in the library directories under `node_modules`. Any time you re-install your dependencies, this `postinstall` script makes sure they have generated code too.

> Around the time of Angular 6 we expect this step can be removed, follow https://github.com/angular/angular/issues/18810

```javascript
{
    "scripts": {
        "postinstall": "ngc -p angular.tsconfig.json",
    }
}
```

This requires an extra `angular.tsconfig.json` file inside your project, which can be short:

```javascript
{
    "compilerOptions": {
        "lib": [
            "dom",
            "es2015"
        ],
        "experimentalDecorators": true,
        "types": []
    },
    "include": [
        "node_modules/@angular/**/*"
    ],
    "exclude": [
        "node_modules/@angular/bazel/**",
        "node_modules/@angular/compiler-cli/**",
        "node_modules/@angular/tsc-wrapped/**"
    ]
}
```

# Usage

`ng_module` runs the Angular compiler on one package of Angular code. At Google, we make our packages small, typically 1:1 with an @NgModule declaration in the code, so the rule is named to be synonymous with this convention.

`ng_module` behaves exactly the same as `ts_library`, except that it accepts additional attributes:

- `assets` point to .html and .css inputs. If you use SASS, the asset should be the label of the sass_binary rule. The angular compiler produces extra JavaScript output corresponding with these inputs.

Outputs:

- same as for ts_library, with the addition of `.ngsummary.json` files which are for `ngc` what `.d.ts` files are for `tsc`
- also produces `.ngfactory.d.ts/.ngfactory.js` files, but we plan to stop producing these for Angular 6

[bazel package]: https://github.com/angular/angular/tree/master/packages/bazel