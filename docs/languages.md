# Languages

Contour reads PHP, JavaScript, TypeScript, Vue, Svelte, Twig, Python, Rust, Go, C#, Java, Dart, Kotlin, Swift, Ruby, C, C++ and Bash, Makefiles, justfiles, Dockerfiles and compose files with grammars built into the app, so there is nothing to install and no build to run. A file it does not read yet still gets a plain diff review. What the review shows is described in [Reviewing a change](reviewing.md), and what you can tune per project in [Project configuration](project-configuration.md).

Run `composer install` or `npm install` (or the yarn, pnpm or bun equivalent) in a project first if you can. Without `vendor/` or `node_modules/` the review still works, with fewer facts about what the packages add.

## JavaScript and TypeScript

Contour reads files ending in `.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.mts` and `.cts`. A Vue component (`.vue`) or a Svelte component (`.svelte`) is read the same way, through its script and its template. A component is one symbol, and its tags, handlers and template calls link to what they name. SvelteKit's `$lib` and the aliases of `svelte.config.js` resolve without the generated `.svelte-kit` folder.

A symbol is an exported function, component, hook, class, constant or type, and the review counts symbols where a PHP review counts classes.

Three packs add to that.

- Next.js gives each page, route handler and middleware the URL that starts it, shows `'use client'` and `'use server'`, and links a `fetch` to the route handler in the change that answers it.
- Jest finds the test files from the project's own configuration and lists their cases with the symbols each case reaches. Vitest does the same from `vitest.config` or the `test` key of `vite.config` when the project has no Jest.
- Stimulus links the lines of Twig, Blade and HTML templates that name a controller to its methods, and a controller's `fetch` to the Symfony route it calls.

Some things are not read yet. Vitest workspaces and projects are not followed, a file without exports has no symbols, a monorepo is read through the `tsconfig.json` at the root, and an Inertia page written in Svelte is not linked to the PHP that renders it.

## Tests

Each changed test file lists its tests as new, changed or removed against the base, and the code you changed shows which of these tests call it. Contour reads the tests from the source and runs nothing. This works for PHP and TypeScript, and for Java, Kotlin, C#, Go, Rust, Python, C, Swift, C++, Bash, Ruby and Dart.

## Type references

The map links every class that extends or implements a changed type, holds it in a field, takes it as a parameter, returns it, imports it or builds it, and every method that declares a variable of that type, checks for it, casts to it or catches it. This works for PHP, TypeScript and Twig, and for Java, Kotlin, C#, Go, Swift, Dart, C++, Rust and Python.
