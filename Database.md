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


  Report {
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
    DateTime date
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
    String comment
    DateTime cmTime  
  }


  Repost {
    String newPostId
    String newUserId
    DateTime newPostTime  
  }

    User_profile o{--|| Major : "studentMajor"
    Detail o|--|| User_profile : "student"
    Major o{--|| Faculty : "majorFaculty"
    Role o|--|| User_profile : "studentRole"
    Follow o{--|| User_profile : "follower"
    Follow o{--|| User_profile : "following"
    Report o{--|| User_profile : "reporter"
    Report o{--|| User_profile : "reporting"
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
 ```
