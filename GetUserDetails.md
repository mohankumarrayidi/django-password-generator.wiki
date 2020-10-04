## getUserDetails

Returns the profile details of the specified user.

`param ID:` UniqueID of the user.Support ID's (**intuitCorpId,employeeNumber,intuitApplicantId,mail,_id,userName**)


`param retAll: `True if you need 'effectiveRoles','effectiveAssignments' Ex: `result.getUserDetails('mkumarrayi',True)`

### Examples:

> result.getUserDetails('mkumarrayi')

> result.getUserDetails('296854')

> result.getUserDetails('A4183121')

> result.getUserDetails('50002185707')

> result.getUserDetails('mohan_kumarrayidi@intuit.com')

> result.getUserDetails('e0f018fc-2998-433c-9af0-9c2aa036b680')



