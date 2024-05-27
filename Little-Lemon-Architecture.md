<h1 align="center">🍋 ViewModel Architecture 🍋</h1> 

MVI enhances readability and testability. In this project the ViewModel (VM) has three main MVI components: 
1. **`UiState`**: Represents dynamic UI information at any given time.
2. **`VmEvent`**: Events that are emitted from the ViewModel back to the View, also known as **side-effects**. 
3. **`UiAction`**/`ViewAction` (Intent): Actions/intents triggered by the user or view system. 

<p align="center">
  <img src="https://github.com/mirianfonkam/LittleLemon/blob/main/docs/little.gif" height="400" alt="Little Lemon App Demo Gif" />
</p>

The "V" in MVI stands for View. In this project, the view is the screen UI component built using Jetpack Compose. The View has a reference to the ViewModel and it updates itself by reacting to changes coming from the viewModel through  `uiState` and `vmEvent`. The user interaction with the composable are passed to the ViewModel as `uiAction`. 

The viewModel has only one public method: `handleViewAction(viewAction: T)`. It has no reference to the view. It receives an `uiAction` from the view and communicates back to the composables through `uiState` and `vmAction`.

![MVI Little Lemon UI Layer](https://raw.githubusercontent.com/mirianfonkam/LittleLemon/main/docs/MVI_Little_Lemon_Presentation_Layer_Diagram.svg)

## `uiState`
### A Data Class Model that Holds the State of the UI
`uiState` represents mutable UI data that must be preserved across recompositions. By modeling this information as a data class, we can easily visualize all vital screen information in a grouped manner. For the login screen, the [LoginUiState](https://github.com/mirianfonkam/LittleLemon/blob/main/app/src/main/java/com/mdevor/littlelemon/presentation/screens/login/LoginUiState.kt) is the state representation:

```kotlin
data class LoginUiState(
    val firstName: String = "", // The first name info displayed and collected from the First Name text box. Default is empty. 
    val lastName: String = "",  // The last name info displayed and collected from the Last Name text box. Default is empty. 
    val email: String = "",     // The email name info displayed and collected from the Email Name text box. Default is empty. 
    @StringRes val loginStatusMessage: Int? = null, // The state message text displayed as toast, when it is not null. Default is null.
    val loginEvent: LoginVMEvent? = null, // The event that comes from the VM to the View after some logic is processed. e.g. NavigateToHome. 
)
```
<table>
  <tr>
    <td style="width: 40%; vertical-align: top;">
      <p>
        Each of the fields of the <code>uiState</code> is a <a href="https://developer.android.com/topic/architecture#single-source-of-truth">single source of truth</a> for its respective state. The viewModel will store the <code>uiState</code> across configuration changes and update its fields based on user actions and conditional logic.
      </p>
    </td>
    <td style="width: 30%; vertical-align: top;">
      <img src="https://github.com/mirianfonkam/LittleLemon/assets/28691174/6b64b16f-cd0d-4833-a64d-f6e9e0461cd4" alt="Login Screen with the fields for first name, last name, email and a button to register" style="margin: 0; padding: 0;" />
    </td>
  </tr>
</table>

## vmEvents
### Sending One-Off Events from VM to View

`vmEvent` represents event that is processed and triggered by ViewModel and handled only once by the view such as navigation events or displaying dialogs. These events are crucial for managing side-effects in a state based architecture.

Example:
In the login feature, a VmEvent could be used to navigate to the home screen once the user fields are validated and the user successfully logs in. 

```kotlin
sealed class LoginVMEvent {
    data object NavigateToHome : LoginVMEvent()
}
```

The `loginEvent` is mapped as field in `uiState` on the login screen as shown [above](https://github.com/mirianfonkam/LittleLemon/wiki/Little-Lemon-Architecture#uistate). The [LoginViewModel](https://github.com/mirianfonkam/LittleLemon/blob/main/app/src/main/java/com/mdevor/littlelemon/presentation/screens/login/LoginViewModel.kt) processes these events and updates the `vmEvents` accordingly:

```kotlin
// Excerpt of handleRegisterButtonClick()
if (hasAllRequiredInfo) {
   _uiState.update {
        it.copy(
            loginEvent = LoginVMEvent.NavigateToHome
        )
   }          
}
```


## uiAction
* User interactions in the UI that result in a change in state

# Composable UI

## Parent Composable

### viewState

### viewAction

### Composable Effect 

### Composable Content
* Stateless Composable to facilitate functional testing.
* Receives the `viewState` data class.
* Receives the `viewAction` higher order function/lambda. 

## References
* [How to Implement MVI with Delegates on Android](https://engineering.teknasyon.com/how-to-implement-mvi-with-delegates-on-android-f2aa1a842b73)
    - https://github.com/ilyasipek/easy-mvi
* [Implementing Jetpack Compose + Orbit MVI](https://dev.to/kaleidot725/implementaing-jetpack-compose-orbit-mvi-3gea)
* [Guide to app architecture](https://developer.android.com/topic/architecture)
* [MVI Architecture with Jetpack Compose](https://medium.com/huawei-developers/mvi-architecture-with-jetpack-compose-8a59fff69624)
* [Philipp Lackner - MVVM vs. MVI - Understand the Difference Once and for All](https://www.youtube.com/watch?v=b2z1jvD4VMQ&t=957s)
* [Cristina Lee - SBA - Journey to a New Architecture](https://www.droidcon.com/2023/10/06/sba-journey-to-a-new-architecture/)
