## Storing data locally

For development purposes it is possible to mocking database by storing data locally in JSON files. However this is slower and less scalable than using databases so it is not recommended approach for production environment.

```
const fs = require('fs');

fs.readFile(path, (err, fileContent) => {
    JSON.parse(fileContent)
}

fs.writeFile(path, JSON.stringify(cart), err => {
    console.log(err);
});
```