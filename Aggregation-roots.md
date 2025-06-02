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

classDiagram
    class Pair {
        + int Id
        + BreadingRabbit Female
        + MaleRabbitId Male
        + DateTime when
        + registerSuccess()
        + registerFail()
    }

    class BreadingRabbit {
        + int Id
        + changeStatusToImpregnated()
        + changeStatusToReady()
    }

    Pair o-- BreadingRabbit
    Pair ..> SuccesfulImpregnationEvent
```

```mermaid
classDiagram
    class Pair {
        + int Id
        + BreadingRabbit Female
        + MaleRabbitId Male
        + DateTime when
        + registerSuccess()
        + registerFail()
    }

    class BreadingRabbit {
        + int Id
        + changeStatusToImpregnated()
        + changeStatusToReady()
    }

    Pair o-- BreadingRabbit
    Pair ..> SuccesfulImpregnationEvent
```