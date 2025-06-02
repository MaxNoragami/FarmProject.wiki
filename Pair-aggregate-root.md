```mermaid
classDiagram
    class Pair {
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
    Pair o-- MaleRabbit
    Pair ..> SuccesfulImpregnationEvent
```