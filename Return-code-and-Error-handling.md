# Return Code
All endpoints return an object having a result information and optionally data or message

## Result information
 The result information could be one of the following values:
* **OK** : The operation run sucesfully
* **WARNING** : There are some not critical errors
* **ERROR** : Some fatal error has occurred. This is not yet fully implemented

## Data
All informative endpoint return the data in te datafields.
For instance, in order to get the list of all companies it's need to call the endpoint

` GET /companies`

Which in case of success return

`
{
    "result": "OK",  
    "data": {  
            ... some data here ...  
     }  
}
`

## Message
All operations which does not return data (PUT, POST, DELETE) return the message field instead for data field. Some additional fields may added:

For instance, in order to create a new company

` POST /companies`

Which in case of success return

`{
    "result": "OK",
    "message": "Added company MyCorp",
    "id": "a1194c066ad9ff98e9dba4c0e188ffd6"
}`