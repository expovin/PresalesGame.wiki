## Method
`POST`

## Path
`/market/retentionBonus/:companyId/:presalesId`

## Description
Company identified by :companyId pay a retention bonus for the person identified by :presalesId

## Body
`{
money: 120
}`

## Return
`
{
    "result": "OK",
    "message": "Retention bonus has been sent to Jim Carry"
}
`