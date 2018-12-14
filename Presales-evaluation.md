## Method
`GET`

## Path
`/market/evaluate`

## Description
Make people unenployed evaluate their proposal and join a company, meanwhile employed people may leave the company. At the end of this phase new opportunities replace the old ones. This phase send webSocket messages to all clients to interrupt the companis activity.

## Body
-

## Return
Data fields contain the list of companies and for each company the list of people joined the company. The resigned field list the presalesId who have resigned
`
{
    "result": "OK",
    "data": {
        "027007c1eb9395f1ee3b43a818f500e2": [4baac6f6c958263ac6920f847ccd0a80, 4baac6f6c958263ac6920f847ccd0a80],
        "1e23016ba25ac99b99412a3c1a5ae593": [],
        "d4da2e9fa20d75464af343a105544967": [],
        "70b9e2d0a4c3c4ed2b2ba99b7324cf42": [],
        "1f638c74d0505e3f75c3c866d0db5f92": []
    },
    "resigned": [
        "4c13a2e7b757a41cd8a241979d1d6a23",
        "18f63541ccb152c0fc4058dbfb6f9150",
        "4e7755d1286750134a4b55597ea9897b"
    ]
}
`