## getUserDetails

Returns the profile details of the specified user.

`:param ID: UniqueID of the user. 
 Support ID's (intuitCorpId,employeeNumber,intuitApplicantId,mail,_id,userName)`

`:param retAll: True if you need 'effectiveRoles','effectiveAssignments' Ex: eim.getUserDetails('mkumarrayi',True)`

### Examples:

> result.getUserDetails('ki128849')

> result.getUserDetails('ki128849', True)


