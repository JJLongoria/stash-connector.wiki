# [**Administration**]()

Section with all endpoints and operation from `/rest/api/1.0/admin/*`. 

This group contains all administration related tasks like **Create groups** or **users**, **grant** or **revoke** general **permissions**, get or update de **license**, manage the **mail server** or see the Stash **clusters**

All available operations are listed below:

- [**Administration**](#administration)
  - [**Groups**](#groups)
    - [**List**](#list)
    - [**Create**](#create)
    - [**Delete**](#delete)
    - [**Add Users**](#add-users)
    - [**List Members**](#list-members)
    - [**List Non Members**](#list-non-members)
  - [**Users**](#users)
  - [**Permissions**](#permissions)
  - [**License**](#license)
  - [**Mail Server**](#mail-server)

## [**Groups**]()

### [**List**]()

Retrieve a page of groups. 

[**Parameters**]()
| Name            | Type                  | Required | Description                                                                   |
| --------------- | --------------------- | -------- | ----------------------------------------------------------------------------- |
| **filter**      | [**`string`**]()      | &cross;  | If specified only group names containing the supplied string will be returned |
| **pageOptions** | [**`PageOptions`**]() | &cross;  | Page options to paginate results (or obtain more results per page)            |


[**Return**]()



[**Examples**]()

### [**Create**]()

Create a new group

### [**Delete**]()

Deletes the specified group, removing them from the system. This also removes any permissions that may have been granted to the group

### [**Add Users**]()

Add multiple users to a group

### [**List Members**]()

Retrieves a list of users that are members of a specified group

### [**List Non Members**]()

Retrieves a list of users that are members of a specified group

## [**Users**]()

## [**Permissions**]()

## [**License**]()

## [**Mail Server**]()