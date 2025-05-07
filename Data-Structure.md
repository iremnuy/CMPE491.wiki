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
        +string wikidataID
        +Organization municipality
    }

    class Organization {
        +string name
        +date foundation
        +string type
        +string wikidataID
    }

   class Event {
        +string name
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

    class Bill {
        +string title
        +date proposalDate
        +LegislativeTerm proposedIn
        +date voteDate
        +string status
        +Organization proposedBy
        +string wikidataID
    }

    class Speech {
        +LegislativeTerm belongsTo
        +Person givenBy
        +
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
