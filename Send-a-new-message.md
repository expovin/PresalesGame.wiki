## Method
`POST`

## Path
`/companies/:companyId/message`

## Description
Each company has a mailbox where the system send messages. This endpoints push a new message in the company's messagebox.

## Body
`
{ message : 'This is a message to the company'}
`

## Return
`
{
    "result": "OK",
    "message": "Message sent"
}
`
