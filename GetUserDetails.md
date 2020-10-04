## getUserDetails

Returns the profile details of the specified user.

`:param ID: UniqueID of the user. 
 Support ID's (intuitCorpId,employeeNumber,intuitApplicantId,mail,_id,userName)`

`:param retAll: True if you need 'effectiveRoles','effectiveAssignments' Ex: eim.getUserDetails('mkumarrayi',True)`

### Examples:

> result.getUserDetails('ki128849')

> result.getUserDetails('307358', True)

> result.getUserDetails('A4191822', True)

> result.getUserDetails('50002194884', True)

> result.getUserDetails('kristinejake.ignacio@concentrix.com', True)

> result.getUserDetails('10579fce-396d-44aa-afb8-544b2d22ea7b', True)



