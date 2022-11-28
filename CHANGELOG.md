# This is the Changelog of this project.
### Note
* if there is a change on ```Dependency```, ```npm install``` is needed install the new dependency.
* if there is a change on ```Database```, ```npm run db:gen``` is needed to generate the database type to database.

## 28/11/2022
### Database
 - [Removed] Post_Body
 - [Added] body (Student_Post)
 - [Added] default value for score, seen (Student_Post)
 - [Removed] isSeen (Restaurant)
 - [Added] isLike, updatedAt (Restaurant_Like_By_User)

## 27/11/2022
### Database
 - [Removed] Transaction_Paymethod
 - [Removed] E_Banking (Transaction Module)
 - [Added] Transaction_Paymethod (enum)

## 26/11/2022
### Database
 - [Fixed] change PK for Ban_Status to userId and reason
 - [Added] zone (Restaurant, SReview_Shop)
 - [Removed] view (Shop_Product)
 - [Fixed] change filter relation from 1-1 to 1-n (Announcement)
 - [Removed] Transaction_Paytype, MESSAGE (Payment_Type), Kmutt_Point_History, Kmutt_Point, errId (Transaction_Detail), tokenId (Transaction_Paymethod)
 - [Added] crId, ebId, qrId (Transaction_Paymethod)
 - [Fixed] roleId (Community_User) relation from 1-1 to 1-n
 - [Fixed] isRead from Noti_Object to User_Noti_Object
 - [Added] userId (Noti_Object)
 - [Fixed] date format from Timestamp to Time (Restaurant_Open, Restaurant_Close)

## 25/11/2022
### Database
 - [Fixed] PK for Sn_In_Library
 - [Fixed] filterId (Announcement_Filter)
 - [Added] userId (Task_Folder)

## 22/11/2022
### Database
 - [Removed] Chat_User
 - [Removed] deleted (Chat_Room)
 - [Added] Chat_Individual

## 21/11/2022
### Database
 - [Added] status (Community_User)
 - [Removed] Noti_Setting_Email and Noti_Setting_App
 - [Fixed] Change Noti_Type to enum
 - [Fixed] Change Modules to enum
 - [Fixed] Change Template to enum
 - [] Schema dropped, Delete every migration file before this.

## 20/11/2022
### Database
 - [Fixed] Missing roomId (Activity_Poll)

## 19/11/2022
### Dependency
 - [UPDATE] update chakra-ui to version 2.4.1
 - [Fixed] npm audit fix --force
 - [ADD] SOCKET.IO (BACKEND) authenticated by jwt token Authorization header ( we can get token using ```[GET]``` ```/auth/sockettoken``` in backend )
 - [ADD] socket.io-client (FRONTEND)

### Database
 - [Added] Post_On_Page for Annnouncement module
 - [Fixed] DateTime format to try prevent null

## 17/11/2022
### Database
 - [Removed] notiTypeName in Noti_Type table
 - [Fixed] change DateTime to Date for annExpired in Announcement
 - [Fixed] move annTopic, annDetail from Announcement to Post_To_Language
 - [Removed] languageId from Announcement
 - [Added] relation from userId (SReview_Comment) to User_Profile
 - [Added] Interaction for onDelete

## 16/11/2022
### Database
 - [Added] Attribute for datatype String, Decimal and Float

## 15/11/2022
### Database
 - [Fixed] datatype for all the JSON in Analytic Module
 - [Added] format DateTime to not store milleseconds

## 14/11/2022
### Database
 - [Fixed] FK for User_Back, Login_Info, Login_Detail, Logout_Info, Logout_Detail

## 13/11/2022
#### Database 
 - [Removed] status (Follow)
 - [Removed] limit (User_Report)
 - [Added] date (User_Block)
 - [Remove] status (User_Block)
 - [Fixed] EXP and Action_To_XP relation become 1-n
 - [Fixed] Combine Follow and Following_Rating
 - [Remove] bodyId (Post_Body)
 - [Fixed] Emote_Collection
 - [Added] relation from newUserId (Repost) to User_Profile
 - [Added] cuid type to notiObjectId, templateId, valueId, moduleId, notiTypeId
 - [Fixed] remove Description and move desc to Event
 - [Fixed] Course and Assignment
 - [Fixed] use userId as PK (Task_Track)
 - [Remove] statusId (Announcement_Post), delId (Announcement_Delete)
 - [Fixed] rename cUserId to userId (Chat_User)
 - [Remove] User_ProfileUserId relation in Chat_Room
 - [Fixed] repoint relation in User_To_Room from User_Profile to Chat_User
 - [Added] relation from senderId (Message) to Chat_User
 - [Added] relation from userId (Chat_Quote) to Chat_User
 - [Added] RESTAURANT, TRANSACTION to Message_Type
 - [Fixed] relation in Card_Queue
 - [Added] relation from communityOwner (Community) to User_Profile
 - [Added] relation from fileSender (File_Info) to User_Profile
 - [Added] Access_Type (enum) for File_Access
 - [Added] File_History
 - [Added] relation from userId (User_Back) to User_Profile
 - [Fixed] Word_Report, Word_Report_Detail table name case
 - [Remove] favId (Sn_Fav), recentId (Sn_Recent), accessId (Sn_Access)
 - [Remove] inLibId (Sn_In_Library)
 - [Remove] @unique from errId (Transaction_Error)
 - [Remove] payTypeId (Transaction, Transaction_Paytype)
 - [Added] point (Kmutt_Point)
 - [Added] relation from productId (Shop_Coupon) to Shop_Product
 - [Remove] qTitle, qDesc (Question_Answer)
 - [Added] text (Question_Answer)
 - [Fixed] Analytic_Report missing column
 - [Added] onDelete: Cascade (Login_Info, Login_Detail, Logout_Info, Logout_Detail)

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
