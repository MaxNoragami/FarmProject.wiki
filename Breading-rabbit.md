```mermaid
classDiagram
    class BreadingRabbit {
        Int Id
        String Name
        Status State

        Breed(MaleRabbitId id, DateTime when)
        RegisterSuccesfulImpregnation()
    }

    class PotentialImpregnation {
        MaleId maleId
        
        RegisterSuccesfulImpregnation()
    }

    BreadingRabbit --> BreadingEvent
    BreadingRabbit *-- PotentialImpregnation
```