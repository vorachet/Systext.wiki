# Finite State Machine Modeling

## Output

https://cdn.rawgit.com/vorachet/Systext/9ddf28b1/Examples/FSMSimulationDemoDoc.html

## Input

[fsmExamples_ByModeler.syt](https://github.com/vorachet/Systext/blob/master/Examples/fsmExamples_ByModeler.syt)

```

@Model FSMExamplesByModeler
Elevator {
    up() {}        down() {}
    redOn() {}     redOff() {}
    greenOff() {}  greenOn() {}
    Ground InitialState [
      up() > First
      entry( redOn greenOff )
    ]
    First [
      down() > Ground
      entry( redOff greenOn )
    ]
}
StopWatch {
  turnOn() {}        turnOff() {}
  resetDisplay() {}  ensureTimer() {}
  syncDisplay() {}   start() {}
  stop() {}          stopTimer() {}
  reset() {}         split() {}
  unsplit() {}       freezeDisplay() {}
  OFF InitialState [ turnOn() > READY ]
  READY [
    start() > RUNNING
    turnOff() > OFF
    entry( resetDisplay )
  ]
  RUNNING [
    stop() > STOPPED
    split() > PAUSED
    turnOff() > OFF
    entry(ensureTimer syncDisplay)
  ]
  STOPPED [
    reset() > READY
    turnOff() > OFF
    entry(stopTimer)
  ]
  PAUSED [
    stop() > STOPPED
    unsplit() > RUNNING
    turnOff() > OFF
    entry(freezeDisplay)
  ]
}
StopWatchFSMView = createFSMView(StopWatch)
ElevatorFSMView = createFSMView(Elevator)
```