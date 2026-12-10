```plantuml
@startuml

title Cortex-A53 Bare-Metal Architecture\nPhase-1 through Phase-2 Step-8

actor Reset

participant "_start\n(startup.S)" as START
participant "VBAR_EL1" as VBAR
participant "Vector Table\n(vectors.S)" as VECTOR
participant "main()" as MAIN

participant "GicDriver" as GIC
participant "GicDistributor" as GICD
participant "GicCpuInterface" as GICC

participant "InterruptController" as IC

participant "GenericTimer" as TIMER

participant "ExceptionManager" as EM

participant "exception_entry.S" as ENTRY

participant "TimerHandler" as ISR

== Boot ==

Reset -> START : CPU Reset

activate START

START -> START : Setup Stack Pointer

START -> VBAR : Install Vector Base

START -> MAIN : bl main()

deactivate START

== System Initialization ==

activate MAIN

MAIN -> GIC : Initialize()

activate GIC

GIC -> GICD : Initialize()

activate GICD
GICD -> GICD : Enable Distributor
deactivate GICD

GIC -> GICC : Initialize()

activate GICC
GICC -> GICC : Set PMR
GICC -> GICC : Set BPR
GICC -> GICC : Enable CPU Interface
deactivate GICC

deactivate GIC

MAIN -> IC : RegisterHandler(GenericTimerNonSecure, TimerHandler)

MAIN -> TIMER : StartPeriodic()

activate TIMER

TIMER -> TIMER : Program CNTP_TVAL_EL0

TIMER -> TIMER : Enable CNTP_CTL_EL0

deactivate TIMER

MAIN -> MAIN : WFI Loop

== Interrupt Occurs ==

TIMER -> GICD : PPI 30 Fires

activate GICD

GICD -> GICC : Interrupt Pending

deactivate GICD

activate GICC

GICC -> VBAR : IRQ Signal

deactivate GICC

VBAR -> VECTOR : Branch To IRQ Vector

VECTOR -> ENTRY : IrqCurrentEL_SPX

activate ENTRY

ENTRY -> EM : ExceptionManager_HandleIrq()

activate EM

EM -> GIC : AcknowledgeInterrupt()

activate GIC

GIC -> GICC : Read GICC_IAR

activate GICC

GICC --> GIC : InterruptId = 30

deactivate GICC

GIC --> EM : InterruptId

deactivate GIC

EM -> IC : Dispatch(30)

activate IC

IC -> ISR : Execute()

activate ISR

ISR -> ISR : g_timerTicks++

deactivate ISR

IC --> EM : Handler complete

deactivate IC

EM -> GIC : EndOfInterrupt(30)

activate GIC

GIC -> GICC : Write GICC_EOIR

activate GICC

GICC --> GIC : Complete

deactivate GICC

deactivate GIC

EM --> ENTRY : IRQ handled

deactivate EM

ENTRY -> ENTRY : Restore Context

ENTRY --> VECTOR : ERET

deactivate ENTRY

@enduml
```
