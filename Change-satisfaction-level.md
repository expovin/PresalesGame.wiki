## Method
`POST`

## Path
`/presales/:presalesId/satisfaction`

## Description
Change satisfaction level

## Body
Only one parameter percentage | absolute need to be pass.
`{
    percentage : 10,
    absolute : 72
}`

## Return
`
{
    "result": "OK",
    "message" : "Satisfaction level has been changes "
}
`