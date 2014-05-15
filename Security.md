This document describes base security concepts used in registries.

# User
In registries project are all entities organized in registries (tables). Security model can use any (configurable parameter) registry as base registry for definition of system users. Any user intended to act as operator (can do any non-public operations) has to have role _System User_

# Security structures
All security related information assigned to registry entity are defined in _systemCredentials_ property. This property is strictly reserved for security management and should be never used in publicly accessible schema.

# Role
Roles are assignable directly to user. Base role distinguishing common public user and system user is role _System User_.  
Roles are defined as part of _systemCredentials_ property in its own property _roles_. Each role is defined as own property:

```
"systemCredential": {
  "type": "object",
  "properties": {
    "roles": {
      "type": "object",
      "properties": {
        "System User": {
          "type": "boolean",
          "required": false
        }
      }
    }
  }
}
```

# Groups
System users can be members of security group. Membership in security group is defined in _systemCredentials_ property in its own property _groups_.  
```
"systemCredential": {
  "type": "object",
  "properties": {
    "groups": {
      "type": "array",
      "items": {
        "type": "object",
        "properties" {
          "registry": "string",
          "id": "string"
        }
      }
    }
  }
}
```
where group name is particular group name.

Groups are organized in tree structure. Each group can have none or exactly one parent group. Groups are defined in special registry.