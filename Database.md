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


  Friend {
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

    User_profile o{--|| Major : "studentMajor"
    Detail o|--|| User_profile : "student"
    Major o{--|| Faculty : "majorFaculty"
    Role o|--|| User_profile : "studentRole"
    Follow o{--|| User_profile : "follower"
    Follow o{--|| User_profile : "following"
    Friend o{--|| User_profile : "friends"
    Friend o{--|| User_profile : "friendsWith"
    Report o{--|| User_profile : "reporter"
    Report o{--|| User_profile : "reporting"
    Block_Friend o{--|| User_profile : "blocker"
    Block_Friend o{--|| User_profile : "blocking"
    EXP o|--|| User_profile : "student"
    Action_to_XP o|--|| EXP : "xpGain"
 ```
