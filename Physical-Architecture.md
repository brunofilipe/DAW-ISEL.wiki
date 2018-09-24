As it is possible to check below, our project has the following components deployed at **Google Cloud Platform**:

 * An **Nginx-based Load Balancer** containing the static resources for the browser-based application, that was implemented using **React**;
 * Two instances of our **Spring** service containing the **HTTP API**, running behind the **Nginx**-based Load Balancer;
 * A single instance running **MITREid Connect Server**, without load balancing;
 * A **Cloud SQL PostgresSQL** instance.

**Nginx** is a free, open-source, high-performance HTTP and reverse proxy server. It is known for its high performance, stability, rich feature set, simple configuration, and low resource consumption. If you want to clarify any doubts about **Nginx** purpose, click [here](https://www.nginx.com/).

**MITREid Connect** is a reference implementation of the **OpenID Connect protocol*** server and client, built on the **Java**, **Spring**, and **Spring Security** platforms. **MITREid Connect** github [organization](https://github.com/mitreid-connect/) and [website](https://id.mitre.org/connect/) where you can get more information.

**OpenID Connect** is a simple identity layer on top of the **OAuth 2.0** protocol. It allows Clients to verify the identity of the End-User based on the authentication performed by an Authorization Server, as well as to obtain basic profile information about the End-User in an interoperable and REST-like manner. It allows clients of all types, including Web-based, mobile, and JavaScript clients, to request and receive information about authenticated sessions and end-users. Check **OpenID Connect** [website](http://openid.net/connect/).

**Google Cloud SQL for PostgreSQL** is a fully managed database service that makes it easy to set up, maintain, manage and administer your **PostgreSQL** relational databases on **Google Cloud Platform**. See Google Cloud SQL for PostgreSql [documentation](https://cloud.google.com/sql/docs/postgres/).

**React** is an open-source **JavaScript** library which is used for building user interfaces specifically for single page applications. It’s used for handling view layer for web and mobile apps. **React** also allows users to create reusable UI components. Learn more about [React](https://reactjs.org/).


![Physical Architecture](https://i.imgur.com/towS6bl.png)