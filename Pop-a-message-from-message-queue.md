## Method
`GET`

## Path
`/companies/:companyId/message`

## Description
Each company has a mailbox where the system send messages. This endpoints pop out one message at a time from the messagebox. The message will be deleted from the messagebox.

## Body
-

## Return
`
{
    "result": "OK",
    "data": {
        "type": "success",
        "msg": "Congratulation, you hiredBuddy Brozina"
    }
}
`
