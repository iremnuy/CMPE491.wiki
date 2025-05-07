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
    Location --> Organization : municipality
    Person --> Affiliation : hasAffiliation
    Person --> LegislativeTerm : servedIn
    Person --> Event : participatedIn
    Bill --> LegislativeTerm : proposedIn
        Bill --> Organization : proposedBy
    Speech --> LegislativeTerm : belongsTo
    Speech --> Person : givenBy

```

Some possible imporvements we can think about in the future:

-  Speech class
