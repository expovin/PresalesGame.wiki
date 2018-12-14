## Method
`POST`

## Path
`/market/proposal/:companyId/:presalesId`

## Description
Company identified by :companyId make an offer to a person identified by :presalesId

## Body
`{ value: 100
}`

## Return
`
{
    "result": "OK",
    "message": Proposal from Company Pizza Hut has been sent to Jim Carrey 
}
`