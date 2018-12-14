## Method
`POST`

## Path
`/companies/:companyId/ProductFeature`

## Description
Improve a specific product feature. Company can invest money to improve a specific feature.

## Body
`{feature : "Pixel Perfect", money : 100 }
`

## Return
`
{
    "result": "OK",
    "message" : "Feature Pixel Perfect has been improved by 10%"
}
`

or

`{
    "result": "WARNING",
    "message" : "Sorry you have no enought money."
}
`