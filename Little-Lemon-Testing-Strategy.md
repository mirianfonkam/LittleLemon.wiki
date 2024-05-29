<h1 align="center">🍋 Testing Strategy 🍋</h1> 

## Unit Testing [![codecov](https://codecov.io/gh/mirianfonkam/LittleLemon/graph/badge.svg?token=TMS5PJIL87)](https://codecov.io/gh/mirianfonkam/LittleLemon)

The goal of the unit tests is reach as close as possible to 100% mark coverage of data layer, domain layer and ViewModel in the presentation layer. The tools used for unit testing are JUnit, [Mockk](https://github.com/mockk/mockk), as well as, the [Ktor MockEngine](https://ktor.io/docs/client-testing.html#test-client) for the [MenuServiceTest](https://github.com/mirianfonkam/LittleLemon/blob/main/app/src/test/java/com/mdevor/littlelemon/data/service/MenuServiceTest.kt). The test package structure follows the package structure for the production code.

<p align="center">
  <img src="https://codecov.io/gh/mirianfonkam/LittleLemon/graphs/sunburst.svg?token=TMS5PJIL87" width="300" alt="Codecov Sunburst" />
</p>

[Kotlin Kover](https://github.com/Kotlin/kotlinx-kover), [Codecov](https://about.codecov.io/) and [GitHub Actions](https://github.com/actions) were utilized for code coverage reporting. The projects full coverage report can be viewed in this [link](https://app.codecov.io/gh/mirianfonkam/LittleLemon).

## UI Testing

### Unit testing UI
Given the assumption that all business logic and state changes are fully covered by unit tests, the goal of functional UI test is to ensure that the composable processes the `uiState` correctly and that the UI interaction leads to an invoked `viewActions` that will be processed by the viewModel. 

#### Sample test of `uiState`

```kotlin
@Test
fun whenSearchQueryIsEmpty_thenAssertSearchPlaceholderIsVisible() {
    // GIVEN
    val emptySearchQuery = ""

    // WHEN
    composeTestRule.setContent {
        LittleLemonTheme {
            HomeScreenContent(
                viewState = HomeUiState(
                    searchQuery = emptySearchQuery
                ),
                viewAction = mockViewActionMock
            )
         }
    }

    // THEN
    composeTestRule.onNodeWithText("Search").assertIsDisplayed()
}
```

#### Sample test of `uiAction`

```kotlin
@Test
fun whenLogoutButtonClicked_thenAssertClickLogoutButtonAction() {
    // GIVEN
    composeTestRule.setContent {
        LittleLemonTheme {
            ProfileScreenContent(
                viewState = ProfileUiState(),
                viewAction = mockViewActionMock
            )
        }
    }

    // WHEN
    composeTestRule.onNodeWithText("Log out").performClick()

    // THEN
    verify(exactly = 1) { mockViewActionMock(ProfileUiAction.ClickLogoutButton) }
}
```

#### Sample test of `vmEvent` and navigation


Navigation between screens and `vmEvent` are tested with the `TestNavHostController`: 

```kotlin
@Test
fun givenNavigatedToProfile_whenClickBackButton_thenAssertRouteIsHomeScreen() {
    // GIVEN
    setupLittleLemonNavHost(
        navigationViewState = StartNavigationUiState(
            startDestination = LittleLemonDestination.HOME
        )
    )
    composeTestRule.onNodeWithContentDescription("Navigate to profile")
        .performClick()

    // WHEN
    composeTestRule.onNodeWithContentDescription("Back button").performClick()

    // THEN
    composeTestRule.waitUntilExactlyOneExists(hasText("Little Lemon"))
    assertEquals(
        navController.currentBackStackEntry?.destination?.route,
        LittleLemonDestination.HOME.route
    )
}
```
* No need to double test logic. 
* Stateless composables help us architect focused and fast tests.

### Integration Testing with Maestro UI (In progress)