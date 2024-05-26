<h1 align="center">🍋 Little Lemon Architecture and Testing 🍋</h1> 

The Little Lemon app is a simple Android food menu application developed in Kotlin and Jetpack Compose. This project serves as a basic demonstration of the **Model-View-Intent** (MVI) presentational design pattern in Jetpack Compose. 

This guide highlights this project's naming conventions, file/package structure and testing strategy. 

<p align="center">
  <img src="https://github.com/mirianfonkam/LittleLemon/blob/main/docs/little.gif" height="400" alt="Little Lemon App Demo Gif" />
</p>

# ViewModel Architecture

MVI enhances readability and testability. In this project the ViewModel has three main MVI components: 
1. **`UiState`**: Represents dynamic UI information at any given time.
2. **`VmEvent`**: Events that are emitted from the ViewModel back to the View, also known as **side-effects**. 
3. **`UiAction`**/`ViewAction` (Intent): Actions/intents triggered by the user.

The "V" in MVI stands for View. In this project, the view is the screen UI component built using Jetpack Compose. The View has a reference to the ViewModel and it updates itself by reacting to changes coming from the viewModel through  `uiState` and `vmEvent`. The user interaction with the composable are passed to the ViewModel as `uiAction`. 

The viewModel has only one public method: `handleViewAction(viewAction: T)`. It has no reference to the view. It receives an `uiAction` from the view and communicates back to the composables through `uiState` and `vmActions.

## uiState

### Variables to hold state of UI
* UI data that mutates and must be held across recompositions  

## vmEvents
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

## References
* [How to Implement MVI with Delegates on Android](https://engineering.teknasyon.com/how-to-implement-mvi-with-delegates-on-android-f2aa1a842b73)
    - https://github.com/ilyasipek/easy-mvi
* [Implementing Jetpack Compose + Orbit MVI](https://dev.to/kaleidot725/implementaing-jetpack-compose-orbit-mvi-3gea)
* [MVI Architecture with Jetpack Compose](https://medium.com/huawei-developers/mvi-architecture-with-jetpack-compose-8a59fff69624)
* [Philipp Lackner - MVVM vs. MVI - Understand the Difference Once and for All](https://www.youtube.com/watch?v=b2z1jvD4VMQ&t=957s)
