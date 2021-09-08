# Husky and Conventional Commit
## References
* [Tutorial Github project](https://github.com/leoroese/husky-setup-git/tree/start)
* [MonoRepo repository](https://github.com/leoroese/blog-tube)
* [Conventional commits](https://www.conventionalcommits.org)
* [Husky npm](https://www.npmjs.com/package/husky)
* [Commitizen](https://commitizen-tools.github.io/commitizen/)
* [Git kracken](https://www.gitkraken.com/learn/git/git-flow)
## Setup Repository
### Clone git repository
`git clone https://github.com/josephalbaph/husky-setup-git`
### Install dependencies
npm i
## Initialize Husky
### npx
`npx husky-init && npm i`
### add lint to package.json
`    "lint": "eslint .",
"lint:fix": "eslint --fix ."`
## Setup Husky
### Change pre-commit last statement
`npm run lint:fix && npm run test`

`exit 1`
### Activate husky by git commit
`git add .`

`git commit -m 'test'`

## lint-stage
Lint only the updated files
### Install lint-staged
`npm i --save-dev lint-staged`
### change pre-commit last line
`npx lint-staged && npm run test`
### .lintstagedrc
[.lintstagedrc](https://raw.githubusercontent.com/josephalbaph/husky-setup-git/master/.lintstagedrc)

## husky commit-message
### commit-message
`npx husky add .husky/commit-message 'echo "commit message"'`
### replace commit-message
[.husky/commit-msg](https://raw.githubusercontent.com/josephalbaph/husky-setup-git/master/.husky/commit-msg)

## Conventional Commit
* Enforces commit message conventions.
* [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
### install commitizen
`npm i commitizen -g`
### initialize commitizen
`commitizen init cz-conventional-changelog --save-dev --save-exact`
### use git cz install of git commit
`git cz`

