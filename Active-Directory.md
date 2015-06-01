# Active Directory

## User Administration

### Get a list of groups a user is in

    Get-ADPrincipalGroupMembership 61408a | select name

### Check if AD user exists

    $ADUser = Get-ADUser -Filter {SamAccountName -eq $User.Name}

<ul>
	<li>If user does not exist, $ADUser will be $null</li>
	<li><a href="http://social.technet.microsoft.com/wiki/contents/articles/12037.active-directory-get-aduser-default-and-extended-properties.aspx">Get-ADUser Default and Extended Properties</a></li>
</ul>

### Group Administration

#### Get members of a group
    Get-ADGroupMember GROUPNAME | select name

#### Add user to a group
    Add-ADGroupMember "GroupNAME" -Member USERNAME

#### Remove a user from a group

remove-adgroupmember "GroupNAME" -Member USER_NAME

#### Find names of groups containing a string

    Get-ADGroup -Filter {name -like "*STRING*"} | select name

### ACL - Access Control List

#### Get ACL for a folder

    get-acl | format-list
<a href="https://technet.microsoft.com/en-us/library/ff730951.aspx">Working with Security Descriptors</a>
