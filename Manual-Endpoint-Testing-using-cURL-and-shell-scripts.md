## introduction


Because Postman stopped allowing local storage, we moved manual endpoint testing to a more primitive but better future-proofed system of using CLI tools `cURL` and `jq` in a shell script. We will try this out and see if it is able to meet our needs, and if not, explore graphical tools again. 

## workflow
- before coding up endpoint, create tests to cover foreseeable possibilities for example: 
  - improper keys, data-types, values for payloads POST'd, PUT'd 
  - valid cases. often, try to do more than 1 variations on valid cases 
- add function to the `curlTest.sh` file on the top of the file in the FUNCTIONS section 
  - follow function naming convention `HTTPMETHODINLOWERCASE_ENDPOINT_(OPTIONAL)CASEDESCRIPTION_NUMERICINDEX`
  - don't forget to pipe the output of the cURL command into `jq` to prettify output
- add an execution to the switch case that checks the first parameter at the top of the file in EXECUTION PARAMETERS section 
- execute test from command line in the root directory of BE project using syntax `./curlTest.sh FUNCTIONNAME`



## example 
We want to test a couple with the new endpoint to create users: 
- with correct values and fields does the endpoint respond with 201 HTTP status code and 


