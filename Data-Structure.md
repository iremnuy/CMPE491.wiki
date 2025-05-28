```mermaid
classDiagram
    class Person {
        +string name
        +date birthDate
        +string gender
        +Location represents
        +Organization memberOf
        +List~Affiliation~ affiliations
        +List~LegislativeTerm~ servedIn
        +List~Event~ participatedIn
        +string wikidataID
    }

    class Location {
        +string name
        +string country
        +string coordinate
        +int population
        +Organization currentMunicipality
        +string wikidataID
    }

 class Session {
        +LegislativeTerm heldIn
        +LegislativeYear heldIn
    }


    class Organization {
        +string name
        +date foundationDate
        +date endDate
        +Organization parentOrganization
        +string type
        +string wikidataID
    }

   class Event {
        +string name
        +Location location
        +date startDate
        +date endDate
        +string type
        +string wikidataID
    }

    class Affiliation {
        +date startDate
        +date endDate
        +string role
        +Organization organization
    }

    class LegislativeTerm {
        +string name
        +date startDate
        +date endDate
        +string wikidataID
    }

    class LegislativeYear {
        +string name
        +date startDate
        +date endDate
    }

    class Bill {
        +string title
        +List~string~ topic
        +Organization proposedBy
        +date proposalDate
        +LegislativeTerm proposedIn
        +date voteDate
        +LegislativeTerm votedIn
        +bool approvedInParliament
        +bool approvedByPresident
        +date cancelDate
        +LegislativeTerm cancelledIn
        +string status
        +string wikidataID
    }

    class Speech {
        +date proposalDate
        +LegislativeTerm belongsTo
        +Person givenBy
        +string type
        +List~string~ topics
    }


    Person --> Location : represents
    Person --> Organization : memberOf
    Location --> Organization : isMunicipalityOf
    Person --> Affiliation : servedAs
    Person --> LegislativeTerm : servedIn
    Person --> Event : participatedIn
    Bill --> LegislativeYear: proposedIn
        Bill --> Organization : proposedBy
     Bill --> Session : acceptedIn
    Bill --> Session : rejectedIn
    Bill --> List~Session~ : discussedIn
    Speech --> Session : belongsTo
    Session --> LegislativeYear : heldIn
    LegislativeYear --> LegislativeTerm : partOf
    Speech --> Person : givenBy



```

Some possible imporvements we can think about in the future:

-  Speech class
- More than one person can serve in the same post in the same legislative year-term (they can resign or die etc.) 
- We should make the person-affiliation-legislative term logic more clear and precise as it is not now
