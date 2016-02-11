## Template

A template for building a new adapter is available in the [juttle-adapter-template](https://github.com/juttle/juttle-adapter-template) repo.

## Goals

We strive for our adapters to be mutually consistent and as similar to each other as possible. This covers both code and small project-level things like `README.md` and `package.json` files. This consistency makes things easier for users and also for developers who want to create their own adapter and use one of ours as a base.

We also strive for our adapters to look professionally, with correct and consistent information filled-in at various places. This creates an impression that we care about details and don’t let things slip.

To achieve these goals, run each adapter you are about to publish through this checklist and make sure it conforms to all its items. When in doubt, ask [David Majda](https://github.com/dmajda) for clarification or review.

## Checklist

  * [ ] **The repository name and the package name (`name` field in `package.json`) is in format `juttle-<name>-adapter`.** `<name>` is usually adapted backend’s technical name as used in its own packages, or its suitable abbreviation (e.g. `elasticsearch` → `elastic`).

  * [ ] **The repository description and the package description (`description` field in `package.json`) is in format “Juttle \<name\> adapter”.** `<name>` is usually adapted backend’s human name as used at its website and other places. Be careful about correct spelling and capitalization here.

  * [ ] **The repository contains the `LICENSE` file.** It must be exactly [this file](http://www.apache.org/licenses/LICENSE-2.0.txt).

  * [ ] **The repository contains the `NOTICE` file.** It must be exactly [this file](https://github.com/juttle/juttle-influx-adapter/blob/master/NOTICE) except that the first line must contain the project description (as used in repository description and in `package.json`) and the copyright year(s) should be changed as appropriate.

  * [ ] **The `package.json` file has a correct structure.** More specifically, this means:

    * All fields are ordered in the same order as they [are documented at npm website](https://docs.npmjs.com/files/package.json).
    * At least these fields are present and filled-in: `name`, `version`, `description`, `keywords`, `homepage`, `bugs`, `license`, `repository`, `engines`.

    Use the [`juttle-influx-adapter`’s `package.json`](https://github.com/juttle/juttle-influx-adapter/blob/master/package.json) as a template and deviate only where necessary.

    Note we generally don’t fill-in the `authors` and `contributors` fields because information contained there is hard to maintain and keep accurate over time.

  * [ ] **The `README.md` file has correct structure and content.** More specifically, this means the contained sections and wording correspond to other adapters as much as practical.

    In particular, double-check that the installation and configuration instructions are correct and try them out in a clean environment before publishing to make sure they really work.

    Use the [`juttle-influx-adapter`’s `README.md`](https://github.com/juttle/juttle-influx-adapter/blob/master/README.md) as a template and deviate only where necessary.

  * [ ] See [[Adapter Test Checklist]] for a recommended set of testcases.