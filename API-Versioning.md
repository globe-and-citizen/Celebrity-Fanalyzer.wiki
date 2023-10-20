# API versioning
- What is versioning 
- Why is versioning needed
- How to version an API

## API Change Management

It is never wise or kind to force consumers of an API to make a change

How to avoid breaking change.

Effective change management in the context of an API is summarized by the following principles:

- Continue support for existing properties/endpoints : This principle emphasizes the importance of backward compatibility. It means that once you've introduced an endpoint or property in your API, you should aim to maintain and support it for as long as possible. Existing clients relying on these elements should not face disruptions due to changes.
- Add new properties/endpoints rather than changing existing ones : This principle aligns with the idea of backward compatibility and non-breaking changes. When you need to introduce new features, properties, or endpoints, it's often better to create new ones rather than modifying existing ones. This approach ensures that clients who rely on the existing elements won't be adversely affected.
- Thoughtfully sunset obsolete properties/endpoints : This principle acknowledges that there will come a time when certain properties or endpoints become obsolete or are no longer needed. When this happens, it's essential to plan a deprecation and sunset strategy thoughtfully. Communicate this process to users, provide alternatives, and give them ample time to transition.

Here's an example that demonstrates all three of these principles in the context of the response for requesting user data:

```js
{
  "data": {
    "id": 1,
    "name": "Carlos Ray Norris",     // original property
    "firstName": "Carlos",           // new property
    "lastName": "Norris",            // new property
    "alias": "Chuck",                // obsolete property
    "aliases": ["Chuck", "Walker"]   // new property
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
