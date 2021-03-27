# Planned Routes

## /lists/ ["GET"]
---
- gets all list with associated task
- tasks also include all its comments

## /lists/create ["POST"]
---
- creates new list
- returns all list in DB

## /lists/update/:id ["PUT"]
---
- updates list at 🆔 
- returns all list in DB

## /lists/delete/:id ["DELETE"]
---
- deletes list at 🆔 
- deletes in O(n)

## /task/:id ["GET"]
---
- gets task info at 🆔 

## /task/update/:id ["PUT"]
---
- updates task at 🆔 

## /task/check/:id ["PUT"]
---
- changes task status from incomplete to complete and vise versa

## /task/create ["POST"]
---
- creates new task

## /task/delete/:id ["DELETE"]
- deletes task at 🆔 

## /comment/create ["POST"]
---
- creates new comment

## /comment/update/:id ["PUT"]
---
- updates comment at 🆔 

## /comment/delete/:id ["DELETE"]
- deletes comment at 🆔 

## /users/ ["POST"]
- signs up user

## /session/ ["POST"]
- logs in user

## /session/ ["GET"]
- checks clients cookie for token, if found logs user in

## /session/ ["DELETE"]
- deletes token (logs out user)