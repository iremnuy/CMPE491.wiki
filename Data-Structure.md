```mermaid 
classDiagram
    class Person {
        +string name
        +date birthDate
        +Location represents
        +Organization memberOf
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

    Person --> Location : represents
    Person --> Organization : memberOf
    Location --> Organization : municipality
```

Some possible imporvements we can think about in the future:

-  Speech class
-  Legislative Term class
-  Event class
- Bill class
- Party Membership class (historical)
- Role class (mp, minister, journalist, celebrity etcç)