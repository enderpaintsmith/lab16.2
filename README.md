# Lab 16.2 — API Flexibility Analysis

## 1. The Over-fetching Problem

Over-fetching occurs when an API returns more information than the client actually needs. For example, a REST endpoint might return an entire user object when the frontend only needs the username. This results in unnecessary data being transferred.

Under-fetching is the opposite problem. It occurs when a single request does not provide enough information, requiring the client to make additional requests. For example, retrieving a user's information and their associated projects might require two separate API calls.

GraphQL addresses these problems by allowing the client to specify which fields it needs through a query. It can also retrieve related information within a single request. This can reduce unnecessary data transfer and the number of requests made by the frontend, although performance still depends on how the backend is implemented.

## 2. Endpoint and Schema Philosophy

REST APIs typically use multiple endpoints that represent different resources. In my capstone project, E-ZINE, I used separate endpoints for users, projects, and tasks. These endpoints use standard HTTP methods such as GET, POST, PUT, and DELETE to perform CRUD operations.

GraphQL typically uses a single endpoint, such as `/graphql`, where the client submits queries to retrieve data or mutations to modify it.

GraphQL also uses a strongly typed schema that defines the available fields, data types, and relationships. This benefits frontend developers because they know what information is available and what type of data to expect. It also allows invalid queries to be identified before execution, making development and debugging easier.

## 3. Caching and Complexity

Caching is generally simpler with REST because resources have identifiable URLs, and GET requests can take advantage of standard HTTP caching mechanisms.

GraphQL commonly sends different queries through the same endpoint using POST requests. Since each query may request different combinations of information, caching based on the URL alone is not sufficient. Developers may need additional caching strategies, which increases complexity.

However, GraphQL could be beneficial for a larger music and artist promotion platform where different pages require different combinations of artist profiles, releases, upcoming shows, and media.

For a smaller application like the current version of E-ZINE, I would choose REST because it is straightforward to implement and maintain. If the application expanded significantly and developed more complex data relationships, I would consider GraphQL for its flexibility.
