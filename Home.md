## Welcome to the 1718-2-LI61D-G16 wiki!

Here you can get enough information about our Application, like its structure, functionalities and domain.

# **Project Goals**

  **Phase 1**  - Create an system for managing `checklists`, with support for `checklist templates`.
 
  **Phase 2**  - Create an user interface for the `checklist management system`, running in the browser and using exclusively the HTTP API developed for Release 1 (except for loading of static content such as HTML, javascript and images). If required, that HTTP API can be improved.

  **Phase 3**  - The third and last phase of the DAW project has two main goals:

  * Deploy the HTTP API and browser-based applications, developed in the first two phases, in the Google Cloud Platform.
  * Add proper proper user authentication and API access control using OpenID Connect and the MITREid Connect Server.

# **Domain and Functionality**

* A _checklist item_ represents a task to be performed. It has a name, an optional description and can be in one of two states: `uncompleted`, `completed`. Examples are: `enrol students in Thoth`, `ensure groups are completed`, `create GitHub repos`.

* A _checklist_ is a sequence of checklist items, with the following characteristics: a name and a completion date. An example is the checklist `Prepare s1718v DAW logistics`, comprised by the three items in the previous point, and due to completion on `2018-03-17T20:00:00+00:00`.

* A _checklist template_ defines a way to easily create a _checklist_ with a predefined sequence of items, useful for recurrent tasks. An example is the _checklist template_ `Prepare course logistics` that could be used to create the `Prepare s1718v DAW logistics` and the `Prepare s1718v LS logistics` _checklists_.

# **Requirements**

**Phase 1**: 

* Checklist management functionality should be exposed via an HTTP API.
* Storage should use a relational database management system, preferably PostgreSQL.
* Authentication should use the [HTTP Basic scheme](https://tools.ietf.org/html/rfc7617). Better authentication mechanisms will be introduced in future releases.
* Error information should use the format described in the [Problem Details for HTTP APIs](https://tools.ietf.org/html/rfc7807) specification, whenever possible.
* The release 1 delivery must also include all the API documentation required to use it. Namely, it should be possible to create an API client just by using this documentation or the external documents referenced by it (e.g. media type formats). However, the documentation should not hinder the API evolution.

**Phase 2**: 

* The user interface should allow the usage of the complete functionality exposed by the HTTP API, except for the user creation.
* All checklist operations should require user authentication, still using the HTTP Basic scheme required for the first phase.
  * The user interface should include a login screen to capture the user's credentials, which will be used on all requests (the third release will address this security issue). 
  * The user interface should include a logout action to erase the user's credentials at the client side.
* Support for browser navigation, bookmarking, and deep-linking is highly valued.
* Support for the API evolvability via hypermedia support on the client is highly valued.

**Phase 3**:

* Add user authentication and API access control using the OpenID Connect protocol and the MITREid Connect Server. For the client side use the [oidc-client](https://www.npmjs.com/package/oidc-client) library.
* Deploy the Java service containing the HTTP API in GCP Compute VMs.
  * Have at least two instances running behind a nginx-based load balancer.
  * Use a [Cloud SQL PostgreSQL instance](https://cloud.google.com/sql/docs/postgres/).
  * The static resources for the browser-based application should be delivered by the nginx node.
* Deploy the MITREid Connect Server in a single instance, without load-balancing.