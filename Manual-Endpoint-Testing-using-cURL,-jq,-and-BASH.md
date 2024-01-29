## introduction


Because Postman stopped allowing local storage, then the replacement, Insomnia, was moved to a pay model, we moved manual endpoint testing to the ancient and venerable but reliable command line tools `cURL` and `jq` in a shell script. Any time a new endpoint is created, you can create endpoint tests for different cases (success, failure etc) by adding functions to the `expressBE/curlTests/curlTests.sh` file and then executing the tests by running `./expressBE/curlTests/curlTests.sh INSERTNAMEOFFUNCTION`. You can copy an existing function for the general syntax and make adjustments. 


## workflow
- before coding up endpoint, create tests to cover foreseeable possibilities for example: 
  - improper keys, data-types, values for payloads POST'd, PUT'd 
  - valid cases. often, try to do more than 1 variations on valid cases 
- within `curlTests.sh`, ensure the 'URL' variable is set to whichever BE you are trying to test (ex local)
- add function to the `curlTests.sh` file in the FUNCTIONS section 
  - can copy an existing test for general syntax and then make adjustments for your case
  - follow function naming convention `HTTPMETHODINLOWERCASE_ENDPOINT_(OPTIONAL)CASEDESCRIPTION_NUMERICINDEX`
  - don't forget to pipe the output of the cURL command into `jq` to prettify output


## example 
We want to test a successful case of the login endpoint, supplying valid credentials, and expecting 
- HTTP status: 200
- payload with "message" field set to "successfully logged in"

```
#added this function to the FUNCTIONS section of curlTests.sh

POST_login_success_1() {

    payload='{
        "email": "testUser1@test.com",
        "password": "testuser1password"
    }';

    curl \
     --include \
     --request 'POST' \
     --header 'Content-Type: application/json' \
     --cookie-jar 'cookies.txt' \
     --data "$payload" \
     "$URL/users/login"
}
```

finally, test the endpoint by navigating to the `expressBE/curlTests` directory and running `./curlTests.sh POST_login_success_1`

## final notes 
you can test for changes to cookies with `--cookie-jar` option, and you can supply saved cookies in requests with `--cookie`. 

if you want to prettify json body responses you can pipe the curl output into `jq`, but you need to remove the `--include` flag since that causes curl to output both the headers and the body. the jq only prettifies the body output. 





