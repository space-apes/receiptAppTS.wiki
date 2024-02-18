## introduction
## app structure
- gateway (URLs are proxied to load balancers)
  - DOCKERFILE 
  - API documentation 
  - centralized logging / monitoring  
  - load balancers for each resource
    - endpoint for resource/microservice
      - DOCKERFILE
      - router
      - controller 
      - service
        - interface 
        - various implementations (ex in memory store, mysql store) 
      - errors
      - tests
## service communication 
## testing 
- api level testing can be housed in gateway container
- each service should have 
## error handling and logging 
- each micro service will have/throw custom errors and error handlers 
- business logic level (most likely service) will throw error
- controller will propagate error
- error handler middleware will generate HTTP error response JSONs 
- logged at gateway level 