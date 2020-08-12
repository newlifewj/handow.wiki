**Handow** is a library or API engine for creating E2E test projects (e.g. an UAT) for web applications, it is an open source software with MIT licence. Please refer the [README](https://github.com/newlifewj/handow) of this project.

**Handow-SHM** is the test server on **Handow** engine. Users can install **Handow-SHM**, configure it, add test suites and run it on their own web applications. Usually users run **Handow** in the server rather than with CLI. Refer the [Handow Documents](http://www.handow.org/documents/Documents_Index) for more information about the **Handow** CLI and APIs.

There is a [handow-seed project](https://github.com/newlifewj/handow-seed) on GitHub, which is a full featured **Handow-SHM** implementation with samples.

### Getting started with clone the seed project

Before install the seed project, make sure [Node.js](https://nodejs.org/en/download/) is installed.

```bash
# clone handow-seed from Github
$ git clone https://github.com/newlifewj/handow-seed.git

# install dependencies under the root path
$ npm install
```

The **Handow** and **Handow-SHM** packages are installed within the E2E test project. Users can explore the sample resources, view the demo reports and run the demo test plans to see how is going.

```bash
# start the SHM server in public/development mode
$ npm start
```

> A [SHM Live Demo](http://demo.shm.handow.org/reports), users can access it with limited permissions.

### SHM Handbook

Please refer <http://www.handow.org/documents/HandbookSHM>
