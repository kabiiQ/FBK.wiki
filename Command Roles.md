 # 🤖 Role Assignment Commands  

Role commands allow general users to assign themselves specific roles.

There are two types of role commands you may choose to work with:
- Unlocking roles that can then be self-assigned with the "role" command.
- Creating a custom command for a specific role.

# Allowing users to self-assign roles 

The `role` command (or `gimme`/`iam` aliases, if you prefer those from other bots) allows your server members to join groups by assigning themselves roles you have "unlocked". 

> 🛑 Be very careful unlocking roles, and ensure unlocked roles do not have any dangerous server or channel permissions, as anyone will be able to access these roles. 

To allow users to self-assign roles using the `role` command, you must first unlock a role. 

<hr />

## Self-Assigning Roles with the `role` Command

Once a role is unlocked, any user can use the `role`/`iam`/`gimme` command to give themselves that role. 

Using the command again (when they already have the role) will allow a user to **remove that role** from themselves.

| Usage
| ---
| `role <role name>`
| `iam <role name>`
| `gimme <role name>`

<hr />

## Unlocking Roles 

> 🔐You may only unlock a role if you are able to assign the role normally within Discord. This means you must have the `Manage Roles` permission and the role you are unlocking must be below your highest role in the server's role setup. 

Unlocking a role makes it self-assignable to any user using the `role` command. 

Usage: `unlock <role name or ID>`

Example: 

![](https://i.imgur.com/jZu7wH1.png)

<hr />

## Locking Roles

Locking a role will make the role no longer self-assignable.

Usage: `lock <role name or ID>`

<hr />

## Listing Unlocked Roles with `roles`

Any user can use `roles` to view the roles they can assign themselves.

Usage: `roles`

## Example: 

![](https://i.imgur.com/HwNrKSd.png)

# Custom Role Commands

Custom role commands allow you to create custom commands that users may execute to assign themselves a specific role. 

> 🛑 Once created, a custom role command will allow any user to assign themselves that role. Be careful with the permissions assigned to any role available to the public in your server. <br /> 

# **Tasks**

## Creating a custom role command

## Removing a custom role command

## Listing existing custom role commands