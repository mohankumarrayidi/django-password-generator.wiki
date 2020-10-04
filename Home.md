Welcome to the django-password-generator wiki!




[getUserDetails](1)

Returns the profile details of the specified user.

`param ID:` UniqueID of the user.Support ID's (**intuitCorpId,employeeNumber,intuitApplicantId,mail,_id,userName**)


`param retAll: `True if you need 'effectiveRoles','effectiveAssignments' Ex: `result.getUserDetails('mkumarrayi',True)`

Examples:

> result.getUserDetails('mku')

> result.getUserDetails('296333854')

> result.getUserDetails('A4183134421')

> result.getUserDetails('50004562185707')

> result.getUserDetails('mohan@gmail.com')

> result.getUserDetails('r45663w4-2998-433c-1245-9c2aa036b680')