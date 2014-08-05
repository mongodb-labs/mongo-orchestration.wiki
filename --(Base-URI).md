+ [/ (base URI)](#base-uri)

<span id="base-uri"/>
## <a id="base-uri" href="#base-uri">/ (base URI)</a>
Result JSON object includes version for mongo-orchestration
and can be used for verifying service availability.

*Methods*:

+ **GET**     - mongo-orchestration version

  *available response representations:*
  + 200 - application/json  

  Example:  
```javascript
{
  "service": "mongo-orchestration",
  "version": "0.9",
}
```
