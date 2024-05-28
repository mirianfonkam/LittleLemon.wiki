<h1 align="center">🍋 UI Architecture 🍋</h1> 

# ViewModel Architecture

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

`vmEvent` represents event that is processed and triggered by ViewModel and handled only once by the view such as navigation events or displaying dialogs. These events are crucial for managing side-effects in a state-based architecture.

Example:
In the login feature, a `vmEvent` is used to navigate to the home screen once the user fields are validated and the user successfully logs in. 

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
---
> ℹ️ **Side Note**: The Little Lemon architecture models events coming from the viewModels as `state` which is a pattern that is recommended by Google's opinionated guide to app architecture [UI events documentation](https://developer.android.com/topic/architecture/ui-layer/events). This one-off event pattern is further discussed in the medium article [ViewModel: One-off event antipatterns](https://medium.com/androiddevelopers/viewmodel-one-off-event-antipatterns-16a1da869b95). 

> 💡 Although the Little Lemon app follows this pattern, I personally have come to favor a different approach. Rather than treating `vmEvents` as state, I now prefer to use `Channel API` as a separate trigger for events. This removes the necessity of having separate `uiActions` such as `HomeUiAction.ClearHomeEvent`, `LoginUiAction.HideLoginStatusMessage` to reset the state after it is handled by the screen. For further insights, I recommend consulting the article [ViewModel: Events as State are an Antipattern](https://proandroiddev.com/viewmodel-events-as-state-are-an-antipattern-35ff4fbc6fb6) and watching the video [Are One-Time Events an Anti-Pattern?](https://www.youtube.com/watch?v=njchj9d_Lf8), both of which advocate for the usage of `Channels` for fire-and-forget events.

## uiAction
### Capturing User Interactions and View System Events

`uiAction` represents intents that trigger state changes within the ViewModel. These actions are defined as events that the ViewModel can respond to, ensuring a structured way to handle user inputs and system events. All screen actions are bundled in a single class making it easy to understand the major screen functionality.

Example:
For the home screen, actions include, for instance, filtering and searching. 

```kotlin 
sealed class HomeUiAction {
    data class FilterMenu(val filter: String): HomeUiAction()

    data class SearchMenu(val searchQuery: String): HomeUiAction()

    data object ClickOnProfile : HomeUiAction()

    data object ClearHomeEvent : HomeUiAction()
}
```
The [HomeViewModel](https://github.com/mirianfonkam/LittleLemon/blob/main/app/src/main/java/com/mdevor/littlelemon/presentation/screens/home/HomeViewModel.kt) handles the logic associated with each action in a single method:

```kotlin
fun handleViewAction(viewAction: HomeUiAction) {
    when (viewAction) {
        is HomeUiAction.FilterMenu -> handleFilteringUpdate(filter = viewAction.filter)
        is HomeUiAction.SearchMenu -> handleSearchUpdate(input = viewAction.searchQuery)
        is HomeUiAction.ClickOnProfile -> handleProfileClick()
        is HomeUiAction.ClearHomeEvent -> handleClearHomeEvent()
    }
}
```
---
In summary, the ViewModel orchestrates the flow of data and events between the UI and the underlying logic, ensuring a reactive and predictable architecture. The `uiState` holds the current state, `vmEvent` represents one-off events from the viewModel to the view, and `uiAction` represents events that come from the view and are processed by the ViewModel.

# Composable UI

The composable UI integrates with the ViewModel to handle events and state while ensuring testability. 

# Parent Composable

The parent composable of the screen, such as the [Profile Screen](https://github.com/mirianfonkam/LittleLemon/blob/main/app/src/main/java/com/mdevor/littlelemon/presentation/screens/profile/ProfileScreen.kt), is a stateful composable that has a reference to the viewModel. It collects `viewState`, calls the `viewModel.handleViewAction(it)` passing the `uiAction`, handles the `vmEvent` and encapsulates the child composable responsible for screen content rendering.    

```kotlin 
@Composable
fun ProfileScreen(
    viewModel: ProfileViewModel = koinViewModel(),
    onLogoutClick: () -> Unit = {},
    onBackClick: () -> Unit = {},
) {
    val viewState: ProfileUiState = viewModel.uiState.collectAsStateWithLifecycle().value
    val viewAction: (ProfileUiAction) -> Unit = { viewModel.handleViewAction(it) }

    ProfileScreenContent(viewState, viewAction)
    ProfileScreenEffect(viewState, onLogoutClick, onBackClick)
}
```

### `viewState`

The `viewState` variable holds current UI state from the ViewModel, collected using Compose's state management utilities with lifecycle awareness. This ensures the UI stays updated with the latest data from the ViewModel.

### Composable Effect 

The composable with the suffix `ScreenEffect` manages the side effects that come from the ViewModel. Using [LaunchedEffect](https://developer.android.com/develop/ui/compose/side-effects), these events are processed in a way that ensures they are handled only once.

### `viewAction`

The `viewAction` is a higher-order function that encapsulates user interactions and passes them to the ViewModel.  

### Content Composable
The composable with the suffix `Content` is designed to be stateless, receiving both the `viewState` and `viewAction` as parameters. This stateless approach facilitates functional testing and preview rendering. The content composable can be tested independently of the ViewModel, using mocked or stubbed data and actions as detailed in the [Little Lemon Testing Strategy page](https://github.com/mirianfonkam/LittleLemon/wiki/Little-Lemon-Testing-Strategy). Additionally, this stateless composable can be easily rendered in the Compose preview because it does have a ViewModel reference.

## References
* [How to Implement MVI with Delegates on Android](https://engineering.teknasyon.com/how-to-implement-mvi-with-delegates-on-android-f2aa1a842b73)
    - https://github.com/ilyasipek/easy-mvi
* [Implementing Jetpack Compose + Orbit MVI](https://dev.to/kaleidot725/implementaing-jetpack-compose-orbit-mvi-3gea)
* [Guide to app architecture](https://developer.android.com/topic/architecture)
* [MVI Architecture with Jetpack Compose](https://medium.com/huawei-developers/mvi-architecture-with-jetpack-compose-8a59fff69624)
* [Philipp Lackner - MVVM vs. MVI - Understand the Difference Once and for All](https://www.youtube.com/watch?v=b2z1jvD4VMQ&t=957s)
* [Cristina Lee - SBA - Journey to a New Architecture](https://www.droidcon.com/2023/10/06/sba-journey-to-a-new-architecture/)
