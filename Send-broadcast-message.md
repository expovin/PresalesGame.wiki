## Method
`PUT`

## Path
`/admin/wsMessage`

## Description
Send a webSocket message to all connecte clients. Type field (start|actions|end) determine the client behaviour.
* start   --> Open a non closable, escapable, dismissable modal with a title sent in the msg.type fiels.
* actions --> Add a bullet point in the modal. Text in the msg.type and msg.result
* end     --> Add a close button in the modal

## Body

`{
    type : start|actions|end,
    msg : { type : "Some Text", result : "Additional info" }
}`

## Return
`
{
    "result": "OK",
    "message" : "Message has been sent"
}
`