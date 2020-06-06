# Documentation

**Link:** https://uuvsimulator.github.io/

The documentation pages are generated using [GitHub Pages](https://pages.github.com/). For this the documentation is divided between 

* **Source Markdown files:** https://github.com/uuvsimulator/uuv_simulator_docs
* **HTML files:** https://github.com/uuvsimulator/uuvsimulator.github.io

## Setting up the sources files locally

It is first necessary to clone the [uuv_simulator_docs](https://github.com/uuvsimulator/uuv_simulator_docs) repository. The generation of the documentation from Markdown to HTML is done by using [MkDocs](https://www.mkdocs.org/). To run the `mkdocs` and update the documentation pages, clone the repository as

```bash
git clone git@github.com:uuvsimulator/uuv_simulator_docs.git
```

the create a Python `virtualenv` with the necessary tools. Install `sudo apt install python3-pip` and `sudo pip3 install virtualenv`. Then run

```bash
cd uuv_simulator_docs
virtualenv -p python3 venv
pip install -r requirements.txt
```

This will install `mkdocs` and other packages that compiles the documentation. 

In the next step, it is necessary to clone the `uuvsimulator.github.io` repository where the HTML files must be pushed to update the pages. To do this, run 

```bash
cd uuv_simulator_docs
git clone https://github.com/uuvsimulator/uuvsimulator.github.io.git site
```

The `site` folder is ignored in the `uuv_simulator_docs` repository, so changes in there are going to be only related to the `uuvsimualator.github.io` repository.

## Page structure

The configuration of the documentation page's structure can be seen in the [`mkdocs.yml`](https://github.com/uuvsimulator/uuv_simulator_docs/blob/master/mkdocs.yml) file. 
Updating any of the Markdown files in the configuration file will lead to changes in the GitHub Page after the documentation is compiled with `mkdocs`.

The main website structure is:

> [Main page](https://uuvsimulator.github.io/)
>> General information about the project, links to videos and badges to build status for each repository. This >> section includes information on package installation, quick start, useful bibliography and FAQ.

> [UUV Simulator](https://uuvsimulator.github.io/packages/uuv_simulator/intro/)
>> The 