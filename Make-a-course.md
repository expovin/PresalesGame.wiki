## Method
`POST`

## Path
`/market/course/:companyId/:presalesId`

## Description
Company identified by :companyId pay a course for the person identified by :presalesId

## Body
Only one between marketTrend and feature need to be evaluated
`{
marketTrend : "Big Data",
feature : "Docker",
money: 120,
hours: 16
}`

## Return
`
{
    "result": "OK",
    "data": [{quarter: "2019 Q4", course: "Effective Visualization"}, { ... other courses }]
}
`