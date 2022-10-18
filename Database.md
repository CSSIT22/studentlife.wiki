Here is our ER diagram 
```mermaid
${"erDiagram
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

    User_profile o{--|| Major : \"studentMajor\"
    Detail o|--|| User_profile : \"student\"
    Major o{--|| Faculty : \"majorFaculty\"
    Role o|--|| User_profile : \"studentRole\"
":1:-1} ```
