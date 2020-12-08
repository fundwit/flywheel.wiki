Welcome to the flywheel wiki!


# Core Domain Model

#### StateMachine

StateMachine is a compute module, used to computing State.

class StateMachine {
  State[]
  Transistion[]
}

class Transition {
  State From
  State To
}


#### Flow
Flow is a work flow with current state and property data.

map old states to new states when update state machine.

class Flow {
  State // calculate by StateMachine

  Property[]
}