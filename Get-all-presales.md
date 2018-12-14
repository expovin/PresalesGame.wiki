## Method
`GET`

## Path
`/presales`

## Description
Get the list of presales according to the employed header parameter
## Body
-

## Header Params
`employed : true|false|undefined`
Employed header parameter specify whether list employed, unenployed or all presales people

## Return
`
{
    "result": "OK",
    "data": [ "a11d415df61ce4a03673a048b0a861cd" : { .. Presales data }, 
              "42034892cddd25da62c9e8887e42f5dd"] { .. Presales data }
}
`