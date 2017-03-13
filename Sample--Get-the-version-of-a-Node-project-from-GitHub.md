# Retrieve the current version of a Node project on GitHub.

**Built using version:** 2.1.2

```yaml
name: Get the latest version of a project from GitHub
steps:
  - owner = pumlhorse # replace me
  - project = pumlhorse # replace me
  - response = http.get:
      url: https://api.github.com/repos/$owner/$project/contents/package.json
      headers:
        Accept: application/vnd.github.v3+json
  - http.isOk: $response # Ensure we got back a 200
  - decoded = convertFromBase64: $response.json.content
  - packageData = fromJson: $decoded
  - log: Current version of $packageData.name is $packageData.version
functions:
  convertFromBase64:
    - input
    - return new Buffer(input, 'base64').toString('utf-8')
```