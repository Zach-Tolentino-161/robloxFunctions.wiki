# robloxFunctions
[![Build Status](https://travis-ci.org/joemccann/dillinger.svg?branch=master)](https://travis-ci.org/joemccann/dillinger)
#### What is robloxFunctions?
##### RobloxFunctions is a package that will use Roblox's API to get data like users, friends, followers and etc.
#### The way to get a random username do this:
`from robloxFunctions.Users import *`

`print(get_random_user())`

#### It can return [`Roblox`](https://www.roblox.com/users/1/profile) or any other username.

#### There are a lot of features like you can raise errors:
`from robloxFunctions.Exceptions import *`

`username = "Roblox"`

`raise InvalidUserError(user=username)`

This will return `{user} is an invalid user.` without inputting a message. 