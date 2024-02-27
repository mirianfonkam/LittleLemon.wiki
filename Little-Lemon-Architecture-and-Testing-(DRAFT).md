# ViewModel Architecture
* Inspired on Model-View-Intent
* ViewModel has only one public method: `handleViewAction(viewAction: T)`
* It holds a `uiState`.
* It receives a `uiAction`/`viewAction` from the Composable (View)

## uiState

### Variables to hold state of UI
* UI data that mutates and must be held across recompositions  

### Variables to trigger `VMEvents` 
* One-off events/side effects processed and triggered by ViewModel

## uiAction
* User interactions in the UI that result in a change in state

# Composable UI

## Parent Composable

### viewState

### viewAction

### Composable Content
* Stateless Composable to facilitate functional testing.
* Receives the `viewState` data class.
* Receives the `viewAction` higher order function/lambda. 

### Composable Effect 

***

# Testing Strategy 

## Unit Testing 

* 100% test coverage of ViewModel, Data layer and Domain layer. 

## UI Testing

### Unit testing UI
* Given the assumption that all business logic and state changes are fully covered by unit tests, the goal of functional UI test is to ensure that the composable processes the `uiState` correctly and that the UI interaction leads to an invoked intents/viewActions that will be processed by the viewModel. 
* No need to double test logic. 
* Stateless composables help us architect focused and fast tests.

### Integration Testing with Maestro UI (In progress)

