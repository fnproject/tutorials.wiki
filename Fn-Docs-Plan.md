# Fn Documentation Plan 2018

## Fn Documenation Overview
Here is a brief overview of the **documentation assets** we will create for our documentation.

* Tutorials [/tutorials](https://github.com/fnproject/tutorials)
    * Quickstart Tutorials (Beginner)
        * Current Hello world tutorials: Go, Java, Node.js, Python, Ruby
        * Other beginner level tutorials
    * Tutorials (Intermediate to Advanced)
        * Flow
        * Grafana/Prometheus
    * MOOCs (TBD after GA)
        * Free online classes
        * Can be offered with instructor or stand alone
        * Question: Do we do open source MOOC? Or link to product specific MOOCs?
* Docs (/docs)
    * Developer Guide - (Concepts) 
    * Operators Guide
    * CLI Guide
        * Reference
            * Initially, text output from cli help
            * Converted into Markdown
            * Links to How-to guide
            * Long-term - Generated directly from metadata included with code.
        * How-to Guide
            * Usage example of key concepts
                * Start/stop Server
                * Contexts
                * Application Management
    * API Guide
        * Point too existing service.
* Samples (/samples)
    * Code samples created by community
    * Source Code + Guidance
        * Highly Commented Code
        * Write up of key points
        * Should not accept code without some sort of built in commentary.
* Videos (YouTube)
    * Comment: Cloud traffic for videos has been very low compared to tutorials.
    * Intro to Fn Video
    * Links to public talks

# Fn Current Documentation
If you are a developer using Fn through the API, this section is for you.

## Developer Guide
### Getting Started
* [Introduction to Fn (New)](#)
    * Brief conceptual overview with sample use cases
* [Quickstart](https://github.com/fnproject/fn#quickstart)
* [Function file](https://github.com/fnproject/fn/blob/master/docs/developers/function-file.md)
* [FDKs](https://github.com/fnproject/fn/blob/master/docs/developers/fdks.md)
* [Config Vars for Functions](https://github.com/fnproject/fn/blob/master/docs/developers/configs.md)
* [Hot functions](https://github.com/fnproject/fn/blob/master/docs/developers/hot-functions.md)
* [Testing functions](https://github.com/fnproject/fn/blob/master/docs/developers/testing.md)
* [Applications - groups of functions](https://github.com/fnproject/fn/blob/master/docs/developers/apps.md)
* [Async functions](https://github.com/fnproject/fn/blob/master/docs/developers/async.md)
* [FAQ](https://github.com/fnproject/fn/blob/master/docs/faq.md)

### Examples and Tutorials
* [Examples](https://github.com/fnproject/fn/blob/master/examples)
* [Getting Started Series](https://github.com/fnproject/fn/blob/master/examples/tutorial)
* [Tutorials](https://github.com/fnproject/tutorials)

### Advanced

* [API Reference](http://petstore.swagger.io/?url=https://raw.githubusercontent.com/fnproject/fn/master/docs/swagger.yml)
* [API Clients](https://github.com/fnproject/fn/blob/master/docs/developers/clients.md)
* [Open Function Format](https://github.com/fnproject/fn/blob/master/docs/developers/function-format.md)
* [Packaging functions](https://github.com/fnproject/fn/blob/master/docs/developers/packaging.md)
* [CLI Source](https://github.com/fnproject/cli/)

## Operator Guide
If you are operating Fn, this section is for you.

### Getting Started
* [Running in Production](https://github.com/fnproject/fn/blob/master/docs/operating/production.md)
* [Logging](https://github.com/fnproject/fn/blob/master/docs/operating/logging.md)
* [Message Queues](https://github.com/fnproject/fn/blob/master/docs/operating/mqs/README.md)
* [Metrics](https://github.com/fnproject/fn/blob/master/docs/operating/metrics.md)
* [Operating on Windows](https://github.com/fnproject/fn/blob/master/docs/operating/windows.md)
* [Runtime Options](https://github.com/fnproject/fn/blob/master/docs/operating/options.md)
* [User Interface](https://github.com/fnproject/fn/blob/master/docs/operating/ui.md)
* [Private Registries](https://github.com/fnproject/fn/blob/master/docs/operating/private_registries.md)

### Advanced
* [Extending Fn](https://github.com/fnproject/fn/blob/master/docs/operating/extending.md)
* [Kubernetes Helm Chart for Fn](https://github.com/fnproject/fn-helm/)
* [Setting up development environment with Docker compose](https://github.com/fnproject/fn/blob/master/docs/operating/compose.md)
* [Docker Configuration](https://github.com/fnproject/fn/blob/master/docs/operating/docker.md)

## For Contributors
If you are working on the Fn Project, want to work on it or are creating extensions, this section is for you.

* [Writing Extensions](https://github.com/fnproject/fn/blob/master/docs/contributors/extensions.md)
* [Using Annotations](https://github.com/fnproject/fn/blob/master/docs/contributors/annotations.md)



# Competitor Links
## Microsoft Azure
* [Landing Page](https://docs.microsoft.com/en-us/azure/azure-functions/)

## Documentation Main Topic Areas
* Quickstart Tutorials
* Tutorials
* Samples
* Concepts
* Languages
* How-to Guides
* Reference (API Guides)
    * Azure CLI
        * Reference Guide - TOC Commands Alphabetically
        * Reference Guide - TOC By Topic

## AWS Lambda
* [Landing Page](https://aws.amazon.com/documentation/lambda/?id=docs_gateway)
* [Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
    * This is their main chunck of content.

### Documentation Main Topic Areas
* Starter Tutorials (Getting Started + Lambda Functions)
* Use Cases (Use with other Amazon products)
* Various tutorials
    * Deploying
    * Monitoring
    * Administering
* API Reference
* Document History (Release Notes)
* Glossary


## Google Cloud Functions
* [Docs and Code Samples - Docs Landing Page](https://cloud.google.com/functions/getting-started/)
* [Documentation](https://cloud.google.com/functions/docs/)

### Landing Page
* Quickstarts
    * Hello World UI
    * Hellowo World Command Line
* Intro Videos (YouTube)
    * Trigger Intro (4 min)
    * Build a function in Node.js (1 min)

### Documentation Main Topic Areas
* Quickstart Tutorials
    * Hello World series
* Tutorials
    * Specific Program use case examples
* Concepts
    * Overview of service concepts
    * Goes with next section
* How-to Guides
    * Essentially a developer guide
* APIs and References
    * Command line Reference
    * API Reference
* Resources

