# OpenStudio Coalition Website

This is the repo for the OpenStudio Coalition Website

The documentation is written in Markdown in the `markdown_source` directory, and uses [MkDocs] (http://www.mkdocs.org/) to compile the markdown files into a static site.  The login and downloads page is a separate web app in the `openstudioreleases`  The site is hosted on github-pages at: https://openstudiocoalition.github.io/.

The static webpage is hosted directly off the main branch of the `https://github.com/openstudiocoalition/OpenStudioApplication/` repo.  This means that the webpage must be built and the static site checked in to the root directory of the repository.

## Build the website
From the repository root, run `./build.sh` in Bash to build the documentation and releases app and copy their output to the root directory. The script requires Python, pip, Node.js, yarn, and `openstudioreleases/firebase-config.json`. See the component READMEs below for setup.

The script also supports:

```shell
./build.sh --docs     # Build and copy only the documentation
./build.sh --app      # Build and copy only the releases app
./build.sh --no-copy  # Build both without copying to the root
```

**Warning:** When copying documentation, the script deletes files outside its protected directories and files before copying the generated site. When copying the app, it replaces the root `app` directory. Preserve any local files you need before running it. Use `--no-copy` to build without these cleanup steps.

The sections below describe the manual build process.

# Build MkDocs
Follow the instructions in `markdown_source/README.md` to build the markdown site in the `markdown_source\site` directory.  Copy the contents of the `markdown_source\site` to the root directory of this repository.

# Build OpenStudio Releases
Follow the instructions in `openstudioreleases/README.md` to build the OpenStudio Releases site in the `openstudioreleases\dist` directory.  Copy the contents of the `openstudioreleases\dist` to the root directory of this repository.

# Test
Install (http-server)[https://www.npmjs.com/package/http-server] using `https://www.npmjs.com/package/http-server`.  From the root directory, run `http-server -p 8080 -c-1`.  This is how the webpage will be hosted on GitHub Pages.