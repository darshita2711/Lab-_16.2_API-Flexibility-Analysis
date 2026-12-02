# Lab 2: API Flexibility Analysis

**Author:** Darshita Vaghela

## 1. The Over-fetching Problem

Over-fetching happens when a REST API returns more information than the frontend actually needs. For example, if a React application only needs a user's name and email address, the API might return the user's name, email, address, phone number, and other details. This means the application downloads unnecessary data.

Under-fetching happens when one API request does not provide enough information to display everything needed on a page. The frontend must make multiple requests to different endpoints to collect the required data. This can increase loading time and make the application more complicated.

GraphQL helps solve these problems by allowing frontend developers to request exactly the fields they need. For example, a query can request only a user's name and email address. This reduces unnecessary data transfer and can combine related information into a single request.

## 2. Endpoint and Schema Philosophy

REST APIs typically use multiple endpoints to access different resources. For example, an application might use `/api/users`, `/api/products`, and `/api/orders` to retrieve different types of information. Each endpoint usually returns a predefined response structure.

GraphQL generally uses a single endpoint, such as `/graphql`, where clients send queries describing the data they need.

One important advantage of GraphQL is its strongly typed schema. The schema defines the available data types, fields, relationships, and operations. Frontend developers can understand what information is available and what data types to expect. It also supports better development tools, autocomplete, and early detection of incorrect queries.

## 3. Caching and Complexity

Caching is generally simpler with REST because each resource has its own URL. HTTP caching mechanisms can store responses based on those URLs. For example, a GET request to `/api/products/10` can be cached and reused when the same product is requested again.

GraphQL is more challenging to cache because most requests use the same endpoint, even when clients request different data. The response depends on the query and variables, making traditional URL-based caching less straightforward. However, GraphQL can still use caching through client-side caching libraries and normalized caches.

GraphQL's flexibility can be more valuable in applications such as social media platforms or complex dashboards. These applications often need data from multiple related resources, and different pages may require different combinations of information. GraphQL allows the frontend to request exactly what each page needs without creating many separate REST endpoints.

## Conclusion

Both REST and GraphQL are useful approaches for building APIs. REST is a good choice for applications with straightforward resources and simple caching requirements. GraphQL is especially useful when applications need flexible data fetching and work with many related data sources. The best choice depends on the application's requirements and complexity.