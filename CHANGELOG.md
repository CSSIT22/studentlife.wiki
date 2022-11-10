# This is the Changelog of this project.
### Note
* if there is a change on ```Dependency```, ```npm install``` is needed install the new dependency.
* if there is a change on ```Database```, ```npm run db:gen``` is needed to generate the database type to database.

## 9/11/2022
#### Dependency
 - [Added] react-tinder-card (Frontend)
 - [Added] lottie-react (Frontend)

#### Component
 - [Added] add Notitable to NavBar

#### Database 
 - [Added] add ANNOUNCEMENT_APPROVER for Role_Type

## 7/11/2022
#### Database 
 - [Fixed] majorId & facultyId change datatype from Int to String
 - [Fixed] Change the way Role works for Announcement and Schedule module
 - [Added] Seperate Role table for Community module

## 6/11/2022
#### Dependency 
 - [Added] cors (backend)

## 5/11/2022
#### Dependency 
 - [Added] @chakra-ui/icon (Frontend)
 - [Added] Axios (Frontend)

#### Database
 - [Added] Finished the first draft of prisma.schema 

## 4/11/2022
#### Components
 - [Added] IsRight , disableText to secondarynav props on NavBar
 - [FIX] Icon props to accept image in secondarynav props on NavBar 

| props | types | Description |
|--------|-------|------------|
| IsRight | Optional | Align Navbar items to the right of Navigation Bar on desktop |
| diableText | Optional | Show only Icon ( Text will be popup on desktop and will show as normal behavior on mobile ) |
| Icon | Optional | Display Icon from the left of Navigation Bar item. It will accept Icon from React-Icon ( more info : https://react-icons.github.io/react-icons/ ) and Image. |
