# API versioning

At Globe & Citizen we build API for our clients by following this best practices :

**Semver (Semantic Versioning)**: Follow a versioning scheme like Semantic Versioning (Semver) to clearly indicate the nature of changes in each version (e.g., major, minor, patch).

**Backward Compatibility**: When making breaking changes, create a new version of the API and maintain backward compatibility for the existing version. This allows existing users to continue using the API without disruption while encouraging them to upgrade to the latest version.

**Deprecation Policy**: Clearly communicate your deprecation policy. Inform users about the lifespan of each version, and provide a timeline for when support for older versions will end.

**API Documentation**: Keep thorough and up-to-date documentation for each API version. Provide examples, usage guidelines, and changelogs to help developers understand the changes between versions.

**Version Negotiation**: Support version negotiation mechanisms so clients can specify the version they want to use. This done through URI Version.

**Testing and Validation**: Thoroughly test each version of the API to ensure it works as expected. Automated testing and continuous integration can help catch issues early.

**Rate Limiting**: Implement rate limiting to prevent abuse and overuse of your API resources.

**Monitoring and Analytics**: Use monitoring and analytics tools to track API usage and performance. This can help identify issues and improvements needed for each version.

**Security**: Ensure that security updates and best practices are applied to all versions of the API.

Developers and big companies version their APIs (Application Programming Interfaces) to ensure compatibility, stability, and to manage changes and updates over time. API versioning is a crucial aspect of API design and development. There are several common approaches to API versioning :
- URI Versioning
- Header Versioning
- Query Parameter Versioning
- ...

Choosing the right versioning strategy depends on your specific use case, and there's no one-size-fits-all approach.

API versioning is essential for long-term API management and ensuring a smooth experience for both API providers and consumers. It allows for iterative development and maintenance while preserving the functionality of existing clients.

So how do we version our APIs ?

## Effective change management principles
In addition to our best practices, we are following this Effective change management principles  to avoid breaking change.

- Continue support for existing properties/endpoints : This principle emphasizes the importance of backward compatibility. It means that once you've introduced an endpoint or property in your API, you should aim to maintain and support it for as long as possible. Existing clients relying on these elements should not face disruptions due to changes.
- Add new properties/endpoints rather than changing existing ones : This principle aligns with the idea of backward compatibility and non-breaking changes. When you need to introduce new features, properties, or endpoints, it's often better to create new ones rather than modifying existing ones. This approach ensures that clients who rely on the existing elements won't be adversely affected.
- Thoughtfully sunset obsolete properties/endpoints : This principle acknowledges that there will come a time when certain properties or endpoints become obsolete or are no longer needed. When this happens, it's essential to plan a deprecation and sunset strategy thoughtfully. Communicate this process to users, provide alternatives, and give them ample time to transition.

## API Change Management

It is never wise or kind to force consumers of an API to make a change. It is always better to provide a new version of the API that is backward compatible with the previous version. This allows existing clients to continue using the API without disruption while encouraging them to upgrade to the latest version.

So How we apply our best practices and our principles ?avoid breaking change ?


Let's say we have an API that returns user data. The response includes the following properties:

```js
{
  "data": {
    "id": 1,
    "name": "Carlos Ray Norris",
    "alias": "Chuck"
  }
}
```
When we want to update it we can have two options :

### 1- Backward Compatibility + Deprecation Policy + Effective change management principles
- We can add new properties to the response without modifying the existing ones. This ensures backward compatibility and avoids breaking changes. For example, we can add the following properties to the response:

```js
{
  "data": {
    "id": 1,
    "name": "Carlos Ray Norris",
    "alias": "Chuck",
    "firstName": "Carlos",
    "lastName": "Norris",
    "aliases": ["Chuck", "Walker"]
  }
}
``` 

- We can also add a deprecation note to the alias property to inform users that it will be removed in a future version. This gives them time to transition to the new properties.

```js
{
  "data": {
    "id": 1,
    "name": "Carlos Ray Norris",
    "alias": "Chuck",
    "firstName": "Carlos",
    "lastName": "Norris",
    "aliases": ["Chuck", "Walker"]
  },
  "meta": {
    "fieldNotes": [
      {
        "field": "alias",
        "note": "Sunsetting on [future date]. Please use aliases."
      }
    ]
  }
}
```

### 2- Semver (Semantic Versioning)
When we introduce breaking change or we want to remove a property from the response, we can create a new version of the API and maintain backward compatibility for the existing version. This allows existing users to continue using the API without disruption while encouraging them to upgrade to the latest version.

```
http://www.example.com/api/v2/products
http://api.example.com/v2/products
```


# References

https://www.freecodecamp.org/news/how-to-version-a-rest-api/