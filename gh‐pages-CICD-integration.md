# Setup

### Make gh-pages branch.
Make a gh-pages branch house the deployed files for production to be reviewed at https://{githubUsername}.github.io/{deployedRepoName}

### Add Github Action for deployment on main merge.
At the projects root level, add a .github/workflows directory and add a deploy.yml file inside of this dir.

### Setup deploy.yml
add the following to the deploy yaml:

***


`
name: Build and Deploy
on:
  push:
    branches:
      - main
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    concurrency: ci-${{ github.ref }}
    permissions:
      contents: write
    steps:
      - name: Checkout 🛎️
        uses: actions/checkout@v2

      - name: Install Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '20' # Specify the Node.js version you are using

      - name: Install dependencies
        run: |
          yarn install

      - name: Build
        run: |
          yarn build

      - name: Deploy 🚀
        uses: JamesIves/github-pages-deploy-action@v4
        with:
          branch: gh-pages # The branch the action should deploy to.
          folder: dist # The folder the action should deploy.
`
There might be some changes for instance the dist folder in an angular project or the installation of pnpm or yarn or use of npm depending o the project setup.

### Github setting -  Pages
In the pages settings we can set the proper config for the branch to deploy in this case gh-pages and if we have a domain we can set the CNAME value in the custom domain name.

### TODO @a setuo in DNS settings