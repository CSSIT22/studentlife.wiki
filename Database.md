Here is our ER diagram 
```mermaid
erDiagram
  User_profile {
    String userId
    String studentId
    String fName
    String lName
    String email
    Bytes image  
  }


  Detail {
    DateTime birth
    String sex
    String address
    String hobby
    String phone
    Int year  
  }


  Major {
    String majorId
    String majorName  
  }


  Faculty {
    String facultyId
    String facultyName  
  }


  Role {
    String club
    String rank
    DateTime expire_date  
  }


  Follow {
    Boolean status
    DateTime date  
  }


  User_Report {
    Int limit
    String reason
    DateTime date  
  }


  Block_Friend {
    Boolean status  
  }


  EXP {
    Int currentXP
    Int level  
  }


  Action_to_XP {
    String actionType
    Int actionXp
    DateTime date  
  }


  Student_Post {
    String postId
    DateTime lastEdit
    Int score
    Boolean seen  
  }


  Following_Rating {
    String followingId
    Int score  
  }


  Post_Body {
    String text  
  }


  Image_Container {
    String imgId
    String imageAddress  
  }


  Video_Container {
    String vidId
    String vidAddress  
  }


  Student_Reacted {
    String emoteId  
  }


  Student_Comment {
    String commentId
    String comment
    DateTime cmTime  
  }


  Repost {
    String newPostId
    String newUserId
    DateTime newPostTime  
  }


  Post_Report {
    String reason  
  }


  Comment_Report {
    String reason  
  }


  Hide_Post {
  
  }


  Hide_Comment {
  
  }


  User_Noti_Object {
  
  }


  Noti_Object {
    String notiObjectId
    DateTime date
    Boolean isRead
    String url  
  }


  Template {
    String templateId
    String template  
  }


  Value {
    String valueId
    String value  
  }


  Module {
    String moduleId
    String moduleName  
  }


  Noti_Type {
    String notiTypeId
    String notiType
    String notiTypeName
    String notiTypeDesc  
  }


  Noti_Setting_Email {
  
  }


  Noti_Setting_App {
  
  }

    User_profile o{--|| Major : "studentMajor"
    Detail o|--|| User_profile : "student"
    Major o{--|| Faculty : "majorFaculty"
    Role o|--|| User_profile : "studentRole"
    Follow o{--|| User_profile : "follower"
    Follow o{--|| User_profile : "following"
    User_Report o{--|| User_profile : "reporter"
    User_Report o{--|| User_profile : "reporting"
    Block_Friend o{--|| User_profile : "blocker"
    Block_Friend o{--|| User_profile : "blocking"
    EXP o|--|| User_profile : "student"
    Action_to_XP o|--|| EXP : "xpGain"
    Student_Post o{--|| User_profile : "postOwner"
    Following_Rating o{--|| User_profile : "scoreGiver"
    Post_Body o|--|| Student_Post : "bodyOf"
    Image_Container o{--|| Student_Post : "postImage"
    Video_Container o{--|| Student_Post : "postVid"
    Student_Reacted o{--|| User_profile : "reacter"
    Student_Reacted o{--|| Student_Post : "reactOn"
    Student_Comment o{--|| User_profile : "commenter"
    Student_Comment o{--|| Student_Post : "commentOn"
    Repost o{--|| Student_Post : "originalPost"
    Post_Report o{--|| User_profile : "reporter"
    Post_Report o{--|| Student_Post : "reported"
    Comment_Report o{--|| User_profile : "reporter"
    Comment_Report o{--|| Student_Comment : "reported"
    Hide_Post o{--|| User_profile : "hider"
    Hide_Post o{--|| Student_Post : "hided"
    Hide_Comment o{--|| User_profile : "hider"
    Hide_Comment o{--|| Student_Comment : "hided"
    User_Noti_Object o{--|| Noti_Object : "notiObject"
    User_Noti_Object o{--|| User_profile : "user"
    Noti_Object o{--|| Template : "template"
    Noti_Object o{--|| Module : "module"
    Value o{--|| Noti_Object : "valueOf"
    Noti_Setting_Email o|--|| User_profile : "userSetting"
    Noti_Setting_Email o|--|| Noti_Type : "notiSetting"
    Noti_Setting_App o|--|| User_profile : "userSetting"
    Noti_Setting_App o|--|| Noti_Type : "notiSetting"
 ```
