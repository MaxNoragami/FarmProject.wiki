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