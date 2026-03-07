# ADR 10 (boto3 (python package version 1.42))

**Context**

A reliable library to interface with MinIO is required. Boto3 is maintained and published by [Amazon Web Services](https://aws.amazon.com/what-is-aws/), and receives regular updates.

**Decision**

To use boto3.

**Status**

Sugestion

**Consequences**

Further reliability on third party packages.


# ADR 9 (MinIO)
**Context**

A light weight system with high availability and reliability is needed to pass large amounts of documents from the connector level to higher indexing layers (typically referencing indexing for the search engine). Minio is a common opens source project used in large scale product (often integrated with Amazon S3).

**Decision**

To use MinIO.

**Status**

Sugestion

**Consequences**

Implementation might become more difficult, while reliability and file concurrency in production system should be high. 


# ADR 8 (python lib 'tantivy-py' version 0.25)
**Context**

[Tantivy](https://github.com/quickwit-oss/tantivy) is a full text search engine inspired by [Apache Lucene](https://lucene.apache.org).
[Tantivy-py](https://github.com/quickwit-oss/tantivy-py) is a wrapper library for Tantivy. Both receive weekly commits and are well established.

**Decision**

To use tantivy-py 0.25 in the Search Engine.

**Status**

Sugestion

**Consequences**

The Search engine will utilize tantivy-py to index and query documents.


# ADR 7 (Selection of Vite as Build Tool and Development Environment)

**Context**

The frontend needs a way to manage modern JavaScript, handle security libraries, and optimize code for production. We need a build tool that works with our microservice setup.

**Decision**

To use Vite as build tool and development server for the Vue.js 3 frontend.

**Status**

Accepted

**Consequences**

Security (ASVS V15.1.2): Allows us to use npm to manage and scan security-critical libraries.

Optimization: Vite minifies the code, which improves performance and reduces information leakage (ASVS V13.4.7).

Using Vite also follows modern best practices, making the frontend maintainable, scalable, and aligned with current security standards.


# ADR 6 (Frontend framework Vue.js version 3)
**Context**

The project needs a frontend framework to communicate with backend microservices developed using FastAPI. This means the frontend should to be modular, maintainable, and capable of consuming REST APIs. It should also be easy to develop and integrate with the rest of the system.
Vue.js is a modern JavaScript framework, well-documented and active community support. Version 3 is the current major release, and there is no info of EOL.

Structre:

Javascript

    Logic first → how it behaves

HTML

    Template second → easiest to see what the component renders

CSS

    Style last → how it looks

**Decision**

To use Vue.js version 3 as the frontend framework for the project.

**Status**

Accepted

**Consequences**

The frontend will be developed as a separate JavaScript-based application.
The project will dependent on the Vue.js ecosystem and related tooling.


# ADR 5 (python lib 'mysql-connector-python' version 9.5)
**Context**

Library to communicate with a MySQL database through python. It is currently receiving a steady flow of commits, [repository](https://github.com/mysql/mysql-connector-python).  

**Decision**

To use mysql-connector-python 9.5

**Status**

Accepted

**Consequences**

All python written services will use said library to communicate with their MySQL instances.


# ADR 4 (python lib 'requests' version 2)
**Context**

The requests library in Python3 is a simple HTTP library for python, which greatly simplifies the process of working with HTTP requests. It is also currently well maintained and used in a lot or large software projects.

**Decision**

To use requests library version 2

**Status**

Accepted

**Consequences**

The project will be reliant on this third party library, which introduces the risk of unexpected behavior (software bugs) from reliance of code defined outside of this project.


# ADR 3 (MYSQL 8.4)

**Context**

There were two primary arguments as to why MYSQL was decided as the primary database service. Firstly, fast recovery of records is crucial for application speed, while the speed of updating records is less crucial (e.g. SQL was deemed superior over alternatives such as MongoDB). Secondly, the group members have significantly more experience with MYSQL in comparison to other suitable systems, such as PostgreSQL.

Looking at the currently available versions, MYSQL version 8.4 is the latest LTS.

**Decision**

It was decided that MYSQL will be used in all databases.

**Status**

Accepted

**Consequences**

The decision has not changed the circumstances for the system components. However, the system might be slightly less scalable compared to alternatives such as PostgreSQL.

# ADR 2 (Python 3.13)
**Context**

Looking at the Python version pipeline, it was determined that the 3.13 is a good compromise between maturity and long term support.

**Decision**

Determination to build all system components optimized for Python 3.13.

**Status**

Accepted

**Consequences**


# ADR 1 (FastAPI)
**Context**

The security requirements specify that HTTP 2.0 shall be used. Furthermore, it was decided that Python would be used. At this intersection, the choice was to use FastAPI, which was deemed to be well established, as opposed to custom web socket integration, which greatly increases the complexity of the project.

**Decision**

It was decided that FastAPI shall be used for all microservices built to act as an API.

**Status**

Accepted

**Consequences**

This decision does imply that parts of the system security is dependent on the third party library. It does also entail that group members do need to learn about the framework.
