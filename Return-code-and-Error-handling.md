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

`{
    "result": "OK",
    "data": {
        "a1194c066ad9ff98e9dba4c0e188ffd6": {
            "id": "a1194c066ad9ff98e9dba4c0e188ffd6",
            "budget": 1000,
            "presalesTeam": [],
            "peopleToConfirm": [],
            "proposal": [],
            "brendRecognition": 0,
            "totalHours": 0,
            "lastQBudget": 0,
            "lastQbrendRecognition": 0,
            "messages": [],
            "isBAMEnabled": false,
            "isTOPEnabled": false,
            "recursivelyQuartelyCost": 50,
            "ProductBasicFeatures": [
                {
                    "name": "Adaptive",
                    "score": 87
                },
                {
                    "name": "Mashup",
                    "score": 69
                },
                {
                    "name": "Associative",
                    "score": 68
                },
                {
                    "name": "Mobile",
                    "score": 66
                },
                {
                    "name": "Smart search",
                    "score": 59
                },
                {
                    "name": "Georeference",
                    "score": 32
                }
            ],
            "productFeatures": [
                {
                    "name": "Adaptive",
                    "score": 81
                },
                {
                    "name": "Mashup",
                    "score": 67
                },
                {
                    "name": "Associative",
                    "score": 67
                },
                {
                    "name": "Mobile",
                    "score": 63
                },
                {
                    "name": "Smart search",
                    "score": 61
                },
                {
                    "name": "Georeference",
                    "score": 30
                }
            ],
            "improvablePointsFeatures": 5,
            "isBankrupt": false,
            "brandRecognInvestments": [],
            "oppyCompeted": {},
            "oppyNotCompeted": [],
            "endQuarterRemainingHours": [],
            "oppyConstraint": {
                "flgValue": false,
                "Value": [
                    0,
                    9999
                ],
                "flgQualification": false,
                "Qualification": [
                    1,
                    2,
                    3,
                    4,
                    5
                ],
                "flgTrend": false,
                "Trends": [],
                "flgFeature": false,
                "Feature": [],
                "flgWorkers": false,
                "Workers": [],
                "flgIndustry": false,
                "Industry": []
            }
        }
    }
}
`

