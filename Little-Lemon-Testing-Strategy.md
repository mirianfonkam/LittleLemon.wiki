# Testing Strategy 

## Unit Testing 

* Aim for 100% test coverage of ViewModel, Data layer and Domain layer. 

## UI Testing

### Unit testing UI
* Given the assumption that all business logic and state changes are fully covered by unit tests, the goal of functional UI test is to ensure that the composable processes the `uiState` correctly and that the UI interaction leads to an invoked intents/viewActions that will be processed by the viewModel. 
* No need to double test logic. 
* Stateless composables help us architect focused and fast tests.

### Integration Testing with Maestro UI (In progress)