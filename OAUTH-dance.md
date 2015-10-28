Let's see how far we get ...

### 1. Get OAUTH URL

According to https://wiki.dnanexus.com/API-Specification-v1.0.0/Authentication this should be something like this for a local development:

https://auth.dnanexus.com/oauth2/authorize?client_id=apiserver&response_type=code&redirect_uri=http://localhost:8000/cloudGenomics/

Note comment on the doc page about missing management of client_id:
 
`client_id: This is a fixed string identifying the client. Currently it must be set to apiserver. In the future, a client authentication scheme will be introduced.`

Maybe this has advanced, or maybe I need to upgrade my account but right now the response is

`{
  "error": "invalid_client", 
  "error_description": "Unknown client in client_id parameter"
}`

### 2. OAUTH demo

http://dnanexus.github.io/oauth2-demo/